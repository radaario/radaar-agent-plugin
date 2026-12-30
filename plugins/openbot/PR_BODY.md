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
generate AI images and videos, and manage brands, subscriptions, team members, labels, short links
and task boards.

The listing now uses browser sign-in through RADAAR's dynamic OAuth registration. RADAAR publishes
PKCE S256, refresh tokens and `none` token authentication in its authorization metadata, and the
resource metadata lists `read` and `write` scopes. OpenBot registers a client during sign-in and
stores the tokens in encrypted storage.

Surfaces touched: only the generated catalog files (renderer, mobile, `apps/auth-api`,
`resources/plugin-catalog/`) from `bun run marketplace:build:plugins`, and the plugin-catalog README.

## Verification

- [x] Narrow checks for what changed: `biome check` on the catalog source and generated files, `bun run marketplace:build:plugins -- --check`
- [x] Surfaces touched are named under "What changed"
- [x] Relevant manual smoke test completed: `bun run test:mcp-catalog` passes for `radaario` (`kind: link`, `registrationEndpoint: https://mcp.radaar.io/oauth/register`, `ok: true`).
- [x] No credentials, private data, generated output, or real user files are included

## Risk and security impact

None for OpenBot. No secret is in the catalog. A sign-in has the rights of the RADAAR user, and the
listing description warns that publishing and sending messages can change account state, and asks
the agent to review actions before approval.