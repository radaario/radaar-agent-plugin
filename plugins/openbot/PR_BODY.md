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

The listing has two flows, the same shape as Postiz:

- `link`: browser sign-in. The server answers 401 with a `Bearer` challenge. Its authorization
  server sets `client_id_metadata_document_supported`, lists `none` and S256, and has no
  registration endpoint, so OpenBot sends `https://openbot.run/oauth/mcp-client.json` as the
  `client_id`.
- `key`: a RADAAR API key in `Authorization: Bearer …`, from My Account > Credentials.

The plugin-catalog README section describes both flows and troubleshooting.

Surfaces touched: only the generated catalog files (renderer, mobile, `apps/auth-api`,
`resources/plugin-catalog/`) from `bun run marketplace:build:plugins`, and the plugin-catalog README.

## Verification

- [x] Narrow checks for what changed: `biome check` on the catalog source and generated files, `bun run marketplace:build:plugins -- --check`
- [x] Surfaces touched are named under "What changed"
- [x] A feature for agents, chats, channels, routines or server settings also works on a joined server, or "What changed" says why it is local only (catalog entry only, an `http` server)
- [x] Relevant manual smoke test completed: `bun run test:mcp-catalog` passes for `radaario` (`kind: link`, `clientIdMetadataDocument: true`). By hand, `https://mcp.radaar.io/oauth/authorize` with OpenBot's document as `client_id` redirects to the RADAAR sign-in page for `http://127.0.0.1:28417/mcp-auth` and `https://openbot.run/mcp-sign-in/app`, and answers 400 `invalid_request` for a redirect address that the document does not list.
- [x] No credentials, private data, generated output, or real user files are included

## Risk and security impact

None for OpenBot. No secret is in the catalog: the sign-in tokens stay in OpenBot's encrypted
storage, and the key is typed by the user in the connect dialog. A sign-in or a key has the rights
of the RADAAR user, and the listing description asks the user to review publishing actions.