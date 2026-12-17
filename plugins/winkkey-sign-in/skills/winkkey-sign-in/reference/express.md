# Node with Express

No database and no extra packages beyond Express: the pending sign-in and the session are
signed, HttpOnly cookies. Node 18+ (built-in `fetch`). For Fastify, Koa, Hono or plain
`http`, keep `winkkey.js` and port the four handlers.

## `winkkey.js`

```js
import { createHmac, randomBytes, timingSafeEqual } from "node:crypto";

const WINKKEY = (process.env.WINKKEY_BASE_URL || "https://winkkey.net/v2").trim().replace(/\/+$/, "");
export const APP_URL = (process.env.PUBLIC_BASE_URL || "http://localhost:3000").trim().replace(/\/+$/, "");
export const SESSION_COOKIE = "wink_session";
export const PENDING_COOKIE = "wink_pending";
const SESSION_HOURS = 8;
const PENDING_SECONDS = 600;

const apiKey = () => {
  const k = (process.env.WINKKEY_API_KEY || "").trim();
  if (!k) throw new Error("WINKKEY_API_KEY is not set");
  return k;
};
const secret = () => {
  const s = (process.env.SESSION_SECRET || "").trim();
  if (s.length < 32) throw new Error("SESSION_SECRET is missing or too short");
  return s;
};
const mac = (body) => createHmac("sha256", secret()).update(body).digest("base64url");
const now = () => Math.floor(Date.now() / 1000);

export function seal(payload) {
  const body = Buffer.from(JSON.stringify(payload)).toString("base64url");
  return `${body}.${mac(body)}`;
}
export function unseal(value) {
  if (!value) return null;
  const [body, sig] = value.split(".");
  if (!body || !sig) return null;
  const a = Buffer.from(sig), b = Buffer.from(mac(body));
  if (a.length !== b.length || !timingSafeEqual(a, b)) return null;
  try {
    const p = JSON.parse(Buffer.from(body, "base64url").toString());
    return typeof p.exp === "number" && p.exp > now() ? p : null;
  } catch { return null; }
}

function readCookie(req, name) {
  const hit = (req.headers.cookie || "").split(/;\s*/).find((c) => c.startsWith(name + "="));
  return hit ? decodeURIComponent(hit.slice(name.length + 1)) : undefined;
}
function setCookie(res, name, value, maxAge) {
  const secure = APP_URL.startsWith("https://") ? "; Secure" : ""; // Secure on plain http drops the cookie
  res.append("Set-Cookie", `${name}=${encodeURIComponent(value)}; Path=/; Max-Age=${maxAge}; HttpOnly; SameSite=Lax${secure}`);
}
export function safeReturnTo(v) {
  return typeof v === "string" && v.startsWith("/") && !v.startsWith("//") && !v.includes("://") && !v.startsWith("/api/") ? v : "/";
}

/** The signed-in person ({ winkTag, rid, email, method, exp }) or null. */
export const getSession = (req) => unseal(readCookie(req, SESSION_COOKIE));

/** Express middleware for protected pages and APIs. */
export function requireSession(req, res, next) {
  const s = getSession(req);
  if (s) { req.session = s; return next(); }
  if (req.path.startsWith("/api/")) return res.status(401).json({ error: "Sign in first" });
  res.redirect(`${APP_URL}/signin?return_to=${encodeURIComponent(req.originalUrl)}`);
}

export function mountWinkSignIn(app) {
  app.get("/api/sign-in/start", async (req, res) => {
    const returnTo = safeReturnTo(req.query.return_to);
    try {
      const r = await fetch(`${WINKKEY}/api/merchant/auth-request`, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${apiKey()}` },
        body: JSON.stringify({
          ttlSeconds: PENDING_SECONDS,
          callbackUrl: `${APP_URL}/api/sign-in/complete`,
          displayTitle: "Your App", // ← the app's name
          displaySubtext: "Sign in to continue",
        }),
      });
      if (!r.ok) throw new Error(`WinkKey couldn't start sign-in (${r.status})`);
      const { rid, url } = await r.json();
      if (!rid || !url) throw new Error("WinkKey's reply was missing the sign-in link");
      setCookie(res, PENDING_COOKIE, seal({ rid, returnTo, n: randomBytes(12).toString("base64url"), exp: now() + PENDING_SECONDS }), PENDING_SECONDS);
      res.redirect(url);
    } catch (e) {
      console.error("[sign-in/start]", e.message);
      res.redirect(`${APP_URL}/signin?signin_error=winkkey&return_to=${encodeURIComponent(returnTo)}`);
    }
  });

  // WinkKey sends the browser that confirmed here with ?rid=…&code=…. Sign in only when the rid
  // is this browser's pending sign-in, and only with the result of swapping the one-time code.
  app.get("/api/sign-in/complete", async (req, res) => {
    const pending = unseal(readCookie(req, PENDING_COOKIE));
    setCookie(res, PENDING_COOKIE, "", 0); // single use
    const fail = (reason) => res.redirect(`${APP_URL}/signin?signin_error=${reason}`);
    const rid = typeof req.query.rid === "string" ? req.query.rid : null;
    const code = typeof req.query.code === "string" ? req.query.code : null;
    if (!code) return fail(pending ? "not_completed" : "expired");
    if (!pending || rid !== pending.rid) return fail("other_browser"); // not started in this browser
    try {
      // The code works once, for 2 minutes: swap it first.
      const r = await fetch(`${WINKKEY}/api/merchant/auth-request/${encodeURIComponent(pending.rid)}?action=exchange`, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${apiKey()}` },
        body: JSON.stringify({ code }),
      });
      const poll = await r.json().catch(() => ({}));
      if (r.status === 400 && poll.error?.startsWith("code_")) return fail(poll.error === "code_invalid" ? "not_completed" : "expired");
      if (!r.ok) throw new Error(`WinkKey couldn't finish the sign-in (${r.status})`);
      const winkTag = poll.consumedBy?.winkTag;
      if (poll.status !== "consumed" || !winkTag) return fail(poll.status === "expired" ? "expired" : "not_completed");
      // Allowlist goes here (access-control.md): if (!allowed(poll.consumedBy?.email)) return fail("no_access");
      setCookie(res, SESSION_COOKIE, seal({ winkTag, rid: pending.rid, email: poll.consumedBy?.email ?? null, method: poll.consumedMethod ?? null, exp: now() + SESSION_HOURS * 3600 }), SESSION_HOURS * 3600);
      res.redirect(`${APP_URL}${pending.returnTo}`); // APP_URL, never the request's host
    } catch (e) {
      console.error("[sign-in/complete]", e.message);
      fail("winkkey");
    }
  });

  app.post("/api/sign-out", async (req, res) => {
    // Tell WinkKey, with this sign-in's rid: their WinkKey sign-in ends once no app is signed in,
    // so the next sign-in asks for a passkey or face scan. They stay signed in to Wink itself.
    // Add everywhere: true only for a "sign out of all devices" button (api.md section 3).
    const s = getSession(req);
    if (s) {
      try {
        await fetch(`${WINKKEY}/api/merchant/signout`, {
          method: "POST",
          headers: { "Content-Type": "application/json", Authorization: `Bearer ${apiKey()}` },
          body: JSON.stringify({ winkTag: s.winkTag, ...(s.rid ? { rid: s.rid } : {}) }),
          signal: AbortSignal.timeout(5000),
        });
      } catch (e) {
        console.warn("[sign-out] couldn't reach WinkKey:", e.message);
      }
    }
    setCookie(res, SESSION_COOKIE, "", 0);
    res.redirect(303, `${APP_URL}/signin?signed_out=1`);
  });
}
```

## Wiring it up

```js
import express from "express";
import { mountWinkSignIn, requireSession, getSession, safeReturnTo } from "./winkkey.js";

const app = express();
app.set("trust proxy", true); // behind a proxy or container host
mountWinkSignIn(app);

const ERRORS = {
  expired: "The sign-in took too long or was already used. Please try again.",
  not_completed: "WinkKey didn't finish the sign-in. Please try again.",
  winkkey: "We couldn't reach WinkKey. Please try again in a minute.",
  no_access: "This Wink account doesn't have access. Ask the app's owner to add you.",
  other_browser: "This sign-in can't finish here. It was started in a different browser, or it was already used. Please start again in this browser.",
};
app.get("/signin", (req, res) => {
  const returnTo = safeReturnTo(req.query.return_to);
  if (getSession(req)) return res.redirect(returnTo);
  const error = req.query.signin_error ? ERRORS[req.query.signin_error] ?? ERRORS.not_completed : "";
  // Render with the app's own templates; escape anything taken from the query string.
  res.send(`<h1>Sign in</h1>${error ? `<p role="alert">${error}</p>` : ""}
    <a href="/api/sign-in/start?return_to=${encodeURIComponent(returnTo)}">Sign in with Wink</a>`);
});

app.use("/dashboard", requireSession);             // protect what needs it
app.get("/dashboard", (req, res) => res.send(`Signed in as ${req.session.email ?? req.session.winkTag}`));
```

Load the env file at startup (`node --env-file=.env server.js` on Node 20.6+, or `dotenv`).
