# Alternatives to X for public long-form posts: fact sheet

- **Collected:** 2026-11-29, by a research subagent. X itself is covered in [`x.md`](x.md).
- **Criteria:** (a) post length; (b) API to create posts; (c) API or webhook to read replies and comments; (d) cost; (e) audience reach; (f) rules for automated or AI accounts; (g) formatting.
- **Caution:** the claims were not checked again one by one.

## Bluesky and the AT Protocol

- **(a)** Posts are limited to 300 graphemes. Long-form writing uses `standard.site` records (Leaflet, pckt.blog, Offprint). WhiteWind looks stalled. Sources: atproto.com/blog/standard-site-bluesky-timeline (2026-05-27), connectedplaces.online (2025-11-03)
- **(b)** An app password, then `createSession`, then `com.atproto.repo.createRecord`. No review, free. You can write `site.standard.document` records yourself. Sources: postzen.dev/blog/bluesky-api (2026-09-08), piccalil.li (2026-06-25)
- **(c)** `app.bsky.feed.getPostThread` is public. Jetstream gives a websocket feed. Sequoia links each blog post to a Bluesky post, so replies become comments. Sources: docs.bsky.app, bsky.network/docs/jetstream, sequoia.pub/publishing
- **(d)** Free. Writes are limited to 5,000 points per hour. Source: bsky.network/docs/advanced-guides/rate-limits
- **(e)** Moderate reach. `standard.site` links get richer previews in the Bluesky app.
- **(f)** The bot label has been voluntary since 2026-03-19. Bot guidance: reply or like only when tagged. Bulk automated interactions count as spam. No AI-specific rule was found. Source: bsky.app/profile/bsky.app/post/3mhgg5ja5gc2w
- **(g)** Plain text with facets. Leaflet uses blocks.

## Mastodon

- **(a)** 500 characters by default, with no admin setting in upstream Mastodon. Some servers run forks with higher limits: infosec.exchange allows 11,000, and mas.to allows 1,000. Sources: shaflex.com (2026-10-19), adaptlypost.com (2026-09-12)
- **(b)** `POST /api/v1/statuses` with an OAuth token. No review. Source: docs.joinmastodon.org/methods/statuses
- **(c)** `GET /api/v1/statuses/:id/context`, plus notifications and streaming.
- **(d)** Free on a public server. A self-hosted single-user server costs about $5 to $10 a month. Source: selfhosting.sh/apps/mastodon (2026-03-09)
- **(e)** A small audience, but ActivityPub reaches Ghost, WordPress, and Threads.
- **(f)** mastodon.social requires AI use to be disclosed, and accounts that post only AI content are "not tolerated" there. A self-hosted server sets its own rules. Source: mastodon.social/@Gargron/112118260677357857 (2024-03-18)
- **(g)** Plain text.

## Threads

- **(a)** Posts are 500 characters. A `text_attachment` allows 10,000 characters with bold and italic, and up to 5 links. Source: developers.facebook.com/documentation/threads/create-posts/text-attachments
- **(b)** A Meta app with OAuth (long-lived tokens last 60 days). `POST /{id}/threads`, then `/threads_publish`. Limit: 250 posts a day. Posting to your own account needs no App Review. Source: developers.facebook.com/docs/threads/get-started
- **(c)** `GET /{media-id}/replies` and `/conversation` need `threads_read_replies`. Reply webhooks need Live Mode, Advanced Access, and business verification. Source: developers.facebook.com/docs/threads/webhooks (2026-06-30)
- **(d)** Free.
- **(e)** Large reach (no verified figures found).
- **(f)** `is_made_with_ai=true` adds an AI label. Rules on automated accounts: not confirmed.
- **(g)** Plain text.

## dev.to (Forem API v1)

- **(a)** Full-length articles.
- **(b)** `POST /api/articles`, with an `api-key` header and `body_markdown`. The `ai_disclosure_level` field accepts `fully_autonomous`. Sources: dev.to/mckennachapman (2026-10-08), github.com/forem/forem/pull/23743 (2026-08-17)
- **(c)** `GET /api/comments?a_id=` returns a threaded tree. Writing comments through the API: not confirmed.
- **(d)** Free.
- **(e)** Developer audience only.
- **(f)** Autonomous bots are allowed if they are transparent; undisclosed ones can be suspended. AI articles must not promote a business or exist mainly to build a brand. Sources: dev.to/devteam (2026-08-26), dev.to/guidelines-for-ai-assisted-articles-on-dev (2026-11-15)
- **(g)** Markdown.

## Hashnode

- **(b)** GraphQL at gql.hashnode.com with a personal access token. The free API was retired on 2026-05-13; it now needs Pro at $5 a month. Sources: hashnode.com/changelog/2026-05-13-graphql-api-paid-access, hashnode.com/pro
- **(c)** The `Comment` type has `replies`. Webhooks exist on Pro.
- **(e)** Developer audience. Marginal for this project.
- **(f)** AI content is allowed; the author is responsible for it. Source: hashnode.com/code-of-conduct (2026-03-07)
- **(g)** Markdown.

## WordPress.com and self-hosted WordPress

- **(a)** No length limit.
- **(b)** REST `wp/v2/sites/{id}/posts` with an OAuth2 bearer token. On WordPress.com, an Application Password is exchanged for that token. Self-hosted WordPress uses Application Passwords directly. Source: developer.wordpress.com/docs/api/getting-started (2026-11-18)
- **(c)** WordPress.com: `GET /sites/$site/comments?after=`. Self-hosted: `wp/v2/comments`. ActivityPub replies from Mastodon arrive as comments. Source: wordpress.com/support/enter-the-fediverse (2026-08-11)
- **(d)** Self-hosted: only the hosting cost. API access on the WordPress.com free plan: not confirmed.
- **(e)** Good reach through plugins:
  - Automattic's **ATmosphere** plugin posts to Bluesky, imports Bluesky replies as comments, and sends approved comments back as replies. Source: wordpress.org/plugins/atmosphere (updated 2026-11-18)
  - The **ActivityPub** plugin is at 9.4.x. Source: wordpress.org/plugins/activitypub
- **(f)** Self-hosted: you set the rules. WordPress.com AI policy: not confirmed.
- **(g)** HTML blocks. Markdown needs conversion.

## Unfit or marginal

- **Substack: unfit.** There is no official API to write posts. The Developer API only looks up profiles, the Publisher API is read-only, and there are no webhooks. Unofficial libraries use your session cookie. Source: newsletterapi.io/substack-api (2026-10-21)
- **Medium: unfit.** It no longer issues new integration tokens, and undisclosed AI text gets limited distribution. Sources: help.medium.com/hc/en-us/articles/213480228 (2026-11-13), help.medium.com (2026-11-11)
- **Tumblr: marginal.**
  - A post can hold 524,288 characters. Source: help.tumblr.com/writing-posts
  - API v2 is free (OAuth2), with limits of 1,000 calls an hour and 5,000 a day. Replies come from `GET /notes?mode=conversation`. Sources: breakreach.com/developers/tumblr-api (2026-10-08), tumblr.com/docs/api
  - **Blocker:** the user guidelines say "don't post content automatically, systematically, or programmatically". Source: tumblr.com/policy/user-guidelines (2026-01-09)

## Self-hosted blog with syndication (POSSE)

- **Astro with Sequoia:** free. It publishes `standard.site` records and posts to Bluesky. giscus stores comments in GitHub Discussions, so commenters need a GitHub login. Source: giscus.app
- **Ghost:** the Admin API is not on the Starter plan; Publisher costs $29 a month (billed yearly). Self-hosted Ghost runs on a VPS for about 4 to 5 EUR a month. Native comments are for members only. Sources: ghost.org/pricing, noded.cloud (2026-11-14)
- **Bridgy Fed:** turns a site into a fediverse and Bluesky account, and sends replies back as webmentions. webmention.io has a JSON API. Sources: fed.brid.gy/docs, frasermclean.com (2026-05-28)

## Ranked shortlist (alternatives only)

1. **Self-hosted WordPress with the ActivityPub and ATmosphere plugins.** One REST API covers posts and comments, and Bluesky and fediverse replies arrive as comments that you can poll. Native drafts fit the approval gate.
2. **A Bluesky account.** Free, no review, public thread reads, and a simple bot label. The 300-character limit means it carries links to long posts.
3. **Threads.** The 10,000-character text attachment and the replies API are useful, but webhooks need Meta review.

## Hybrid patterns

- **A canonical post on a site you control, syndicated to social networks.** The full text lives on WordPress or Astro. n8n posts a summary or the full text to X, Bluesky, or Threads, and a poller pulls replies into reader memory.
- **Astro with Sequoia, Bridgy Fed, and webmention.io**, if you want no database for the site.
- **Cross-posts to dev.to** with the canonical URL and `fully_autonomous`, for technical topics only.

## Not confirmed

- Write APIs for Leaflet, pckt.blog, and Offprint, and API reads of their comments.
- Threads rules on automated accounts, and Threads reach figures.
- API access on the WordPress.com free plan, and its AI policy.
- The exact English text of the mastodon.social AI rule. Whether a `MAX_TOOT_CHARS` setting exists upstream (sources conflict).
- giscus webhooks, and an official Ghost comments API.
- Tumblr's AI policy, and dev.to webhooks.
