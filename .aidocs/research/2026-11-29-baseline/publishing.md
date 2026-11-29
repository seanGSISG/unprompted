# Publishing platforms (Buttondown and Ghost): fact sheet

- **Collected:** 2026-11-29, by a research subagent during the scaffold session.
- **Caution:** the search tool hit a rate limit partway through, so some prices come from third-party reviews (marked below). The claims were not checked again one by one.

## Buttondown

### API

- **Base URL and auth:** `https://api.buttondown.com/v1`, with the header `Authorization: Token $BUTTONDOWN_API_KEY`. Keys are created in the account and can have different permissions. Source: buttondown.com/features/api
- **API on the free tier: the sources conflict.**
  - The features page says the API is on all plans, including free. Source: buttondown.com/features/api
  - A docs page marks the API as a paid feature. Source: docs.buttondown.com/scheduling-emails-via-the-api
  - `llms.txt` says API access starts at Basic ($9). Source: buttondown.com/llms.txt
  - **Test with a real key before you depend on it.**
- **Create a draft:** `POST /v1/emails`, with `subject`, `body`, `status`, `publish_date`, `metadata`, and `commenting_mode`. **The default `status` is `about_to_send`, so the email goes out at once unless you send `"status": "draft"`.** Source: docs.buttondown.com/openapi.json
- **Body format:** Markdown or HTML, detected automatically. Source: docs.buttondown.com/api-emails-create
- **Status values:** `draft`, `scheduled`, `about_to_send`, `in_flight`, `sent`, `paused`, and others. Source: docs.buttondown.com/openapi.json
- **Schedule:** `POST /v1/emails` with `status: "scheduled"` and a future `publish_date`. Change it with `PATCH /v1/emails/{id}`. Set `{"status": "draft"}` to cancel. Source: docs.buttondown.com/scheduling-emails-via-the-api
- **Send a draft:** `POST /v1/emails/{id}/send-draft` is in the OpenAPI spec. Source: docs.buttondown.com/openapi.json
- **Metadata:** each email has a free-form JSON `metadata` object. Source: docs.buttondown.com/openapi.json
- **Tags:**
  - Tags belong to **subscribers**, not to emails. You choose an email's audience with tag-based `filters`. The old `included_tags` and `excluded_tags` fields were removed. Sources: docs.buttondown.com/openapi.json, docs.buttondown.com/tags
  - Tagging is a $9/month add-on. Source: buttondown.com/pricing
  - Topic tags on issues would have to go in `metadata`.
- **Subscribers:** `GET /v1/subscribers`. It filters by `tag`, `type`, `email_address`, date ranges, and `metadata['key']`. Sources: docs.buttondown.com/api-subscribers-list, docs.buttondown.com/api-filtering
- **Rate limits:** 600 requests per minute overall. `POST /subscribers` is limited to 100 per day. Source: docs.buttondown.com/api-rate-limits

### Webhooks and reader input

- **Delivery:**
  - A webhook is a JSON POST with `event_type` and `data`. An optional HMAC-SHA256 signature arrives in `X-Buttondown-Signature`.
  - It retries 5 times and turns itself off after 5 failures in a row.
  - Delivery is at least once, with no order guarantee.
  - Source: docs.buttondown.com/webhooks
- **Replies:** `subscriber.replied` exists. **Comments:** `subscriber.commented` exists. Source: docs.buttondown.com/api-webhooks-event-types
  - The webhooks guide also names `comment.created`, but the event-type list does not confirm it. Source: docs.buttondown.com/webhooks
- **Other events:**
  - Email: `email.created`, `email.updated`, `email.deleted`, `email.sent`, `email.status.changed`, `email.send.started`. Source: docs.buttondown.com/api-reference/webhooks
  - Subscriber: `created`, `confirmed`, `unsubscribed`, `bounced`, `complained`, `opened`, `clicked`, `delivered`, `tags.changed`, `updated`, `paid`, and others.
  - Other: `survey.*`, `form.*`, `note.*`, `export.*`.
  - The extracted list was cut off, so it may not be complete.
- **The payload has ids only**, such as `subscriber` and `email`, so the handler must fetch the full resource. Source: docs.buttondown.com/api-webhooks-introduction
- **Reply text:**
  - Replies go through Buttondown. They appear in its Inbox and are forwarded to the account email. Source: docs.buttondown.com/replies
  - **A custom reply-to address turns off reply tracking.** A manually set custom domain also turns tracking off by default. Source: docs.buttondown.com/replies
  - No documented API endpoint returns the reply text. `GET /v1/events?event_type=replied` returns event records, but it is not confirmed that they include the body. Sources: docs.buttondown.com/api-events-list, docs.buttondown.com/retrieving-analytics-data
- **Comments:** read them with `GET /v1/comments` (filters: `email_id`, `subscriber_id`, `status`, `parent_id`). Create one with `POST /v1/comments`. Sources: docs.buttondown.com/api-comments-list, docs.buttondown.com/api-comment-create

### Plans

- Free for the first 100 subscribers. About $9/month up to 1,000, $29 at about 5,000, and $79 at about 10,000. Sources: buttondown.com/pricing, glukhov.org (third-party table)
- Add-ons: comments and surveys +$9, tagging +$9, automations +$29, an archive on a custom domain +$29. Source: buttondown.com/pricing
- The free tier includes Markdown or rich-text editing, a custom sending domain, and a hosted archive. Source: buttondown.com/pricing
- An RSS feed of the archive is at `buttondown.com/<name>/rss`. Source: docs.buttondown.com/email-to-rss

## Ghost

### Admin API

- **Base URL:** `{admin_domain}/ghost/api/admin/`. Send an `Accept-Version` header. Source: docs.ghost.org/admin-api
- **Auth:** an integration Admin API key (`id:secret`) signs a short-lived JWT, sent as `Authorization: Ghost <JWT>`. Source: docs.ghost.org/admin-api. A "staff access token" method was not confirmed.
- **Create a post:** `POST /admin/posts/`. Source: docs.ghost.org/admin-api/posts/creating-a-post
  - Send the content as `lexical` (a JSON string), or send HTML with `?source=html` and an `html` field. The HTML conversion loses some formatting. Wrap raw HTML in `<!--kg-card-begin: html-->` to keep it intact.
  - `tags: ["Name"]` creates any tags that do not exist yet.
- **Publish and email:** `PUT /admin/posts/{id}/?newsletter=<slug>&email_segment=<NQL or all>`, with the body `{"posts":[{"updated_at":"...","status":"published"}]}`. Source: docs.ghost.org/admin-api/posts/sending-a-post
  - Get the newsletter slug from `GET /admin/newsletters/`.
  - A post is emailed only if you name an active newsletter.
  - To retry a failed send, set the post back to draft and publish it again.
  - Forum reports say this works as two steps: a `POST` without a status, then the `PUT`. Source: forum.ghost.org/t/create-post-and-send-via-email-using-admin-api/35529
- **Members:** `GET /admin/members/` supports browse, read, edit, and add. Source: docs.ghost.org/admin-api

### Webhooks and reader input

- **Events:**
  - `site.changed`.
  - `post.*` and `page.*`: added, deleted, edited, published, published.edited, unpublished, scheduled, unscheduled, rescheduled.
  - `tag.*`, `post.tag.attached` and `detached`, `page.tag.attached` and `detached`.
  - `member.added`, `member.edited`, `member.deleted`.
  - Source: docs.ghost.org/webhooks
- **There is no comment event and no reply event.** Source: forum.ghost.org/t/comments-webhook-or-other-integration/48317
- Create webhooks with `POST /admin/webhooks/`. There is no API to list them. Source: docs.ghost.org/admin-api/webhooks
- **Reading comments:**
  - `GET /ghost/api/admin/comments/` was merged on 2025-12-15. It lists comments across the site, with filters and `parent_id`. Source: github.com/TryGhost/Ghost/pull/25700
  - It is not in the documented endpoint list.
  - An undocumented `/members/api/comments/` also returns comments. Source: forum.ghost.org/t/comments-in-content-admin-api/43944
- **Email replies:** they go to `sender_reply_to` (the newsletter address or the support address). No way to ingest them is documented. Source: docs.ghost.org/admin-api/newsletters/overview

### Plans and self-hosting

- **Ghost(Pro), billed yearly, at 1,000 members:** Starter $15/month, Publisher $29/month (with 3 staff users), Business $199/month. Billed monthly, they cost $18, $35, and $239. Sources: ghost.org/pricing, plus stackbalo.com (third-party)
  - The ghost.org page text showed $18 under Starter, so check the billing toggle.
- **Starter has no Admin API, no webhooks, and no custom integrations. Publisher or higher is required.** Source: ghost.org/pricing
- There is no permanent free plan, only a 14-day trial. Source: softoraguide.com/reviews/ghost/
- **Self-hosted version:** v6.79.0 (2026-11-24). Ghost 7.0 is not released. Sources: github.com/tryghost/ghost/releases, americancloud.com/docs/deploy-with-ai/ghost
- **Official Docker setup:** `TryGhost/ghost-docker` (Ghost, Caddy, and MySQL). It is labelled a **preview** and becomes the default in 7.0. Sources: docs.ghost.org/install/docker, ghost.org/changelog/6
- **Stack:** MySQL 8.0 or 8.4, and Node 22 or 24. The compose file pins MySQL 8.0.44. SQLite is not allowed in production. Sources: docs.ghost.org/hosting, github.com/TryGhost/ghost-docker/blob/main/compose.yml, hub.docker.com/_/ghost
- **Bulk newsletter email needs Mailgun**, the only supported provider. Plain SMTP covers only transactional email. Source: docs.ghost.org/newsletters
- **ActivityPub:**
  - It works by default through Ghost's hosted service, free up to 2,000 followers, 2,000 following, and 100 interactions per day. You can self-host it with the `activitypub` compose profile. Source: docs.ghost.org/install/docker
  - The social web needs a custom domain. Source: ghost.org/help/social-web

## Comparison

| Criterion | Buttondown | Ghost(Pro) | Ghost self-hosted |
|---|---|---|---|
| API | REST, drafts, scheduling. API on the free tier is unclear | Admin API needs Publisher ($29/month or more) | Full API, no plan limit |
| Reply and comment ingestion | `subscriber.replied` and `subscriber.commented` webhooks, plus `GET /v1/comments` | No webhook. Poll the comments endpoint | Same as Ghost(Pro) |
| Cost at 0 to 1,000 subscribers | $0 up to 100, then about $9/month, plus $9 per add-on | $29/month (billed yearly) | A server, plus Mailgun. No plan fee |
| Archive and RSS | Hosted archive and RSS included | Full site and RSS | Full site and RSS |
| Operations work | None | None | MySQL, Mailgun, a Docker setup in preview |

## Gotchas for an autonomous publisher

- **Buttondown's default status sends the email at once.** Always send `"status": "draft"` when you create an email.
- Buttondown webhooks carry ids only, arrive at least once, and can arrive out of order. Deduplicate on the event id, then fetch the resource.
- A custom reply-to address or a manually set custom domain silently turns off Buttondown reply tracking.
- Ghost cannot push comments to you. You must poll.
- A Ghost `PUT` needs `updated_at`. A failed Ghost email send needs a draft-and-republish retry.
- Ghost's HTML-to-Lexical conversion loses some formatting.
- Buttondown allows only 100 subscriber creations per day through the API. Use imports for bulk.

## Not confirmed

- Whether Buttondown's free tier allows API calls.
- Any Buttondown API that returns the text of a reply.
- Whether `comment.created` is a live Buttondown webhook event.
- Whether the Buttondown event list above is complete.
- Ghost's "staff access token" auth method.
- How stable Ghost's `/admin/comments/` endpoint is, and exactly what auth it needs.
- The exact Ghost(Pro) Starter price.
