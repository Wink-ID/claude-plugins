# Wink plugins for Claude

## Sign in with Wink (`winkkey-sign-in`)

Adds WinkKey biometric sign-in (selfie, Face ID, Touch ID or passkey) to your web app.
Claude asks for your WinkKey key, builds the sign-in pages, and walks you through your
first sign-in. Next.js and Node/Express are covered in detail; other stacks follow the same
two API calls.

### 1. Get a WinkKey key

[Register free](https://winkkey.net/register): sign in with your Wink ID, tell us about your
app, and you get a stage key (it starts with `wkey_`) in about a minute. Your keys live in
the [WinkKey console](https://winkkey.net/console).

### 2. Install the skill

In your app's folder, in Claude Code:

```
/plugin marketplace add https://github.com/Wink-ID/claude-plugins
/plugin install winkkey-sign-in@wink
```

### 3. Ask Claude

> Add Sign in with Wink to this app.

Claude asks for your key (paste it in the chat, or put `WINKKEY_API_KEY=wkey_…` in your
`.env.local` / `.env` yourself), builds sign-in, and asks you to sign in once to check it.

Already added Wink sign-in with an earlier version? Update the plugin
(`/plugin marketplace update wink`), then ask Claude:

> Update this app's Wink sign-in to the latest winkkey-sign-in skill.

Version 1.4.0 adds the one-time return code: WinkKey hands a code to the browser that
confirmed, and your app swaps it for the result. Keys made since 16 December 2026 need it.

Local testing works straight on `http://localhost`: WinkKey sends people back to your
local dev server, so no tunnel is needed. Use https once the app is live.

---

## Maintainers

- Skill source: `plugins/winkkey-sign-in/skills/winkkey-sign-in/`
- Bump `version` in both `plugins/winkkey-sign-in/.claude-plugin/plugin.json` and
  `.claude-plugin/marketplace.json` on each change.
- `claude plugin validate .` before publishing.
