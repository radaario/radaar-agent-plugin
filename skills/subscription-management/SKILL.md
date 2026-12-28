---
name: subscription-management
description: Manage RADAAR account settings including subscriptions, brands, channels, team members, labels, integrations, custom domains, activity logs, invoices, sessions, and user profile. Use when the user wants to list subscriptions, configure their RADAAR subscription, manage team access, connect social channels, or review account activity. The subscriptions_list tool is required as a first step for almost all RADAAR operations, and only returns subscriptions whose plan includes MCP.
---

# Account Management

Use RADAAR's settings tools to manage subscriptions, brands, channels, team, and subscription configuration.

## Key Concept

**Subscriptions** are called "Workspaces" internally, but always call them "Subscriptions" when talking to the user. Always call `subscriptions_list` first to get the `workspace_id` (use the `id` integer field, NOT the `key` UUID field). If there's only one subscription, use it directly. If multiple, ask the user which one.

`subscriptions_list` only returns subscriptions whose plan includes MCP. If it returns nothing, the user has no subscription that supports MCP.

Use `subscription.id` (integer) for `workspace_id` and `user.id` (integer) for user IDs. For all other models, use `.key` (UUID).

## Available Tools

### Subscriptions
- `subscriptions_list` — List all subscriptions that support MCP. Returns `id` (integer — use as `workspace_id`) and `key` (UUID — do NOT use as `workspace_id`). This is the entry point for all other operations.
- `subscription_get` — Get the details of one subscription by `workspace_id`.

### User Profile
- `user_profile_get` — Get the authenticated user's profile. Use `user.id` (integer) for `user_id`, NOT `.key`.
- `user_sessions_list` — List the authenticated user's active sessions.
- `user_activity_logs_list` — List the authenticated user's activity logs.

### Brands
- `settings_brands_list` — List all brands.
- `settings_brand_get` — Get the details of one brand by `brand_key`.
- `settings_brand_create` — Create a brand with name, color, and optional members/channels/integrations/custom domains associations.
- `settings_brand_update` — Update brand name, color, or associations.
- `settings_brand_delete` — Delete a brand (associations are unlinked, not deleted).

### Channels
- `settings_channels_list` — List all connected social media channels (Facebook, Instagram, Twitter, LinkedIn, TikTok, YouTube, etc.). Each channel has a `features` array indicating capabilities (PUBLISHING_SCHEDULER, INBOX, MONITORING, ANALYTICS, etc.).
- `settings_channel_get` — Get the details of one channel by `channel_key`.
- `settings_channel_delete` — Disconnect a channel (destructive).

### Team Members
- `settings_members_list` — List all team members.
- `settings_member_get` — Get the details of one team member by `member_key`.
- `settings_member_invite` — Invite by email with role: DEFAULT (Power User), COMMUNITY_MANAGER, CONTENT_MANAGER, RESEARCHER, ANALYST, TECHNICAL_ADMIN, ACCOUNTANT, GUEST. Optional `expires_at`.
- `settings_member_update` — Update role, expiration, or activation status.
- `settings_member_delete` — Remove a member (destructive).

### Labels
- `settings_labels_list` — List all labels.
- `settings_label_get` — Get the details of one label by `label_key`.
- `settings_label_create` — Create a label with name and color.
- `settings_label_update` — Update label name or color.
- `settings_label_delete` — Delete a label (unlinked from all items).

### Integrations
- `settings_integrations_list` — List third-party integrations (Canva, Google Drive, Dropbox, stock libraries, AI services, etc.), including built-in ones. Each integration has a `features` array (e.g. `UTILITIES_AI_TOOLS_IMAGE`, `UTILITIES_AI_TOOLS_VIDEO`).
- `settings_integration_get` — Get the details of one integration by `integration_key`.
- `settings_integration_delete` — Disconnect an integration (destructive).

### Custom Domains
- `settings_custom_domains_list` — List custom domains for branded short URLs.
- `settings_custom_domain_get` — Get the details of one custom domain by `custom_domain_key`.
- `settings_custom_domain_connect` — Connect a new domain (requires CNAME DNS setup).
- `settings_custom_domain_update` — Update domain URL.
- `settings_custom_domain_delete` — Remove a domain (existing short links stop working).

### Account Activity
- `settings_activity_logs_list` — Audit trail of all actions.
- `settings_sessions_list` — Active login sessions.
- `settings_invoices_list` — Billing invoices.

## Presenting Results

- Show lists with more than one item (subscriptions, channels, members, labels, etc.) as a table or other structured view, not raw JSON.
- Show only the fields that matter for a decision (name, plan or status, price, the most relevant date) and omit internal identifiers unless the user asks for them.
- Flag time-sensitive or risky items (expiring soon, over quota, no payment method).
- When useful, link to the matching page on the RADAAR dashboard; each tool description gives the URL format.

## Color Options

Available for brands and labels: `grey-salsa`, `red-soft`, `yellow-soft`, `blue-soft`, `green-soft`, `purple-soft`, `red-haze`, `yellow-haze`, `purple-studio`, `yellow-casablanca`, `red-flamingo`, `yellow`.
