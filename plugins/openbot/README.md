# RADAAR for OpenBot

[`plugin.json`](plugin.json) is the RADAAR listing for the
[OpenBot Marketplace](https://github.com/openbot-hub/openbot/tree/main/marketplace/plugin-catalog).
Upstream it lives at `marketplace/plugin-catalog/plugins/radaario/plugin.json`.

- **Server:** `https://mcp.radaar.io` (`http` transport)
- **Auth:** `key` flow (RADAAR API key sent as `Authorization: Bearer <key>`). For a browser sign-in,
  users enter the client ID `OAUTH_20_CLIENT_FOR_OPENBOT_RUN_PLUGIN` in the server's Sign-in app
  section in OpenBot (callback `http://127.0.0.1:28417/mcp-auth`, no secret).

## Updating the listing

1. Clone `openbot-hub/openbot` into `plugins/openbot/openbot/` (ignored by git) and branch from `main`.
2. Copy `plugin.json` to `marketplace/plugin-catalog/plugins/radaario/plugin.json` and raise `version`.
3. Run `bun install`, `bun run marketplace:build:plugins` and
   `bun run marketplace:build:plugins -- --check`, then commit the generated files too.
4. Open a pull request with [`PR_BODY.md`](PR_BODY.md) as the description.
