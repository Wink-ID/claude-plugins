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
Send the browser to `url`. Keep `rid` on your side (in a signed cookie or your database),
never as a plain query parameter you trust.

## 2. Read the result

WinkKey redirects the person to `callbackUrl`. Your handler then calls:

`GET /api/merchant/auth-request/{rid}`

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
sign-in WinkKey returns to `callbackUrl` with `?error=login_required`, and the result has
`status: "failed"` and `error: "login_required"`.

## Error codes to pass back to the sign-in page

Redirect to `/signin?signin_error=<code>` and show a friendly line:

| Code | When | Message |
|---|---|---|
| `expired` | Pending cookie missing, bad or older than 10 minutes, or status `expired` | "The sign-in took too long or was already used. Please try again." |
| `not_completed` | Status isn't `consumed` | "WinkKey didn't finish the sign-in. Please try again." |
| `winkkey` | A WinkKey call failed | "We couldn't reach WinkKey. Please try again in a minute." |
| `no_access` | Consumed, but not on the allowlist | "This Wink account doesn't have access. Ask the app's owner to add you." |
