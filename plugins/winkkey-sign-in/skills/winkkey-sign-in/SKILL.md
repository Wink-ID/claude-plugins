---
name: winkkey-sign-in
description: >-
  Add "Sign in with Wink" (WinkKey biometric sign-in: selfie, Face ID, Touch ID or passkey) to a web app. Use when the user asks to add Wink or WinkKey sign-in or login, has a WinkKey API key (starts with wkey_) to set up, wants to protect pages behind Wink sign-in, wants single sign-on across several apps that use WinkKey, is updating an app's existing WinkKey sign-in to the one-time return code, or is debugging a WinkKey sign-in that fails, loops or signs in the wrong person.
---

# Sign in with Wink

Skill version 1.4.0 (adds the one-time return code).

WinkKey is Wink's hosted biometric sign-in. Your server asks WinkKey for a sign-in link,
the person confirms on winkkey.net with a selfie, Face ID, Touch ID or a passkey, WinkKey
sends them back to your app with a one-time code, and your server swaps that code for who
it was. There is no SDK to install: it is two HTTPS calls with the developer's WinkKey API
key. The app then keeps its own session.

```
browser ─ GET /api/sign-in/start ─► app server ─ POST /api/merchant/auth-request ─► WinkKey
        ◄─ redirect to WinkKey link (pending cookie) ◄────────── { rid, url } ───────────┘
person confirms on winkkey.net
WinkKey ─ redirect ─► GET /api/sign-in/complete?rid=…&code=…
                      app checks rid = the pending cookie's rid, then
                      POST /api/merchant/auth-request/{rid}?action=exchange { code } ─► WinkKey
                      ◄────── { status: "consumed", consumedBy: { winkTag, email } } ───┘
browser ◄─ redirect to the page they wanted, session cookie set

browser ─ POST /api/sign-out ─► app server ─ POST /api/merchant/signout { winkTag, rid } ─► WinkKey
        ◄─ session cookie cleared, redirect to /signin ◄──────────── 204 ─────────────────┘
```

## Reference files

- `reference/api.md`: the WinkKey API (always read this).
- `reference/nextjs.md`: Next.js (App Router) code.
- `reference/express.md`: Node with Express (or any Node server; adapt the handlers).
- `reference/access-control.md`: only some people allowed, instant sign-out, invite codes.

Any other stack (Python, Ruby, PHP, Go, .NET): follow `api.md` and port the Express
handlers; the logic is the same two calls and two cookies.

## Steps

Talk to the developer in plain words; they may not know auth terms.

### 1. Look at the app

Find the framework and version (`package.json`, etc.), where server routes live, whether
there is already a sign-in or session system, and which port it runs on. If sign-in
already exists, ask whether Wink replaces it or sits next to it before changing anything.

### 2. Set up the key and settings

Settings go in the app's local env file (`.env.local` for Next.js, `.env` otherwise).
Make sure that file is in `.gitignore` before writing to it.

- `WINKKEY_API_KEY`: ask the developer for their WinkKey key (it starts with `wkey_`; they
  find their keys in the WinkKey console, https://winkkey.net/console). Tell them they can
  paste it into the env file themselves (`WINKKEY_API_KEY=wkey_…`) or paste it in the chat
  for you to write. Never repeat the key back, print it, log it or put it in code or
  commits. If they don't have one yet: they register free at https://winkkey.net/register
  (sign in with their Wink ID, a short form, and a stage key appears in about a minute).
- `SESSION_SECRET`: generate it yourself (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)
  and write it to the env file without showing it.
- `PUBLIC_BASE_URL`: the https address people reach the app at (`http://localhost:<port>` locally, see step 4).
- `WINKKEY_BASE_URL`: leave unset unless told otherwise; defaults to `https://winkkey.net/v2`.

### 3. Build it

Follow the framework reference. The default build is:

- **Who can sign in:** anyone with a Wink ID. If the developer wants only certain people,
  use the email allowlist in `access-control.md` (ask: "Should anyone with a Wink ID get
  in, or only people you list?").
- **Sessions:** a signed, HttpOnly cookie that lasts 8 hours; no database needed. If they
  need to sign someone out remotely or keep a user list, use `access-control.md`.
- **Pages:** routes `/api/sign-in/start`, `/api/sign-in/complete`, `/api/sign-out` (POST),
  a `/signin` page with a "Sign in with Wink" button, and protection on every page that
  needs a signed-in person (a request filter sending others to `/signin?return_to=…`, plus
  a session check in each protected page or handler).
- **Sign-out:** clears the local session AND calls `/api/merchant/signout` with the sign-in's
  `rid` (kept in the session). WinkKey keeps the person signed in while another app is still
  signed in in that browser and ends its sign-in when the last one signs out, so the next
  sign-in asks for a passkey or face scan. Their Wink account is untouched. If the app needs a
  fresh check on every sign-in (shared devices, approvals), add `prompt: "login"` to its sign-in
  links. Only for a "sign out of all devices" button, add `"everywhere": true` (`api.md` §3).
- **Single sign-on (optional):** ask "Will the same people use more than one of your apps
  with Wink?" If yes, they can turn on single sign-on for each app's key, with no code
  change: `PATCH /api/merchant/settings` with `{ "ssoEnabled": true }` (see `api.md`
  section 4), or the switch in the WinkKey console (winkkey.net/console). Then someone signed in to one app goes
  straight into the next. Add `prompt: "login"` to sign-in links that approve payments or
  admin actions so those always ask for a fresh face scan. Default: leave it off.
- **The one-time return code (required):** when the person confirms, WinkKey sends that
  browser, and only that browser, back to the callback with `?rid=…&code=…`. The complete
  handler signs someone in only when the `rid` matches the one in this browser's pending
  cookie, and then only with the result of swapping the `code` (`api.md` section 2). No code,
  a different `rid`, or a failed swap: send them back to `/signin` to start again. Never fall
  back to reading the link another way. This is what stops someone from starting a sign-in,
  sending the link to someone else, and getting signed in as that person when they confirm.
- **Identity:** use `winkTag` as the person's id (stable for that person); `email` is for
  display and allowlists.

Keep the developer's existing styles: make the sign-in page look like the rest of their app.

### Updating an app built with an earlier version of this skill

Versions before 1.4.0 read the person with `GET /api/merchant/auth-request/{rid}` on the
return. Keys made since 16 December 2026 return only the status there, so the sign-in finishes on
WinkKey and then fails in the app with "WinkKey didn't finish the sign-in". Older keys keep
working until Wink switches them over. To update:

1. Find the complete handler (usually `/api/sign-in/complete`) and the WinkKey helper it calls.
2. Replace the read with the swap: read `rid` and `code` from the return address, check `rid`
   against the pending cookie (or wherever the app keeps the sign-in's `rid`), then
   `POST /api/merchant/auth-request/{rid}?action=exchange` with `{ "code": "…" }`. Take the
   handler from the framework reference and keep the app's own extras (allowlist, user
   lookup, roles, logging, sign-out reporting, whatever else it does after `consumed`). The
   swap returns the same fields the read did, `winkAccessToken` included. If the app is plain
   JavaScript or signs its cookies its own way, port the logic and keep its own helpers.
   Delete the old read helper so nothing can fall back to it.
3. Add the `other_browser` message to the sign-in page's error list (`api.md`, error codes).
4. Every other flow that creates a link WITH a `callbackUrl` and reads its result (invites,
   enrolment, step-up checks, a second sign-in path) needs the same swap. Links made WITHOUT a
   `callbackUrl` (a QR code shown for another device, a link sent by message) carry no code;
   leave their polling as it is.
5. Sign in once to check it (step 4 below). It works the same on keys switched over or not.

### 4. Run it and sign in once

No tunnel is needed locally: WinkKey sends people back to `http://localhost` addresses.
Set `PUBLIC_BASE_URL` to the dev server's address (for example `http://localhost:3000`),
matching exactly what the developer opens in the browser, and restart the app. The
session cookie must not be `Secure` over plain http (the code here sets `Secure` only when
`PUBLIC_BASE_URL` is https).

Start the app, open `/signin` at that address, and ask the developer to click
"Sign in with Wink" and finish on their phone or laptop. Never do the WinkKey step for
them. When they say it worked, confirm the protected page loads and sign-out works.
If it fails, use the troubleshooting list below.

### 5. Before going live

- [ ] `WINKKEY_API_KEY` and `SESSION_SECRET` set in the host's secret settings, not in code.
- [ ] `PUBLIC_BASE_URL` set to the real https address.
- [ ] Cookies HttpOnly + SameSite=Lax + Secure (automatic when the address is https).
- [ ] Every protected page and API checks the session on the server, not only the request filter.
- [ ] `return_to` only accepts paths inside the app.

## Troubleshooting

- **Sign-in loops back to `/signin`:** the session cookie was dropped. Usually `Secure`
  cookies over plain http, or `PUBLIC_BASE_URL` not matching the address in the browser.
- **"took too long / already used" (`expired`):** no code and no pending cookie, the link ran
  out (more than 10 minutes), or the swap said the code was used or over 2 minutes old.
- **Redirects go to `0.0.0.0` or an internal host:** behind a proxy or container host,
  `req.url` is the internal address. Build every redirect from `PUBLIC_BASE_URL`.
- **Sign-in finishes on WinkKey, then the app says "WinkKey didn't finish the sign-in":** the
  app reads the result with `GET /api/merchant/auth-request/{rid}` instead of swapping the
  code. On keys that require the return code that read has `returnCodeRequired: true` and no
  `consumedBy`. Swap the code (see "Updating an app built with an earlier version").
- **"can't finish here" (`other_browser`):** a code came back but this browser has no
  pending sign-in for it. Three causes:
  - The person confirmed in a different browser or device from the one that started (or
    in an email or chat app's own browser). They start again and finish in one browser.
    This is the protection working; don't work around it.
  - They reloaded the return page after it already ran (the pending cookie is single use).
    Harmless: they start again.
  - It happens every time, even in one browser: the pending cookie is being lost. Check that
    `PUBLIC_BASE_URL` matches the address in the browser exactly (`localhost` and
    `127.0.0.1` are different sites), and that cookies aren't `Secure` over plain http.
- **`code_expired` / `code_used` from the swap:** the code works once, for 2 minutes. Two
  requests to the return address at once (a double redirect, a link prefetcher) or a slow
  server cause this. Swap as the first thing the complete handler does.
- **WinkKey returns 401/403:** wrong or missing key, or a key for a different Wink
  environment (each key belongs to one environment, e.g. test or production; a Wink ID
  made in one doesn't exist in the other).
- **404 with an empty body:** wrong host in `WINKKEY_BASE_URL`.
- **Sign-in never finishes when the link is opened from Gmail, Slack or LinkedIn on an
  iPhone:** those in-app browsers can break the WinkKey step. Ask people to open the app in
  Safari; for links you send by email or chat, detect in-app browsers and show
  "Open in Safari".
- **Second app still asks for a face scan with single sign-on on:** check that key's setting
  (`GET /api/merchant/settings`), that both keys are in the same Wink environment, that it's
  the same browser (in-app browsers keep their own cookies), and that the first sign-in was
  within 8 hours of use and 24 hours of its face scan. Links with `prompt: "login"`,
  `sso: false` or a different `userHintEmail` always ask.
- **Same person, different account:** you keyed users on email. Use `winkTag`; the email
  on someone's Wink account can differ from the one you know.
