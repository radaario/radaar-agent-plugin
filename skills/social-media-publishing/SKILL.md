---
name: social-media-publishing
description: Create, schedule, preview, duplicate, and manage social media posts across multiple platforms using RADAAR. Use when the user wants to publish content, schedule posts for later, manage post media and links, work with the content pool, review a channel's published posts, or discover content ideas from RSS feeds, YouTube, and quotes. Covers Scheduler Posts, Pool Content, Streams, Discover, and Best Times operations including threads, polls, per-platform variations, and media attachments.
---

# Social Publishing

Use RADAAR's publishing tools to create and schedule social media posts across connected platforms.

## Prerequisites

- Get `workspace_id` via `subscriptions_list` first. Use the `id` field (integer), NOT the `key` field (UUID).
- Get available channels via `settings_channels_list`. Only channels with `PUBLISHING_SCHEDULER` in their features can be used.
- Date/time format: `YYYY-MM-DD HH:mm:ss` (UTC by default).

## Available Tools

### Scheduler Posts
- `publishing_scheduler_posts_list` — List/filter posts between `since_at` and `until_at` (both required, YYYY-MM-DD) by status (DRAFT, WAITING_TO_BE_APPROVED, SCHEDULED, IN_PROGRESS, PUBLISHED, ERROR), content type, channels, brands, labels, assigned users, search.
- `publishing_scheduler_post_get` — Get the details of one post by `post_key`.
- `publishing_scheduler_post_preview_image_get` — Get a preview image of a post (optional `media_key`, `width`, `height`).
- `publishing_scheduler_post_create` — Create a new draft post with `publish_at` and `content_type` (SINGLE_IMAGE, PHOTO_ALBUM, CAROUSEL, VIDEO, REEL, STORY, TEXT, POLL, LINK). Returns the `post_key`.
- `publishing_scheduler_post_update` — Set the post's channels (`channels_keys`), `publish_at`, `content_type`, `content_title`, `content_caption`, per-platform `content_variations`, `floods` (threads), `poll`, `brand_key`, `labels_keys`, `assigned_users_ids`, and workflow status (`wr_process_status`: DRAFT, WAITING_TO_BE_APPROVED, SCHEDULED).
- `publishing_scheduler_post_schedule` — Move a draft post to SCHEDULED status for automated publishing.
- `publishing_scheduler_post_duplicate` — Clone a post to scheduler or content pool (`target_service`: PUBLISHING_SCHEDULER or PUBLISHING_POOL).
- `publishing_scheduler_post_delete` — Permanently delete a post (irreversible).

### Scheduler Post Media
- `publishing_scheduler_post_medias_list` — List the media attached to a post.
- `publishing_scheduler_post_media_get` — Get one media attachment by `media_key`.
- `publishing_scheduler_post_media_file_upload` — Attach media via public URLs (`urls`, optional `alt_texts` in the same order). Specify `group_type` (SINGLE_IMAGE, PHOTO_ALBUM, CAROUSEL, VIDEO, REEL, STORY).
- `publishing_scheduler_post_media_file_update` — Replace a specific media attachment by `media_key` (`url`, optional `alt_text`).
- `publishing_scheduler_post_media_delete` — Remove a media file or link by `media_key`.
- `publishing_scheduler_post_media_link_add` — Attach a clickable website URL to a post.
- `publishing_scheduler_post_media_link_update` — Change the URL of an attached link.

### Content Pool
- `publishing_pool_contents_list` — List/filter pool content by type, status (DRAFT, APPROVED, PUBLISHED), brands, labels, favorites, search.
- `publishing_pool_content_get` — Get the details of one content item by `content_key`.
- `publishing_pool_content_preview_image_get` — Get a preview image of a content item (optional `media_key`, `width`, `height`).
- `publishing_pool_content_create` — Save new content to the pool with its `type`. Returns the `content_key`.
- `publishing_pool_content_update` — Set `type`, `title`, `caption`, `variations`, `floods`, `poll`, `brand_key`, `labels_keys`, `assigned_users_ids`, and `wr_process_status` (DRAFT, APPROVED, PUBLISHED).
- `publishing_pool_content_duplicate` — Clone to pool or scheduler.
- `publishing_pool_content_delete` — Permanently delete pool content.
- `publishing_pool_content_medias_list` — List the media attached to a content item.
- `publishing_pool_content_media_get` — Get one media attachment by `media_key`.
- `publishing_pool_content_media_file_upload` — Attach media files via URLs (optional `alt_texts`).
- `publishing_pool_content_media_file_update` — Replace a specific media file.
- `publishing_pool_content_media_delete` — Remove a media attachment.
- `publishing_pool_content_media_link_add` — Attach a website URL.
- `publishing_pool_content_media_link_update` — Update an attached link URL.

### Streams
- `publishing_streams_posts_list` — List the published posts of one channel by `channel_key`.

### Discover
- `publishing_discover_rss_feeds_search` — Search RSS feeds by keyword. This only discovers feeds; it does not add them to the subscription.
- `publishing_discover_youtube_search` — Search YouTube videos by keyword.
- `publishing_discover_quotes_search` — Search quotes by keyword.

### Best Times
- `publishing_utilities_best_times_to_post_list_according_to_timezone` — Get recommended best times to post based on a timezone's audience engagement data. Provide an IANA timezone identifier (e.g. America/New_York, Europe/Istanbul).
- `publishing_utilities_best_times_to_post_list_according_to_channel` — Get recommended best times to post based on a specific channel's audience engagement data. Requires `channel_key` with `PUBLISHING_SCHEDULER_BEST_TIMES_TO_POST` feature.

## Workflow

1. Get `workspace_id` from `subscriptions_list`.
2. Check best times with `publishing_utilities_best_times_to_post_list_according_to_timezone` or `publishing_utilities_best_times_to_post_list_according_to_channel`.
3. Create a draft with `publishing_scheduler_post_create` (`publish_at`, `content_type`).
4. Set channels, caption, variations, threads, or poll with `publishing_scheduler_post_update`.
5. Attach media with `publishing_scheduler_post_media_file_upload` or a link with `publishing_scheduler_post_media_link_add`.
6. Check the result with `publishing_scheduler_post_preview_image_get`.
7. Schedule with `publishing_scheduler_post_schedule`.

## Important Notes

- If a caption exceeds a platform's character limit, use `content_variations` (keyed by channel type, e.g. `X_COM_PROFILE`) to write platform-specific versions for those platforms only.
- For X/Twitter threads, use the `floods` array with each item as a separate thread post.
- For polls, set `content_type` to POLL and provide the `poll` object with question, duration (ONE_DAY, THREE_DAYS, SEVEN_DAYS), and 2-4 options.
- Media files are uploaded via public URLs — the server fetches and stores them.
- After an action, share the link to the post or content on the RADAAR dashboard. Each tool description gives the URL format.
