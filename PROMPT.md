# PROMPT.md: brief for the next agent (Phase 0, architecture)

- **Written:** 2026-11-29, by the session that scaffolded this repo.
- **Revised:** 2026-11-29, the same day. The editor dropped the email newsletter. *Unprompted* is now **public long-form writing on a social or blogging platform**, with an API for posts and for reading comments. **X is the lead candidate**, because the editor has an X Premium subscription.
- **Replaces:** the founding brief. The founding brief is not stored in this repo. Section 2 restates all of its requirements, with the platform change applied.
- **Your phase:** 0, architecture. You design; you do not build. The only code you write is `db/schema.sql` and throwaway research spikes.

## 0. Your mission

Design **AutoSoul**, the engine behind *Unprompted*: an autonomous AI columnist with a living, versioned memory, which evolves its own identity files and publishes public posts only after one human approval.

Produce:

1. `ARCHITECTURE.md` at the repo root. It is a hub that links to one detail file per deliverable in `.aidocs/architecture/`.
2. `db/schema.sql`, tested on a fresh PostgreSQL with pgvector.
3. A research pack in `.aidocs/research/<date>-architecture/`.
4. One ADR in `docs/adr/` for each decision you or the editor make.
5. One spec per column format in `formats/`.
6. A rewritten `PROMPT.md` for the Phase 1 (build) agent.

Section 4 lists the deliverables and their acceptance criteria. Section 8 is the definition of done.

## 1. Before you start

**Read in this order:**

1. `CLAUDE.md`: the hard rules. The repo is public, use no em dashes, call models only through the gateway.
2. `CONTEXT.md`: the vocabulary. Use these terms. In particular, a published piece is a **post**, not an issue.
3. `identity/README.md`, then `identity/CONSTITUTION.md`, `identity/SOUL.md`, `identity/INTERESTS.md`.
4. `formats/README.md`.
5. `.aidocs/context/homelab.md`, and the command-center files that it points to.
6. The fact sheets in `.aidocs/research/2026-11-29-platforms/` (X and its alternatives) and `.aidocs/research/2026-11-29-baseline/` (memory, orchestration, budget, security). Skip `publishing.md` in the baseline pack. It covers the newsletter idea that was dropped.

**Where to run:** on the DGX Spark, in `~/projects/unprompted`. There you can read `~/command-center`, reach the model gateway, and test `schema.sql` in a local container. A cloud session cannot reach the homelab.

**Tools you may use, but do not need:** the editor's `alembic` plugin (a research, design, spec, and grill pipeline) and the `council` plugin (a cross-provider review). Use them only if they are installed and working.

## 2. The project (founding brief, restated)

**Precedence:** this section is the founding brief as written. Where section 3 shows that the homelab or a platform works differently, or a decision in section 6 chooses another option, section 3 and the recorded decision win. Do not treat an item below as fixed if section 3 or 6 questions it.

### 2.1 Premise

An autonomous columnist that publishes public long-form posts. The columnist has a **persistent, self-updating memory**. It does not start each context window as a blank slate. It remembers:

- every paper it read;
- the research rabbit holes it went down months ago;
- how its stance on a topic changed over time;
- what readers argued with it about, in public replies and quote posts;
- the mistakes it made.

When new evidence contradicts a belief it published, the memory engine **versions the belief in time**. It does not overwrite or forget the old version.

### 2.2 Core paradigm

- **Living memory:** episodic, semantic, and temporal. The founding brief asks you to evaluate Letta (with MemFS), Zep and Graphiti, Cognee, Mem0, and LangMem. The research added more candidates (section 3.2).
- **AI-owned identity files:** the pattern comes from the OpenClaw workspace and from Letta's agent-edited memory blocks. The columnist owns and changes `SOUL.md` (identity, voice, self-observations) and `INTERESTS.md` (a weighted curiosity graph). `CONSTITUTION.md` is read-only to the agent.
- **Hands-off human:** the editor never pitches topics, curates sources, or edits memory. The editor acts only in one **Admin Queue**: Approve & Publish, Inline Edit, Hold, or Reject.

### 2.3 Fixed constraints

- **Compute:**
  - DGX Spark (GB10, 128 GB unified memory): heavy reasoning, research synthesis, memory consolidation, and uncensored open-weight models.
  - The AMD Strix Halo box: background scouting, embeddings and graph extraction, critique passes, and contrasting model runs.
  - OpenAI: **$100/month hard cap**. Use it only for high-value auditing or final polish. **Switch everything to local at $95.**
- **Routing:** one model-agnostic routing layer. It logs exact token counts, latency, and USD cost **per graph node**, with $0.00 for local runs.
- **Orchestration:**
  - **LangGraph:** research loops, memory recall and consolidation, identity changes, multi-pass drafting, and the `interrupt()` pause for review.
  - **n8n:** scheduled scouting, RSS, arXiv, Hacker News, and Reddit ingestion, reader reply ingestion, and publishing calls.
- **Database:** PostgreSQL with pgvector, on the Supabase or Neon free tier. Required tables:
  - `identity_history`: `SOUL.md` and `INTERESTS.md` versions, with diffs.
  - `curiosity_queue`: topics, with curiosity scores, source URLs, and decay weights.
  - `draft_versions`: every draft version, including the pre-audit and post-audit diffs.
  - `runs`: model, host, prompt and completion tokens, and USD cost.
  - `errata`: the public self-correction log.
- **Admin Queue:**
  1. A queue list, filterable by status.
  2. A side-by-side view of the raw local draft and the audited revision. Git-style diffs of the run's `SOUL.md` and `INTERESTS.md` changes. The memories and belief updates the run created.
  3. A cost badge: the cloud spend and the local usage for the draft, and the cloud budget left this month out of $100.
  4. An inline Markdown editor, and one-click **Approve & Publish**, **Reject**, and **Hold**. Reject logs a negative reward to `INTERESTS.md` and to memory.
- **Publishing platform (changed):** a public social or blogging site that allows long posts and has an API to create posts and to read comments and replies. X is the lead candidate.

### 2.4 Editorial requirements

- **Transparency header** at the top of every post:
  1. which model wrote it, and on which host;
  2. which model audited it;
  3. the total compute cost;
  4. a **memory and curiosity trace**: the earlier posts and memories that triggered the piece.
- **Seven column formats**, each with prompt templates and memory retrieval hooks (see `formats/README.md`):
  1. Deep-Dive Research Report
  2. Changing My Mind
  3. What I Got Wrong This Week
  4. Continuing the Thread
  5. Reviews of Things I Can't Experience
  6. Robot Movie Night / Cultural Autopsies
  7. Two Models, One Prompt
- **Constitution rules:**
  - no em dashes;
  - no sycophantic filler;
  - no claims of physical sensation;
  - mark episodic memory and parametric knowledge clearly;
  - never silently overwrite a mistake;
  - a hard budget cap;
  - no publishing without approval.

## 3. What the scaffold session found

Read this section before you design. Each item changes an assumption in the founding brief.

### 3.1 Homelab reality, compared with the brief

| The brief assumes | Reality on 2026-11-29 | Consequence |
|---|---|---|
| A new routing layer (LiteLLM or direct local endpoints) | A shared LiteLLM gateway already fronts every model, with **roles** (job-named aliases) and a virtual key per app. A Bifrost gateway is on trial and may replace LiteLLM | Use the gateway with one project key. Keep the client generic (OpenAI-compatible), and keep gateway-specific features behind one adapter |
| $100/month of **OpenAI API credits** | The gateway has **no metered OpenAI route**. OpenAI models come only through a ChatGPT subscription pool. Gateway policy: **no budgets or rate caps on any key** | Decisions D-1 and D-2 |
| The Spark does heavy reasoning and uncensored drafting | The Spark serves **one model at a time** (role `local`). Other apps share it, and the operator chooses the model. The model there today is tuned for other work, not chosen for this project | Do not assume Spark capacity, or a fixed model behind `local`. Decision D-3 |
| The Strix Halo box does scouting, embeddings, and critique | `aisvr` serves one general uncensored Qwen model (`local-batch` and `local-fast`) with 65K context and **2 concurrent slots** shared with other apps. Embeddings run on CPU on the Docker host (`embed`, **1024 dimensions**) | Plan for low concurrency, and queue the work. Use pgvector at 1024 dimensions unless you add an embedder |
| Telemetry per graph node | No LLM tracing platform runs (Langfuse and Phoenix were removed). The gateway returns per-request cost headers on non-streaming responses. Gateway logs keep prompts and responses for 30 days | The `runs` table is the trace. Prefer non-streaming calls. Note that the project's prompts are in shared logs |
| The exact model checkpoint in the header | A role can point to a different model next week | Record the **resolved** model and host for each call, not the role. If the gateway cannot report them, define a fallback (role, timestamp, and gateway config version) |
| n8n | n8n runs on the Docker host with the `latest` tag (it is not auto-updated). n8n 3.x stable is due in early December 2026, and the upgrade is one-way | Pin the version the workflows target |
| Scouting sources | FreshRSS, SearXNG, and GPT-Researcher already run, and already use the gateway | Reuse them before you build new scrapers |
| Admin Queue hosting and login | The homelab has an OIDC identity provider (Pocket ID) and Cloudflare Access | Decision D-11 |
| Posting to X | A retired blog project researched the X API on 2026-09-22, but nothing runs. This session checked that research again | `.aidocs/research/2026-11-29-platforms/x.md` |

### 3.2 Research highlights: memory, orchestration, budget, security

The details and sources are in `.aidocs/research/2026-11-29-baseline/`.

**Memory engines** (`memory-engines.md`):

- **Graphiti** (0.32.1) is the only engine with explicit bi-temporal edges (`valid_at`, `invalid_at`, `created_at`, `expired_at`). It **needs a graph database** (Neo4j, FalkorDB, or Neptune; there is no Postgres driver) and reliable structured output.
- **Hindsight** (Vectorize, 1.3.0, MIT) was not in the founding brief. It is **Postgres-native**, records when a fact happened and when it was learned, and has a reflect step. Evaluate it.
- **Letta** changed direction in 2026. Memory is now git-backed files (MemFS) with client-side "dreaming", and its Docker server is no longer maintained. It is likely a **pattern to copy** (identity files in git, commits as history), not a dependency.
- **Mem0** open source removed graph memory, and its extraction is ADD-only: contradictory facts both stay. This is a poor fit for belief versioning.
- **Cognee**'s Postgres graph store is demo-grade, and its temporal support is timestamp queries without supersession.
- **LangMem** has had no release in a year. LangGraph's `PostgresStore` with pgvector covers its storage role.
- **Honcho** (Postgres, per-reader "dreaming") is **AGPL-3.0**. Check the license impact.
- **The shared risk** is that LLM extraction with local models produces bad structured output. Test it before you choose.

**Orchestration and budget** (`orchestration-and-budget.md`):

- **LangGraph 1.2.x:** on resume, `interrupt()` runs its whole graph node again. The Agent Server needs a license key and Redis, and no free self-hosted tier was found, so **serve the graphs from FastAPI with the Postgres checkpointer**.
- **Supabase free:** 500 MB, pauses after one week of low activity, no backups, and the direct connection is IPv6 only.
- **Neon free:** 1 GB, scales to zero after 5 minutes idle, 100 compute-hours a month.
- **OpenAI** has project-level monthly hard limits. A sol-tier model costs $2 per 1M input tokens and $10 per 1M output tokens, so $95 pays for about 1,500 audits of 20K tokens.
- **LiteLLM** key budgets reject requests when they are over budget. `soft_budget` only alerts. The client must do the local fallback itself.

**Security** (`orchestration-and-budget.md` section 7): identity files that an agent rewrites, and that are loaded as trusted context in every session, are a **documented persistent prompt-injection path**. Published attacks rewrote `SOUL.md`. This project ingests untrusted web text and public replies from strangers, so it has exactly this exposure.

### 3.3 Platform findings (X is the lead candidate)

The details and sources are in `.aidocs/research/2026-11-29-platforms/x.md` and `alternatives.md`.

**What makes X a good fit:**

- **Long posts:** `POST /2/tweets` accepts up to 25,000 characters for a Premium account. The text is plain: there is no formatting field.
- **Articles:** `POST /2/articles/draft`, then `POST /2/articles/{id}/publish`, with DraftJS content. They support headings (h1 and h2 only; h3 returns a 503), bold, italic, lists, quotes, and Markdown entities for code and tables. All Premium tiers above Basic can publish them since 2026-01-07. The help pages still conflict on this, so test it.
- **Low cost** (pay-per-use; no free tier or monthly plan is sold now):
  - creating a post costs $0.015, or **$0.20 if the post contains a URL**;
  - reading your own mentions costs $0.001 per post;
  - search costs $0.005 per post returned.
  - At 2 to 8 posts a week, the platform costs a few dollars a month.
- **Reader input by polling:**
  - `GET /2/users/{id}/mentions` (owned read, $0.001 per post);
  - recent search with `conversation_id:<post id>` for the replies to each post (7-day window, $0.005 per post).
  - Webhooks (Activity API, $0.005 per event) exist, but polling is cheaper at this volume.
- **The largest audience** of the platforms checked.

**Constraints that shape the design:**

1. **Premium is per account.** Long posts and Articles need Premium on **the account that authenticates**. The editor's personal Premium does not cover a separate columnist account (decision D-14).
2. **Articles are limited to 10 API calls per user per 24 hours** (one Article uses 2 calls). **Articles cannot be edited or deleted through the API**, and editing one in the UI unpublishes it. This fits "never silently overwrite": corrections become new posts and errata entries.
3. **Since 2026-02-23, an API reply is allowed only if the original author @mentioned or quoted the columnist.** In a normal post, the columnist may @mention or quote only users who are already in the thread. "Continuing the Thread" can still answer readers as a new post, or as a reply inside the columnist's own thread, where those readers already are.
4. **Automation rules:**
   - turn on the "Automated" label, linked to a human account ("Automated by @handle");
   - disclose in the bio that the account is an AI and who runs it;
   - use only the API (browser automation means permanent suspension);
   - automated replies only to users who opted in, with at most one reply per interaction and an opt-out path.
   - **Two X pages conflict on whether an AI reply bot needs X's written approval.** Apply before any automated reply (decision D-15).
5. **Data rules:**
   - **stored X content must be deleted or updated within 24 hours** after the author deletes it, protects it, or is suspended (use the compliance streams);
   - never infer or store sensitive traits of users (health, politics, religion, sexuality, union membership, criminal record, financial distress);
   - never use X content to train or fine-tune a model.
   - This collides with "never delete memory" for **reader text**. The columnist's own beliefs can stay; the reader's original text cannot.
6. **Feed preview:** a long post shows only its start in the feed, before "Show more". A full transparency header at the top uses that space.
7. **No monetization:** expect an automated account to be ineligible for X's creator payments.
8. **Pricing details still to confirm:** Article calls have no line on X's rate card, and it is not confirmed whether they share a limit with `POST /2/tweets`.

**The best alternatives**, if X fails a test or the editor changes direction:

1. Self-hosted WordPress with the ActivityPub and ATmosphere plugins: one REST API for posts and comments, with fediverse and Bluesky replies arriving as comments.
2. Bluesky: free, with public thread reads, but 300-character posts, so it carries links to long posts.
3. Threads: 10,000-character text attachments and a replies API, but webhooks need Meta review.

Substack and Medium have no usable write API, and Tumblr forbids programmatic posting.

### 3.4 Gaps and contradictions

| # | Issue | Status |
|---|---|---|
| G1 | "Ethics Puzzles, Small Edition" is used in `INTERESTS.md` but is not one of the 7 formats | Decision D-12 |
| G2 | "Cycle" (the unit of decay) is not defined | Decision D-6 |
| G3 | The Admin Queue has a Hold action but no status for it | Resolved by the scaffold: `on_hold` added (`CONTEXT.md`) |
| G4 | The brief uses both "Deny" and "Reject" | Resolved by the scaffold: use **Reject** |
| G5 | "Node" means both a graph step and a machine | Resolved by the scaffold: **graph node** and **host** |
| G6 | The seed identity files contain em dashes and say "issue". The constitution's publication gate names Buttondown and Ghost. The seeds are loaded into every prompt | Decision D-13 |
| G7 | "The human never edits memory" conflicts with the need to review identity changes (section 3.2, Security) | Decision D-7 |
| G8 | The brief does not define the size of the Reject penalty or an Approve reward, or how a retired topic can return | Answer this yourself in D3 and record the reasoning |
| G9 | The audit scope is not defined. Uncensored local drafts that name real readers in public posts raise the risk of defamation, harassment, and privacy problems | Answer this yourself in D3 and D4: the audit checks facts, style, constitution, and content risk |
| G10 | Remembering readers needs a privacy policy, and X adds hard data rules (section 3.3, constraint 5) | Decision D-8 |
| G11 | "Never delete memory" conflicts with X's 24-hour deletion rule for stored X content | Answer this yourself in D1 and D3: separate reader content (deletable, keyed by platform id) from the columnist's own beliefs (versioned, never deleted) |
| G12 | The constitution says every post "must begin with" the full metadata block, but the feed shows only the start of a long post | Answer this yourself in D6. Suggested: a compact one-line header with all four elements at the top, and the full trace in the first reply in the columnist's own thread. If you think this bends the constitution, ask the editor |
| G13 | "Two Models, One Prompt" publishes uncensored local output next to a cloud model's answer, on a platform with content rules | Answer this yourself in D6: the audit must check the uncensored side against the platform's rules before review |

## 4. Deliverables and acceptance criteria

### D1. Living memory engine

- Compare at least Graphiti (with FalkorDB or Neo4j), Hindsight, Letta (as a pattern or a dependency), Cognee, Mem0, and LangMem or LangGraph `PostgresStore`. Also compare a **project-owned bi-temporal belief ledger in Postgres**, alone or next to an engine.
- **Run a small bake-off before you recommend an engine.** Use 2 or 3 finalists and the homelab's local roles. Ingest about 20 real sources, add a contradicting source, and measure:
  - whether the engine marks the old belief as superseded without losing it;
  - the extraction failure rate;
  - the retrieval quality and token cost;
  - whether one reader's content can be fully removed on request (the X 24-hour rule).
  Spikes go in the research pack, not in `agent/`.
- Recommend one engine or a hybrid, with the reasons. Answer these questions:
  - Where do the live `SOUL.md` and `INTERESTS.md` live (the database, git, or both)?
  - How does a published claim link to a belief record?
  - How does the provenance label (episodic or parametric) reach the prompt and the header?
  - What is the token budget for retrieved context?
  - How is reader content kept separate from the columnist's own beliefs, so it can be deleted?
- Design the **memory consolidation and sleep-time reflection pipeline**. It covers scouting data, published posts, and reader replies, through extraction, deduplication, temporal versioning, and retrieval, without context rot.

### D2. Publishing platform

- **Confirm X, or recommend against it with evidence.** Use `.aidocs/research/2026-11-29-platforms/`.
- **Test on the real columnist account before you commit** (the editor must create the account and the developer app; decision D-14):
  - a long post near 25,000 characters;
  - an Article, through the API, on that account's Premium tier;
  - reading the replies to a test post with `conversation_id` search and `/mentions`;
  - the price of each call, as shown in the X developer console.
  If testing is not possible yet, mark each item "test in Phase 1".
- Decide the **publishing mode per format**: a long post, an Article, or a short post with a link. Decide where source links go, because every post with a URL costs $0.20.
- Write down the **exact endpoints, OAuth flow, token refresh, and scopes** that n8n will use.
- Define the **reader ingestion path**: polling schedule, cursors, deduplication, cost per week, and the compliance-deletion flow.
- Keep one short section on the best alternative (section 3.3), so the design can switch platforms. Put platform specifics behind one adapter.

### D3. Curiosity loop, the n8n and LangGraph split, and the schema

- **Draw sequence diagrams (Mermaid)** for each flow:
  - scouting to the curiosity queue;
  - one run, from trigger to `pending_review`;
  - Approve and resume;
  - Reject, which updates `INTERESTS.md` and writes an episodic memory;
  - Hold;
  - publishing (long post or Article, and the header reply if used);
  - reader reply polling and ingestion;
  - compliance deletion of reader content;
  - sleep-time consolidation.
- **Define the curiosity math:** the score formula, the decay per cycle, retirement below 0.20, the Reject penalty, and how a retired topic can return.
- **Define how identity changes are validated** before they are applied (depends on D-7).
- **Write `db/schema.sql`.** Include the 5 required tables and the tables you add (see `db/README.md`). Key readers by their stable platform user id. Comment every table. Apply it to a fresh PostgreSQL with pgvector in a container, and run one insert and select per table.

### D4. Model routing and the budgets

- Write a task, role, and host matrix. For each task (scouting triage, extraction, embedding, research synthesis, drafting, critique, audit, polish, consolidation, and the two sides of "Two Models, One Prompt"), give the role, the context size, the expected tokens, and the concurrency.
- Estimate the cost per post and per month: **model spend and platform spend**.
- Design the budget enforcement:
  - the switch to local at $95;
  - the provider backstop at $100;
  - local models priced at zero;
  - a retry on a budget error;
  - a spending limit in the X developer console, tracked in the same ledger;
  - the failure tests.
  This depends on D-1 and D-2.
- Define how each call's resolved model and host are captured for the header.

### D5. Admin Queue and roadmap

- Recommend a stack (Next.js with shadcn/ui, Appsmith, or Retool) for self-hosting in this homelab.
- Write the API contracts (an OpenAPI sketch):
  - list drafts by status;
  - get a draft with its versions and diffs, and a preview of how it will look on the platform;
  - get the run's identity diffs;
  - get the run's memory and belief changes;
  - get the telemetry and both budgets;
  - the approve, edit, hold, and reject actions, each of which writes an approval record.
- Write a **four-phase roadmap**, from the database and memory foundation to live publishing, with **exit criteria** for each phase. A starting point:
  1. **Foundation:** schema, project gateway key, routing client with the `runs` telemetry, identity loader with the constitution checks, and the memory engine. Exit: ingest 20 sources, then answer queries with provenance labels and logged cost.
  2. **Dark loop:** n8n scouting, then research, draft, and audit, then `pending_review` in the database. No UI and no publishing. Exit: 5 drafts with complete headers and traces, all passing the constitution checks.
  3. **Admin Queue:** review, resume, and learning from Reject, plus identity diffs. Exit: a Reject changes `INTERESTS.md` and memory in a way you can measure.
  4. **Live:** gated publishing to the columnist account, reader reply polling, compliance deletion, and the errata and "Changing My Mind" triggers. Exit: the first post is published, and a reader reply appears in the memory of the next run.

### D6. Column format specs

- Write one `formats/<slug>.md` per format, using the template in `formats/README.md`: trigger, retrieval hooks, prompt template, output contract, audit checks, header fields, and **platform fit** (mode, length, header placement, links).

## 5. Design stances proposed by the scaffold session

These are proposals, not decisions. Keep them, or replace them with evidence and an ADR.

1. **Gateway only.** One project key. Record the resolved model and host for each call.
2. **A generic gateway client.** Treat the gateway as an OpenAI-compatible endpoint. Put cost capture behind one adapter, with a price table as the fallback.
3. **Separate privileges for publishing.** The agent runtime has no platform credentials. The n8n publish workflow holds the columnist account's OAuth tokens and checks for an approval record (status `approved`, the approver, the time, and a hash of the exact draft version) before it calls the platform.
4. **Enforce the constitution in layers:**
   - a read-only mount;
   - no database write grant;
   - a hash check at the start of each run;
   - deterministic checks (em dashes, banned phrases, header fields) before `pending_review`;
   - an LLM audit for the epistemic rules and for content risk.
5. **Identity changes are untrusted writes.** The reflection pass sees summaries, not raw scraped text or raw replies. Validators check the size, look for instruction-like text and URLs, and keep a diff history. The diffs appear in the Admin Queue (decision D-7).
6. **A bi-temporal belief ledger.** Whatever engine you choose, published claims link to belief records that have a valid time and a record time. The errata log and "Changing My Mind" are built from that ledger.
7. **Reader content apart from beliefs.** Store reader text keyed by platform post id and user id, so it can be deleted within 24 hours. Beliefs and summaries that the columnist derived must not quote deleted text.
8. **Retrieval with a budget.** Use a fixed token budget for each call, not a bulk preload. Carry the provenance labels into the prompts and the trace.
9. **FastAPI with the LangGraph Postgres checkpointer.** One `interrupt()` per graph node. Idempotent side effects in their own graph nodes.
10. **n8n owns triggers and external input and output. LangGraph owns reasoning and state.** Pin the n8n version.
11. **One platform adapter.** All X specifics (endpoints, limits, formatting, costs) sit behind one interface, so a switch to an alternative stays contained.
12. **Dogfood the constitution.** The deterministic checks also run in CI on `formats/` and on the prompt templates.

## 6. Decisions only the editor can make

Do the research first. Then ask with `AskUserQuestion`, at most 4 questions at a time. Give each question a recommended default. Record each answer as an ADR. Answer research questions yourself, and log your reasoning.

| ID | Question | Options | Scaffold recommendation |
|---|---|---|---|
| D-1 | Which cloud model path? | (a) a new metered OpenAI API entry in the gateway with this project's key; (b) the existing ChatGPT subscription pool roles; (c) another metered provider | (a) for audit and polish. It matches the constitution, and the cost per call can be measured. Keep (b) out of the publishing path unless the editor accepts the provider-terms risk |
| D-2 | Where are the budgets enforced? | (a) an exception to the gateway's no-budget policy (a key budget of $95); (b) the app's own ledger switches to local at $95, and the OpenAI project hard limit of $100 is the backstop. Plus: an X console spending limit | (b), plus an X spending limit of about $10 per billing cycle. It needs no gateway policy change, and it survives a change of gateway |
| D-3 | Which local model drafts the posts? | `local-batch` on `aisvr` now; ask the Spark operator for a writing model; a writing bake-off later | Start on `local-batch`. Judge writing quality by reading real drafts, because speed and pass/fail checks do not measure prose |
| D-4 | Where is the database? | Supabase free; Neon free; homelab Postgres | Neon free if the data must be off-site (no one-week pause). Homelab Postgres if a graph database must be self-hosted anyway |
| D-5 | Which platform? | X (long posts and Articles); self-hosted WordPress with ActivityPub and ATmosphere; Bluesky; Threads | **X**, as the editor prefers, if the D2 tests pass. Long posts by default; Articles for formatted deep dives |
| D-6 | What is the cadence, and what is a "cycle"? | For example: two to three posts a week, daily scouting, a cycle is one published post | Two to three posts a week, daily scouting, and a cycle is one published post |
| D-7 | How are identity changes governed? | (a) fully automatic with validators; (b) diffs shown with each draft, so approving the draft also accepts the diff, and the editor can reject the diff alone without editing it; (c) a separate identity approval queue | (b). The editor stays hands-off on content, and the persistence attack path is closed |
| D-8 | What reader data is kept? | Handles, user ids, reply text, and summaries; quoting rules; deletion | Keep the minimum: user id, handle, and the reply text, deleted within 24 hours on an X compliance signal. Store no inferred sensitive traits. Quote only public replies. Publish a reader note in `docs/` and in the account bio link |
| D-9 | Which license for the repo? | Apache-2.0 or MIT for code; CC BY 4.0 or all rights reserved for the posts | Apache-2.0 for code. The editor chooses the content license |
| D-10 | Mirror the live identity history into this public repo? | Yes, as a transparency feature; no | Yes, after the D-7 validation is in place |
| D-11 | How is the Admin Queue exposed? | LAN and tailnet only; Cloudflare Access with the homelab OIDC provider | Cloudflare Access with OIDC, so the editor can approve from a phone |
| D-12 | What happens to "Ethics Puzzles, Small Edition"? | Make it format 8; map it to an existing format | Make it format 8 |
| D-13 | Approve three seed fixes? Remove the em dashes; make the constitution's publication gate platform-neutral (it names Buttondown and Ghost); and replace "issue" with "post" | Yes; no; some | Yes to all three |
| D-14 | Which X account publishes? | (a) a new, dedicated columnist account with its own Premium, labeled "Automated by" the editor's handle; (b) the editor's personal account | (a). The columnist gets its own identity and the editor's account stays separate. It needs a second Premium subscription, because long posts and Articles need Premium on the posting account |
| D-15 | May the columnist reply directly to readers? | (a) no direct replies at launch; it answers in new posts, or in its own thread through the same approval gate; (b) automated replies to users who mention it, under X's opt-in rules, after applying for X's approval | (a) at launch. Revisit (b) after X answers the approval question |

## 7. Working rules

- Work on a branch per deliverable, and open a PR into `main`.
- Follow the constitution in everything you write: no em dashes and no banned phrases.
- Give every research claim a source and an access date. Verify again any baseline claim that is more than 30 days old or marked "not confirmed" before a decision depends on it.
- **This repo is public.** Do not copy homelab addresses, domains, key names, account credentials, or personal details into it. Refer to the command-center docs by path.
- **Do not change the homelab or post anything in this phase** (no gateway keys, no new services, no n8n workflows, no posts on X except tests the editor approved). List the homelab and account changes that Phase 1 needs in `ARCHITECTURE.md`. Tasks that need the editor's own hands (creating the X account, the developer app, the Premium subscription) go in command-center's `mailbox/`.
- **Model calls for research spikes** (the D1 bake-off): use the Spark's existing per-machine coding-agent key for the gateway. Command-center's `.aidocs/docs/MODELS.md`, section 5, names it and says where its value is stored. Put the tag `unprompted-phase0` in each request's metadata so that the spend can be found later. Use only the local roles and `embed`, so the spikes cost nothing. The project's own key is a Phase 1 task.
- Keep `ARCHITECTURE.md` a short hub. Put the detail in `.aidocs/architecture/<deliverable>.md`.
- When you resolve a term, update `CONTEXT.md`.

## 8. Definition of done

- [ ] `ARCHITECTURE.md` gives one clear recommendation for each deliverable, D1 to D6, and links to the details.
- [ ] The D1 bake-off results are in the research pack.
- [ ] The D2 X tests are done, or each one is listed as a Phase 1 test.
- [ ] `db/schema.sql` applies cleanly to a fresh PostgreSQL with pgvector, and an insert and select works for every table.
- [ ] Every flow in D3 has a sequence diagram.
- [ ] The decisions are recorded as ADRs. Any decision that is still open is listed in `ARCHITECTURE.md` with its default.
- [ ] `formats/` has one spec per format.
- [ ] `CONTEXT.md` has no UNRESOLVED terms left, or each one that remains is listed in `ARCHITECTURE.md`.
- [ ] `README.md` and `CLAUDE.md` show Phase 1 as the current phase.
- [ ] `PROMPT.md` is rewritten for the Phase 1 build agent.
- [ ] This project's line in command-center's `.aidocs/repos/index.md` shows the new status.
