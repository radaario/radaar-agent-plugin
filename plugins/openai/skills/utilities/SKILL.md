---
name: utilities
description: Generate and discover content for social media posts using RADAAR's creative tools, and get RADAAR support. Use when the user needs hashtag suggestions, caption templates, AI-generated images or videos, stock photos or videos, web content or metadata extraction, Google search (web and image), URL screenshots, answers about how RADAAR works, or wants to open a support ticket. Covers Hashtags, Captions, AI Image and Video generation, Stock Library (Unsplash, Pexels, Pixabay, Giphy, etc.), web utilities, and support.
---

# Content Tools

Use RADAAR's content tools to research, generate, and enhance social media content.

## Prerequisites

- Get `workspace_id` via `subscriptions_list` first. Use the `id` field (integer), NOT the `key` field (UUID).
- For AI image or video generation, get the integration key from `settings_integrations_list`. Only integrations with `UTILITIES_AI_TOOLS_IMAGE` (images) or `UTILITIES_AI_TOOLS_VIDEO` (videos) in their features can be used. If there is none, tell the user to connect one.

## Available Tools

### Hashtags
- `publishing_utilities_hashtags_search` — Search hashtags by keyword (without `#`).
- `publishing_utilities_hashtags_relateds` — Find related hashtags for a given keyword.
- `publishing_utilities_hashtags_top` — Get trending/top hashtags.
- `publishing_utilities_hashtags_templates_list` — List saved hashtag template groups.
- `publishing_utilities_hashtags_template_get` — Get one hashtag template by `template_key`.

### Captions
- `publishing_utilities_caption_templates_list` — List saved caption templates.
- `publishing_utilities_caption_template_get` — Get one caption template by `template_key`.

### AI Images and Videos
- `utilities_ai_tools_image_generation_start` — Start generating an image from a text `prompt`. Requires `integration_key` with `UTILITIES_AI_TOOLS_IMAGE`. Optional `aspect_ratio` (e.g. `1:1`, `16:9`, `9:16`), `width`, `height`. Returns a `job_id` immediately, not the image.
- `utilities_ai_tools_image_generation_check` — Check an image job by `job_id`. Returns PENDING, COMPLETED (the image URL is in `data[0].url` of the result), or FAILED.
- `utilities_ai_tools_video_generation_start` — Start generating a video from a text `prompt`. Requires `integration_key` with `UTILITIES_AI_TOOLS_VIDEO`. Optional `aspect_ratio`, `width`, `height`, `duration` (seconds).
- `utilities_ai_tools_video_generation_check` — Check a video job by `video_key`.

### Stock Library
- `utilities_stock_library_search_images` — Search stock images. Providers: UNSPLASH_COM, PEXELS_COM, PIXABAY_COM, GIPHY_COM, KLIPY_COM, IMGUR_COM, LEXICA_ART.
- `utilities_stock_library_search_videos` — Search stock videos. Providers: PEXELS_COM, PIXABAY_COM, GIPHY_COM, KLIPY_COM, IMGUR_COM.

### Web Utilities
- `utilities_google_search` — Google search for web pages or images. Supports `type` (WEB, IMAGE) and image-specific filters (`image_type`, `image_size`).
- `utilities_url_contents_fetch` — Fetch the content of a URL (HTML or JSON).
- `utilities_url_metadata_fetch` — Fetch the metadata of a URL (title, description, Open Graph data).
- `utilities_url_screenshot_capture` — Capture a screenshot of a web page.

### Support
- `utilities_support_knowledge_base_get` — Get RADAAR's support knowledge base. Use it to answer technical questions about RADAAR.
- `utilities_support_ticket_send` — Send a support ticket with `subject` and `body` (optional `workspace_id` and `lang`).
- `utilities_ui_translations_get` — Get RADAAR's UI texts for a language (`en`, `de`, `fr`, `ko`, `tr`), for example to use the exact names of menus and buttons.

## Workflow

1. Research topics with `utilities_google_search` or `publishing_utilities_hashtags_top`.
2. Find hashtags with `publishing_utilities_hashtags_search` or `publishing_utilities_hashtags_relateds`.
3. Use `publishing_utilities_caption_templates_list` for proven caption formats.
4. Generate visuals with `utilities_ai_tools_image_generation_start`, then call `utilities_ai_tools_image_generation_check` every few seconds until the job is COMPLETED or FAILED. Do not start the same image again while a job is PENDING. Or find stock media.
5. Use `utilities_url_contents_fetch` or `utilities_url_metadata_fetch` to extract article content for post inspiration.
