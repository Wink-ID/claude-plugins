# WinkKey API (sign-in)

Base URL: `https://winkkey.net/v2` (override with `WINKKEY_BASE_URL`). Every call is made
from the app's server with `Authorization: Bearer <WINKKEY_API_KEY>`. Never call WinkKey
from the browser and never send the key to it.

Each key belongs to one Wink environment (for example test or production). The key alone
decides which; a Wink ID created in one environment doesn't exist in the other.

## 1. Create a sign-in request

`POST /api/merchant/auth-request` with JSON:

```json
{
  "ttlSeconds": 600,
  "callbackUrl": "https://your-app.example.com/api/sign-in/complete",
  "displayTitle": "Your App",
  "displaySubtext": "Sign in to continue"
}
```

| Field | Meaning |
|---|---|
| `callbackUrl` | Where WinkKey sends the person afterwards. https in production; `http://localhost:<port>` works for local dev. Sent with every request; nothing to register. |
| `ttlSeconds` | How long the link works. 600 for normal sign-in. |
| `displayTitle`, `displaySubtext` | Shown to the person on winkkey.net. Use the app's name. |
| `kind` (optional) | Leave out for sign-in. `"enroll"` first walks someone through creating a Wink ID (useful for invites, see `access-control.md`). |
| `sso` (optional) | Single sign-on for this one link: `true` lets it complete from the person's existing WinkKey sign-in, `false` always asks for a face scan or passkey. Leave out to use the key's setting (section 4). |
| `prompt` (optional) | `"login"` always asks for a fresh face scan or passkey, for payments or admin actions. `"none"` never shows a page (section 4). |
| `maxAgeSeconds` (optional) | Accept an existing sign-in only if its face scan or passkey is at most this old. |

Reply: `{ "rid": "…", "url": "https://winkkey.net/…", "expiresAt": "…" }`.
Send the browser to `url`. Keep `rid` on your side, tied to this browser (in a signed
cookie or your database), never as a plain query parameter you trust.

## 2. Swap the return code for the result

When the person confirms, WinkKey sends the browser that confirmed (and only that browser)
to `callbackUrl` with two parameters added:

```
https://your-app.example.com/api/sign-in/complete?rid=Abc…&code=<one-time code>
```

Your complete handler then:

1. Checks that `rid` is the one you kept for this browser when you made the link. If there
   is no code, no kept `rid`, or they differ, sign no one in and send them back to start
   again (`other_browser` when a code came back but this browser didn't start that sign-in).
2. Swaps the code, server to server, straight away:

`POST /api/merchant/auth-request/{rid}?action=exchange` with JSON `{ "code": "<code>" }`

The code works once, for 2 minutes. Errors are HTTP 400 with `{ "error": … }`:
`code_invalid` (not this link's code), `code_used` (already swapped, e.g. two requests to
the return address at once), `code_expired` (over 2 minutes old). Send the person back to start again.

3. Signs the person in from the reply, then redirects to a clean address (so the code
   doesn't stay in the address bar or history).

Never fall back to the plain read below when the code is missing or the swap fails. The
code is what proves the browser at your callback is the one that confirmed: without it,
someone could start a sign-in, send the link to another person, and be signed in as them
once they confirm.

The swap's reply:

```json
{
  "status": "consumed",
  "consumedBy": { "winkTag": "…", "email": "person@example.com" },
  "consumedMethod": "winkkey",
  "sso": false,
  "authTime": 1795620000000,
  "winkAccessToken": "…",
  "winkAccessTokenExpiresAt": "…"
}
```

| Field | Meaning |
|---|---|
| `status` | `consumed` = the person finished; only then sign them in. `expired` = the link ran out. Anything else = not finished. |
| `consumedBy.winkTag` | The person's stable Wink id. Use it as their user id. |
| `consumedBy.email` | Email on their Wink account. May be missing or differ from one you know. |
| `consumedMethod` | How they confirmed: `winkkey` (passkey) or `wink_cloud` (face scan). Fine to store. |
| `sso` | `true` when the link completed from the person's existing WinkKey sign-in instead of a new scan. |
| `authTime` | When that face scan or passkey happened (unix ms). |
| `winkAccessToken` | Only needed to call other Wink APIs as this person. Don't put it in the browser. |

### Reading a link without the code

`GET /api/merchant/auth-request/{rid}` reads a link's state at any time.

- **Links made with a `callbackUrl`:** on keys made since 16 December 2026 (and older keys
  once Wink switches them over) this read gives the status only, with
  `"returnCodeRequired": true` and no `consumedBy` or tokens. The person comes only from the
  swap. Fine for showing "waiting…" while the person confirms, never for signing anyone in.
- **Links made without a `callbackUrl`:** for a link shown as a QR code for another device,
  or sent to someone by email, text or chat, there is no return address and no code. This
  read returns the full result (as above) once the link is `consumed`; poll it every 2–3
  seconds until then. Only use this for links meant to be finished on another device or by
  another person.

## 3. Sign-out (on sign-out)

`POST /api/merchant/signout` with JSON:

```json
{ "rid": "…", "winkTag": "…" }
```

| Field | Meaning |
|---|---|
| `rid` | The sign-in link id you got from step 1 for this person's sign-in. Keep it in your session. Preferred: WinkKey then updates exactly that browser. |
| `winkTag` | The person's Wink id (`consumedBy.winkTag`). Without `rid`, your app leaves their WinkKey sign-in in every browser. |
| `userId` | Alternative to `winkTag`. At least one of `rid`, `winkTag`, `userId` is required. |
| `everywhere` | Optional. `true` also signs them out of Wink (below); needs `winkTag` or `userId`. |

Reply: `204 No Content`. Idempotent. Clear your own session cookie whatever the reply; a
WinkKey hiccup shouldn't block it.

**What it does:** WinkKey keeps a person signed in, in a browser, while at least one app they
signed in to through it is still signed in there (a sign-in on winkkey.net itself counts as
one). Your call takes your app off that list. While another app is still signed in, signing in
to yours again goes straight in (with single sign-on on, section 4); when the last app signs
out, their WinkKey sign-in ends and the next sign-in anywhere asks for a passkey or face scan.
A face scan started from WinkKey is always a fresh scan, and a passkey is always a fresh Face
ID or Touch ID check. Their Wink account itself is untouched. If you never call this, WinkKey's
sign-in lasts until it times out (8 hours unused, 24 hours at most).

**When to call:** on every sign-out. Skip it only if your app has no sign-out (e.g. a
single-use confirmation link). If your app needs a fresh check on every sign-in, add
`prompt: "login"` to its sign-in links instead.

**`everywhere: true`:** also signs the person out of Wink. It ends their WinkKey sign-in for
every app in every browser, ends their Wink session, and drops the Wink token WinkKey holds for
them, so their next sign-in anywhere asks for a face scan. For a "sign out of all devices" or
"my account was compromised" button, not everyday sign-out. It doesn't end other apps' own
sessions; nothing from WinkKey can. It works only for people who have signed in through one of
your keys; anyone else gets `403 not_signed_in_through_your_app`.

## 4. Single sign-on across your apps (optional)

When the same people use more than one of your apps, single sign-on lets someone who signed
in to one app go straight into the next, with no second face scan. Nothing changes in the
sign-in code: WinkKey completes the link at once and redirects to `callbackUrl` as usual,
and step 2 reads the result as usual (with `sso: true`).

Every key starts with it off. Turn it on for all links from a key, once, with that key:

```
PATCH /api/merchant/settings
{ "ssoEnabled": true }
```

`GET /api/merchant/settings` shows the current value. The developer can also switch it, see
sign-in stats and rotate the key in the WinkKey console at `https://winkkey.net/console`, signed in with the Wink ID
the key is registered to. A link's own `sso` field overrides the key setting.

It applies only when the person already signed in with WinkKey in the same browser, in the
same Wink environment, within the last 8 hours of use and 24 hours of the face scan. In-app
browsers (Gmail, Slack on iPhone) keep their own cookies, so people sign in normally there.

Keep a fresh scan where it matters: send `prompt: "login"` (or `sso: false`) on links that
approve payments or admin actions. `prompt: "none"` never shows a page: without an existing
sign-in WinkKey returns to `callbackUrl` with `?error=login_required` and no code, and the
plain read shows `status: "failed"` and `error: "login_required"`.

## Error codes to pass back to the sign-in page

Redirect to `/signin?signin_error=<code>` and show a friendly line:

| Code | When | Message |
|---|---|---|
| `expired` | Pending cookie missing, bad or older than 10 minutes, status `expired`, or the swap said `code_used` / `code_expired` | "The sign-in took too long or was already used. Please try again." |
| `not_completed` | No code on the return, the swap said `code_invalid`, or status isn't `consumed` | "WinkKey didn't finish the sign-in. Please try again." |
| `other_browser` | A code came back, but this browser has no pending sign-in or a different `rid` (also a reload of the return page) | "This sign-in can't finish here. It was started in a different browser, or it was already used. Please start again in this browser." |

Order in the complete handler: no code → `expired` if there is no pending cookie, else
`not_completed`; a code without a matching pending cookie → `other_browser`; then the swap.
| `winkkey` | A WinkKey call failed | "We couldn't reach WinkKey. Please try again in a minute." |
| `no_access` | Consumed, but not on the allowlist | "This Wink account doesn't have access. Ask the app's owner to add you." |
