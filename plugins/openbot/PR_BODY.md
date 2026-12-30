## Linked issue

None. A new MCP app does not need an approved issue (CONTRIBUTING.md, "What you can send").

## Type of change

- [ ] Bug fix
- [ ] Small improvement or alignment, with no change to how a feature works
- [x] New provider, MCP app, or connector
- [ ] Translation or documentation
- [ ] New feature or change to existing behavior (needs an approved issue)

## What changed

Adds RADAAR, a social media management platform, to the Apps catalog
(`marketplace/plugin-catalog/plugins/radaario/plugin.json`) and to `order` in `catalog.json`.
The app connects to RADAAR's own MCP server at `https://mcp.radaar.io`. Agents can draft, schedule
and publish posts, keep reusable posts in a content pool, read and answer the social inbox, track
mentions, read analytics, find content ideas (RSS feeds, YouTube, quotes, hashtags, stock media),
generate AI images and videos, and manage brands, team members, labels, short links and task boards.

The listing uses a `key` flow: a RADAAR API key in `Authorization: Bearer …`, from My Account >
Credentials. It has no `link` flow: RADAAR's authorization server has no registration endpoint and
no client metadata document support, so the catalog smoke would refuse a sign-in. For a browser
sign-in, RADAAR registered a public OAuth client for OpenBot (`OAUTH_20_CLIENT_FOR_OPENBOT_RUN_PLUGIN`,
callback `http://127.0.0.1:28417/mcp-auth`). The listing description and the plugin-catalog README
section tell the user to enter that client ID in the server's Sign-in app section, the same path the
HubSpot section documents.

Surfaces touched: only the generated catalog files (renderer, mobile, `apps/auth-api`,
`resources/plugin-catalog/`) from `bun run marketplace:build:plugins`, and the plugin-catalog README.

## Verification

- [x] Narrow checks for what changed: `biome check` on the catalog source and generated files, `bun run marketplace:build:plugins -- --check`
- [x] Surfaces touched are named under "What changed"
- [x] A feature for agents, chats, channels, routines or server settings also works on a joined server, or "What changed" says why it is local only (catalog entry only, an `http` server)
- [x] Relevant manual smoke test completed: `bun run test:mcp-catalog` skips key-only listings. By hand, `https://mcp.radaar.io` answers `initialize` without a key with 401 and `WWW-Authenticate: Bearer`, and `https://mcp.radaar.io/oauth/authorize` with `client_id=OAUTH_20_CLIENT_FOR_OPENBOT_RUN_PLUGIN` and `redirect_uri=http://127.0.0.1:28417/mcp-auth` redirects to the RADAAR sign-in page.
- [x] No credentials, private data, generated output, or real user files are included

## Risk and security impact

None for OpenBot. No secret is in the catalog: the sign-in tokens stay in OpenBot's encrypted
storage, and the key is typed by the user in the connect dialog. A sign-in or a key has the rights
of the RADAAR user, and the listing description asks the user to review publishing actions.