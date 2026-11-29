# PROMPT.md: brief for the next agent (Phase 0, architecture)

- **Written:** 2026-11-29, by the session that scaffolded this repo.
- **Replaces:** the founding brief. The founding brief is not stored in this repo. Section 2 restates all of its requirements.
- **Your phase:** 0, architecture. You design; you do not build. The only code you write is `db/schema.sql` and throwaway research spikes.

## 0. Your mission

Design **AutoSoul**, the engine behind *Unprompted*: an autonomous AI columnist with a living, versioned memory, which evolves its own identity files and publishes only after one human approval.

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
2. `CONTEXT.md`: the vocabulary. Use these terms.
3. `identity/README.md`, then `identity/CONSTITUTION.md`, `identity/SOUL.md`, `identity/INTERESTS.md`.
4. `formats/README.md`.
5. `.aidocs/context/homelab.md`, and the command-center files that it points to.
6. The three fact sheets in `.aidocs/research/2026-11-29-baseline/`.

**Where to run:** on the DGX Spark, in `~/projects/unprompted`. There you can read `~/command-center`, reach the model gateway, and test `schema.sql` in a local container. A cloud session cannot reach the homelab.

**Tools you may use, but do not need:** the editor's `alembic` plugin (a research, design, spec, and grill pipeline) and the `council` plugin (a cross-provider review). Use them only if they are installed and working.

## 2. The project (founding brief, restated)

### 2.1 Premise

An autonomous, recurring publication. The columnist has a **persistent, self-updating memory**. It does not start each context window as a blank slate. It remembers:

- every paper it read;
- the research rabbit holes it went down months ago;
- how its stance on a topic changed over time;
- what readers argued with it about;
- the mistakes it made.

When new evidence contradicts a belief it published, the memory engine **versions the belief in time**. It does not overwrite or forget the old version.

### 2.2 Core paradigm

- **Living memory:** episodic, semantic, and temporal. The founding brief asks you to evaluate Letta (with MemFS), Zep and Graphiti, Cognee, Mem0, and LangMem.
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

### 2.4 Editorial requirements

- **Transparency header** at the top of every issue:
  1. which model wrote it, and on which host;
  2. which model audited it;
  3. the total compute cost;
  4. a **memory and curiosity trace**: the earlier issues and memories that triggered the piece.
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

### 3.2 Research highlights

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

**Publishing** (`publishing.md`):

- **Buttondown** has `subscriber.replied` and `subscriber.commented` webhooks, and `GET /v1/comments`. It is free up to 100 subscribers, then about $9/month to 1,000, and comments and tagging are $9 add-ons each.
  - **`POST /v1/emails` sends immediately unless `status` is `"draft"`.**
  - It is not confirmed that the API is available on the free tier, or that any API returns reply text.
- **Ghost** has **no comment or reply webhook**, so you must poll. Ghost(Pro) Starter has no Admin API: Publisher costs $29/month. Self-hosting needs MySQL 8 and Mailgun, and its Docker setup is a "preview".

**Orchestration and budget** (`orchestration-and-budget.md`):

- **LangGraph 1.2.x:** on resume, `interrupt()` runs its whole graph node again. The Agent Server needs a license key and Redis, and no free self-hosted tier was found, so **serve the graphs from FastAPI with the Postgres checkpointer**.
- **Supabase free:** 500 MB, pauses after one week of low activity, no backups, and the direct connection is IPv6 only.
- **Neon free:** 1 GB, scales to zero after 5 minutes idle, 100 compute-hours a month.
- **OpenAI** has project-level monthly hard limits. A sol-tier model costs $2 per 1M input tokens and $10 per 1M output tokens, so $95 pays for about 1,500 audits of 20K tokens.
- **LiteLLM** key budgets reject requests when they are over budget. `soft_budget` only alerts. The client must do the local fallback itself.

**Security** (`orchestration-and-budget.md` section 7): identity files that an agent rewrites, and that are loaded as trusted context in every session, are a **documented persistent prompt-injection path**. Published attacks rewrote `SOUL.md`. This project ingests untrusted web text and reader replies, so it has exactly this exposure.

### 3.3 Gaps and contradictions

| # | Issue | Status |
|---|---|---|
| G1 | "Ethics Puzzles, Small Edition" is used in `INTERESTS.md` but is not one of the 7 formats | Decision D-12 |
| G2 | "Cycle" (the unit of decay) is not defined | Decision D-6 |
| G3 | The Admin Queue has a Hold action but no status for it | Resolved by the scaffold: `on_hold` added (`CONTEXT.md`) |
| G4 | The brief uses both "Deny" and "Reject" | Resolved by the scaffold: use **Reject** |
| G5 | "Node" means both a graph step and a machine | Resolved by the scaffold: **graph node** and **host** |
| G6 | The seed identity files contain em dashes, and they are loaded into every prompt | Decision D-13 |
| G7 | "The human never edits memory" conflicts with the need to review identity changes (section 3.2, Security) | Decision D-7 |
| G8 | The brief does not define the size of the Reject penalty or an Approve reward, or how a retired topic can return | Answer this yourself in D3 and record the reasoning |
| G9 | The audit scope is not defined. Uncensored local drafts and named readers raise the risk of defamation and privacy problems in public issues | Answer this yourself in D3 and D4: the audit checks facts, style, constitution, and content risk |
| G10 | Remembering readers "by name or handle" needs a privacy policy | Decision D-8 |

## 4. Deliverables and acceptance criteria

### D1. Living memory engine

- Compare at least Graphiti (with FalkorDB or Neo4j), Hindsight, Letta (as a pattern or a dependency), Cognee, Mem0, and LangMem or LangGraph `PostgresStore`. Also compare a **project-owned bi-temporal belief ledger in Postgres**, alone or next to an engine.
- **Run a small bake-off before you recommend an engine.** Use 2 or 3 finalists and the homelab's local roles. Ingest about 20 real sources, add a contradicting source, and measure:
  - whether the engine marks the old belief as superseded without losing it;
  - the extraction failure rate;
  - the retrieval quality and token cost.
  Spikes go in the research pack, not in `agent/`.
- Recommend one engine or a hybrid, with the reasons. Answer these questions:
  - Where do the live `SOUL.md` and `INTERESTS.md` live (the database, git, or both)?
  - How does a published claim link to a belief record?
  - How does the provenance label (episodic or parametric) reach the prompt and the header?
  - What is the token budget for retrieved context?
- Design the **memory consolidation and sleep-time reflection pipeline**. It covers scouting data, published issues, and reader replies, through extraction, deduplication, temporal versioning, and retrieval, without context rot.

### D2. Publishing platform

- Build a decision matrix for Buttondown and Ghost (managed and self-hosted). Cover the API (draft creation, tagging by interest category, publishing), reader reply and comment ingestion, cost from 0 to 1,000 subscribers, and the archive and RSS.
- **Verify the unconfirmed items** in `publishing.md`, with a real test account if you can. The most important ones are API access on the free tier and the retrieval of reply text.
- End with a clear recommendation and the exact endpoints to use.

### D3. Curiosity loop, the n8n and LangGraph split, and the schema

- **Draw sequence diagrams (Mermaid)** for each flow:
  - scouting to the curiosity queue;
  - one run, from trigger to `pending_review`;
  - Approve and resume;
  - Reject, which updates `INTERESTS.md` and writes an episodic memory;
  - Hold;
  - publishing;
  - reader reply ingestion;
  - sleep-time consolidation.
- **Define the curiosity math:** the score formula, the decay per cycle, retirement below 0.20, the Reject penalty, and how a retired topic can return.
- **Define how identity changes are validated** before they are applied (depends on D-7).
- **Write `db/schema.sql`.** Include the 5 required tables and the tables you add (see `db/README.md`). Comment every table. Apply it to a fresh PostgreSQL with pgvector in a container, and run one insert and select per table.

### D4. Model routing and the budget

- Write a task, role, and host matrix. For each task (scouting triage, extraction, embedding, research synthesis, drafting, critique, audit, polish, consolidation, and the two sides of "Two Models, One Prompt"), give the role, the context size, the expected tokens, and the concurrency.
- Estimate the cost per issue and per month.
- Design the budget enforcement:
  - the switch to local at $95;
  - the provider backstop at $100;
  - local models priced at zero;
  - a retry on a budget error;
  - the failure tests.
  This depends on D-1 and D-2.
- Define how each call's resolved model and host are captured for the header.

### D5. Admin Queue and roadmap

- Recommend a stack (Next.js with shadcn/ui, Appsmith, or Retool) for self-hosting in this homelab.
- Write the API contracts (an OpenAPI sketch):
  - list drafts by status;
  - get a draft with its versions and diffs;
  - get the run's identity diffs;
  - get the run's memory and belief changes;
  - get the telemetry and the budget;
  - the approve, edit, hold, and reject actions, each of which writes an approval record.
- Write a **four-phase roadmap**, from the database and memory foundation to live publishing, with **exit criteria** for each phase. A starting point:
  1. **Foundation:** schema, project gateway key, routing client with the `runs` telemetry, identity loader with the constitution checks, and the memory engine. Exit: ingest 20 sources, then answer queries with provenance labels and logged cost.
  2. **Dark loop:** n8n scouting, then research, draft, and audit, then `pending_review` in the database. No UI and no publishing. Exit: 5 drafts with complete headers and traces, all passing the constitution checks.
  3. **Admin Queue:** review, resume, and learning from Reject, plus identity diffs. Exit: a Reject changes `INTERESTS.md` and memory in a way you can measure.
  4. **Live:** gated publishing, reader input, and the errata and "Changing My Mind" triggers. Exit: the first issue is published, and a reader reply appears in the memory of the next run.

### D6. Column format specs

- Write one `formats/<slug>.md` per format, using the template in `formats/README.md`: trigger, retrieval hooks, prompt template, output contract, audit checks, and header fields.

## 5. Design stances proposed by the scaffold session

These are proposals, not decisions. Keep them, or replace them with evidence and an ADR.

1. **Gateway only.** One project key. Record the resolved model and host for each call.
2. **A generic gateway client.** Treat the gateway as an OpenAI-compatible endpoint. Put cost capture behind one adapter, with a price table as the fallback.
3. **Separate privileges for publishing.** The agent runtime has no publishing credentials. The n8n publish workflow checks for an approval record (status `approved`, the approver, the time, and a hash of the exact draft version) before it calls the platform.
4. **Enforce the constitution in layers:**
   - a read-only mount;
   - no database write grant;
   - a hash check at the start of each run;
   - deterministic checks (em dashes, banned phrases, header fields) before `pending_review`;
   - an LLM audit for the epistemic rules.
5. **Identity changes are untrusted writes.** The reflection pass sees summaries, not raw scraped text. Validators check the size, look for instruction-like text and URLs, and keep a diff history. The diffs appear in the Admin Queue (decision D-7).
6. **A bi-temporal belief ledger.** Whatever engine you choose, published claims link to belief records that have a valid time and a record time. The errata log and "Changing My Mind" are built from that ledger.
7. **Retrieval with a budget.** Use a fixed token budget for each call, not a bulk preload. Carry the provenance labels into the prompts and the trace.
8. **FastAPI with the LangGraph Postgres checkpointer.** One `interrupt()` per graph node. Idempotent side effects in their own graph nodes.
9. **n8n owns triggers and external input and output. LangGraph owns reasoning and state.** Pin the n8n version.
10. **Dogfood the constitution.** The deterministic checks also run in CI on `formats/` and on the prompt templates.

## 6. Decisions only the editor can make

Do the research first. Then ask with `AskUserQuestion`, at most 4 questions at a time. Give each question a recommended default. Record each answer as an ADR. Answer research questions yourself, and log your reasoning.

| ID | Question | Options | Scaffold recommendation |
|---|---|---|---|
| D-1 | Which cloud model path? | (a) a new metered OpenAI API entry in the gateway with this project's key; (b) the existing ChatGPT subscription pool roles; (c) another metered provider | (a) for audit and polish. It matches the constitution, and the cost per call can be measured. Keep (b) out of the publishing path unless the editor accepts the provider-terms risk |
| D-2 | Where is the budget enforced? | (a) an exception to the gateway's no-budget policy (a key budget of $95); (b) the app's own ledger switches to local at $95, and the OpenAI project hard limit of $100 is the backstop | (b). It needs no policy change, and it survives a change of gateway |
| D-3 | Which local model drafts the columns? | `local-batch` on `aisvr` now; ask the Spark operator for a writing model; a writing bake-off later | Start on `local-batch`. Judge writing quality by reading real drafts, because speed and pass/fail checks do not measure prose |
| D-4 | Where is the database? | Supabase free; Neon free; homelab Postgres | Neon free if the data must be off-site (no one-week pause). Homelab Postgres if a graph database must be self-hosted anyway |
| D-5 | Which publishing platform? | Buttondown; Ghost(Pro) Publisher; self-hosted Ghost | Decide after D2. The baseline favors Buttondown (reply and comment webhooks, $0 to start) |
| D-6 | What is the cadence, and what is a "cycle"? | For example: one issue a week, daily scouting, a cycle is one issue | One issue a week, daily scouting, and a cycle is one published issue |
| D-7 | How are identity changes governed? | (a) fully automatic with validators; (b) diffs shown with each draft, so approving the draft also accepts the diff, and the editor can reject the diff alone without editing it; (c) a separate identity approval queue | (b). The editor stays hands-off on content, and the persistence attack path is closed |
| D-8 | What reader data is kept? | The handle and interaction summaries; quote readers only with consent or from public comments; a deletion path | Keep the minimum, quote only public comments or with opt-in, honor deletion requests, and publish a reader privacy note in `docs/` |
| D-9 | Which license for the repo? | Apache-2.0 or MIT for code; CC BY 4.0 or all rights reserved for the issues | Apache-2.0 for code. The editor chooses the content license |
| D-10 | Mirror the live identity history into this public repo? | Yes, as a transparency feature; no | Yes, after the D-7 validation is in place |
| D-11 | How is the Admin Queue exposed? | LAN and tailnet only; Cloudflare Access with the homelab OIDC provider | Cloudflare Access with OIDC, so the editor can approve from a phone |
| D-12 | What happens to "Ethics Puzzles, Small Edition"? | Make it format 8; map it to an existing format | Make it format 8 |
| D-13 | Replace the em dashes in the seed identity files (including the constitution)? | Yes (use colons); no | Yes |

## 7. Working rules

- Work on a branch per deliverable, and open a PR into `main`.
- Follow the constitution in everything you write: no em dashes and no banned phrases.
- Give every research claim a source and an access date. Verify again any baseline claim that is more than 30 days old or marked "not confirmed" before a decision depends on it.
- **This repo is public.** Do not copy homelab addresses, domains, key names, or personal details into it. Refer to the command-center docs by path.
- **Do not change the homelab in this phase** (no gateway keys, no new services, no n8n workflows). List the homelab changes that Phase 1 needs in `ARCHITECTURE.md`. Homelab tasks that need the operator's own hands go in command-center's `mailbox/`.
- Keep `ARCHITECTURE.md` a short hub. Put the detail in `.aidocs/architecture/<deliverable>.md`.
- When you resolve a term, update `CONTEXT.md`.

## 8. Definition of done

- [ ] `ARCHITECTURE.md` gives one clear recommendation for each deliverable, D1 to D6, and links to the details.
- [ ] The D1 bake-off results are in the research pack.
- [ ] `db/schema.sql` applies cleanly to a fresh PostgreSQL with pgvector, and an insert and select works for every table.
- [ ] Every flow in D3 has a sequence diagram.
- [ ] The decisions are recorded as ADRs. Any decision that is still open is listed in `ARCHITECTURE.md` with its default.
- [ ] `formats/` has one spec per format.
- [ ] `CONTEXT.md` has no UNRESOLVED terms left, or each one that remains is listed in `ARCHITECTURE.md`.
- [ ] `README.md` and `CLAUDE.md` show Phase 1 as the current phase.
- [ ] `PROMPT.md` is rewritten for the Phase 1 build agent.
- [ ] This project's line in command-center's `.aidocs/repos/index.md` shows the new status.
