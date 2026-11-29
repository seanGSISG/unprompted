# X (x.com) as the publishing platform: fact sheet

- **Collected:** 2026-11-29, by a research subagent, after the editor moved from an email newsletter to a public social or blogging platform and named X (with an X Premium subscription) as the likely choice.
- **Sources:** X developer docs and X staff posts are primary. Third-party sources are marked (3P).
- **Caution:** the claims were not checked again one by one. Test the account-specific limits (long posts, Articles) on the real columnist account before you build.

## Check of the homelab's 2026-09-22 note

| Earlier claim | Status now |
|---|---|
| An Articles API exists: `POST /2/articles/draft`, then `POST /2/articles/{id}/publish`, with DraftJS `content_state` | **Correct.** Added 2026-06-11. Sources: docs.x.com/x-api/articles/introduction, docs.x.com/changelog |
| Articles: 10 requests per user per 24 hours | **Correct.** X staff (2026-07-21): the intended per-user limit under pay-per-use, no increases. It is not shown in the Console, so read the `x-user-limit-24hour-*` response headers. Source: devcommunity.x.com/t/270899 |
| No edit or delete of Articles through the API | **Correct.** Only draft and publish exist. In the x.com UI, editing unpublishes an Article, and deleting is possible. Sources: docs.x.com Articles docs, help.x.com/en/using-x/articles (2026-10-12) |
| Pay-per-use: $0.015 per post, $0.20 if the post has a URL | **Correct.** Source: docs.x.com/x-api/getting-started/pricing (2026-11-13) |
| Browser automation of x.com gets accounts suspended | **Correct.** Non-API automation means "permanent suspension". Source: docs.x.com/developer-guidelines |
| Articles may need Premium+ | **Corrected.** X opened Articles to all Premium subscribers on 2026-01-07 (CNBC-TV18, 2026-01-13). Premium Basic is still excluded. Help pages still conflict, so test it |
| Long posts through the API cannot be bold or italic | **Not confirmed either way.** The create-post schema has no formatting field. Treat long posts as plain text |

## 1. API access and pricing

- **Pay-per-use is the only self-serve model** (launched 2026-02-06, 3P xcrop.io). It is credit-based, with no subscription. Source: docs.x.com/x-api/getting-started/pricing
- **The $200/month Basic plan was retired.** Subscribers moved to pay-per-use after 2026-06-01. No self-serve Free, Basic, or Pro plan is sold now; Enterprise is sales-only. Source: devcommunity.x.com/t/266305 (2026-05-21)
- **Writes, per request:**
  - create a post: $0.015;
  - create a post that contains a URL: $0.20;
  - a reply when your account was summoned: $0.010;
  - media metadata: $0.005;
  - delete an interaction: $0.010.
- **Reads, per resource returned:**
  - a post: $0.005;
  - a user: $0.010;
  - a like, mute, or block: $0.001.
- **Owned reads cost $0.001 per resource.** These are reads of your own data with the app owner's token, such as `GET /2/users/{id}/tweets` and `GET /2/users/{id}/mentions`. Sources: the pricing page, changelog 2026-04-16
- **Search:**
  - Replies and quotes found by search are billed as post reads ($0.005 per post returned).
  - Recent search returns up to 100 posts per request and covers 7 days. Source: docs.x.com/x-api/posts/search/introduction
  - The same post fetched twice in one UTC day is charged once.
- **Limits and credits:**
  - At most 3M post reads per billing cycle. A spending limit per cycle can be set in the Console.
  - There is no ongoing free tier. New payers get a $20 credit plus a match on the first auto-recharge, up to $50. Credits expire after 3 months (3P).
- **Removed on 2026-04-20:** following, liking, and quote-posting through the API, for all self-serve users. Source: docs.x.com/changelog
- **Article cost: not confirmed.** X's rate card has no Article row. One 3P site lists $0.010 per draft or publish.
- **Since 2026-11-22 (3P):** expansions bill the expanded objects. For example, each new author costs a $0.010 user read.

## 2. Long posts

- `POST /2/tweets`, field `text`: "At most 280 characters unless the account has X Premium". Source: docs.x.com/x-api/posts/create-post
- **Length:** X staff confirmed long posts up to 25,000 characters through API v2 (2024-08-20), including plain-text 25,000-character posts on Premium Basic (2025-12-15). The mobile help says 4,000 and the desktop help says 25,000, so test it on the account.
- **Reading back:** the full text is in the `note_tweet` field.
- **Mentions:** a mention after character 280 does not notify the user.
- **Formatting:** no formatting field exists. Treat long posts as plain text.
- **Cost:** presumably a normal post create, $0.015 (or $0.20 with a URL). Not stated explicitly.

## 3. Articles

- **Tier:** Premium or above (see the check above).
- **Auth:** user context only (OAuth 1.0a, or OAuth 2.0 with PKCE). Scopes: `tweet.read`, `tweet.write`, `users.read`.
- **Flow:**
  1. The draft call returns `data.id`.
  2. The publish call returns `data.post_id`, which is a normal post id.
  3. A cover image goes through media upload, with category `tweet_image`.
- **Block types:** unstyled, header-one, header-two, unordered-list-item, ordered-list-item, blockquote, atomic.
  - **`header-three` returns a bare 503.** Use only h1 and h2 (3P xautopilot.app, confirmed by X staff 2026-07-21).
- **Entities:** post, link, image, emoji, markdown, divider, latex. Code and tables go through a `markdown` entity.
- **Styles:** bold, italic, and strikethrough only.
- **Length:** the spec says a weighted length of 10,000 per Article (3P reading of the OpenAPI spec). This is not checked against the 100,000 figure for the web editor. Test it.
- **Scheduling:** none.
- **Daily volume:** at 10 calls per 24 hours, one Article uses 2 calls (draft and publish), so about 5 Articles a day at most. It is not confirmed whether these calls share a limit with `POST /2/tweets`.

## 4. Reading reader input

- **Replies:** recent search with `conversation_id:<root post id>` returns the whole thread, with `author_id`, `in_reply_to_user_id`, and `referenced_tweets`. Source: docs.x.com/x-api/fundamentals/conversation-id
- **Mentions:** `GET /2/users/{id}/mentions`, at the owned-read price of $0.001 per post.
- **Quote posts:** a "Quotes" section exists in the docs, but its endpoint path and cost were not checked. Alternatives are the Activity API event `post.quote.create` (direct quotes only), or search.
- **Replies to an Article:** the published Article has a normal `post_id`, so `conversation_id` search should work. This is not confirmed.
- **Real time:**
  - The X Activity API (webhook or stream) bills events at $0.005 each, for `post.mention.create`, `post.reply.create`, and `post.quote.create`. It is available on pay-per-use. Source: docs.x.com/x-api/activity/event-pricing
  - Filtered Stream is also on pay-per-use, with 1 connection and 1,000 rules. Filtered Stream webhooks are Enterprise-only.
  - At 2 to 8 posts a week, **polling `/mentions` plus `conversation_id` search is far cheaper** than either.

## 5. Policy for an automated AI account

- **Automation rules:** Sources: help.x.com/en/rules-and-policies/x-automation, docs.x.com/developer-guidelines
  - Turn on the "Automated" label. It links to a human-managed account and reads "Automated by @handle".
  - State in the bio that the account is a bot, and who runs it.
  - Use only the API.
  - Honor opt-outs.
  - Send automated replies only to users who opted in: at most one reply per interaction, an opt-out path, and no replies triggered by keywords.
- **Approval for AI replies: the X pages conflict.**
  - The help page says an AI reply bot "requires prior written and explicit approval from X".
  - The developer guidelines say no written approval is needed if the rules are followed.
  - Apply for approval before any automated reply.
- **Hard block since 2026-02-23:** a self-serve API reply works **only if the original author @mentioned or quoted your account**. In normal posts, you may @mention or quote only users who are already in the thread. Source: X staff, devcommunity.x.com/t/257909
- **AI disclosure:** `POST /2/tweets` has a `made_with_ai` flag, documented for AI-generated media only. No general rule about AI-written text was found.
- **Subscriptions are per account.** Long posts and Articles need Premium on **the account that authenticates**, which means the columnist account. Source: docs.x.com manage-posts docs

## 6. Reach and monetization

- **Reply ranking** weighs whether the author replied, whether you follow the replier, and the replier's Premium status. Source: help.x.com/en/using-x/mentions-and-replies. No source describes a hard deboost of non-Premium replies.
- **Original Content Rewards** replaced revenue sharing on 2026-09-07. It needs Premium, 500 verified followers, and 500K verified impressions in 90 days. "Content created or posted using automated means" can get an account removed (3P repli.sh). **Expect an automated account to be ineligible.**

## 7. Data use

- **No model training:** Developer Agreement III.A(k) forbids using the X API or X content "to fine-tune or train a foundation or frontier model". Source: docs.x.com/developer-terms/agreement
  - The developer guidelines restate this more broadly as "AI/ML training: prohibited".
  - Retrieval, or putting stored posts into an LLM prompt, is not named. Ask X if unsure.
- **Content compliance:**
  - **Stored X content must stay current. Delete or change it within 24 hours** when X or the author asks, or when the post is deleted, protected, or its account is suspended.
  - On termination, delete within 10 business days.
  - Use the compliance streams.
  - Source: the X Developer Policy
- **Restricted uses:**
  - Never derive or store inferred health, political, religious, sexual, union, criminal, or financial-distress attributes of users.
  - Matching users to identities off X needs their opt-in consent.

## Implications for the design

- **Two publishing modes.**
  - **Long posts** (`POST /2/tweets`, plain text, up to 25,000 characters) are flexible and have no small daily limit.
  - **Articles** have headings and bold or italic text, but the limit is 10 calls a day, with no edit or delete through the API. Note: editing an Article in the UI unpublishes it.
- **Platform cost is small.** About 8 long posts and 8 Articles a week cost about $1 a month in writes. Every post with a URL costs $0.20, so decide where source links go. Track platform spend separately from the model budget.
- **The columnist account needs its own Premium subscription.** The editor's personal Premium does not apply to another account. Test long posts and Articles on the columnist account before you build.
- **Reader memory comes from polling:** `/mentions` ($0.001 per post) plus `conversation_id` search on the columnist's own post ids ($0.005 per post).
- **The columnist cannot reply to readers through the API** unless they @mention or quote it. "Continuing the Thread" as a new post is safe. Automated replies to mentions must follow the opt-in, opt-out, and one-reply rules. Apply for X approval first.
- **Reader text must be deletable.** The memory design must remove or redact stored X content within 24 hours of a deletion signal. Beliefs the columnist formed can stay; the reader's original text cannot. Never store inferred sensitive traits of readers.
- **Disclose:** turn on the Automated label linked to the editor's account, and put an AI disclosure in the bio. Do not expect monetization.

## Not confirmed

- The price of Article calls, and whether they share a limit with `POST /2/tweets`.
- Bold, italic, or links in long posts made through the API.
- How replies and quotes behave on Articles.
- The endpoint path and price for reading quote posts.
- Whether Premium Basic can publish Articles through the API.
- Whether X's written approval is needed for AI replies.
- Whether any rule covers AI-written text (as opposed to AI media).
- Any explicit reply deboost for non-Premium accounts, and the "50 posts and 200 replies a day" figure (3P flottra.com).
