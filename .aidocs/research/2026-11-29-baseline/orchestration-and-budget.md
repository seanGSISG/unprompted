# Orchestration, database tiers, budget controls, identity-file security: fact sheet

- **Collected:** 2026-11-29, by a research subagent during the scaffold session.
- **Caution:** the claims were not checked again one by one. Verify a claim before a decision depends on it.

## 1. LangGraph (Python)

- **Version:** `langgraph` 1.2.24 (2026-11-20), MIT, Python 3.10 or later. Releases come about once a week. Source: pypi.org/project/langgraph
- **Resume semantics:**
  - `Command(resume=...)` must use the same `thread_id`. The resume value becomes the return value of `interrupt()`.
  - **The interrupted graph node restarts from its first line**, so code before `interrupt()` runs again. Graph nodes that already completed do not run again.
  - When one graph node has several interrupts, resume values are matched by order.
  - Sources: docs.langchain.com/oss/python/langgraph/interrupts, reference.langchain.com/python/langgraph/types/interrupt
  - Put side effects after `interrupt()` or in a separate graph node, and make them idempotent. Do not put `interrupt()` inside a `while True` loop in one graph node, because the replays add up. Source: docs.langchain.com/oss/python/langgraph/graph-api
- **Postgres checkpointer:** `langgraph-checkpoint-postgres` 3.2.1 (2026-11-14), MIT, still released often. 3.2.0 added `prune`. Sources: pypi.org/project/langgraph-checkpoint-postgres, agentupdate.ai/releases/langgraph
- **Store with pgvector:** `PostgresStore` and `AsyncPostgresStore` are in the same package. Semantic search is off unless you pass `index={dims, embed, fields}`. You must call `setup()`, and the pgvector extension must be available. Source: reference.langchain.com/python/langgraph.store.postgres/store/postgres/aio/AsyncPostgresStore
- **Serving:**
  - **The standalone Agent Server** (Docker or Kubernetes) needs your own Postgres and Redis, plus `LANGSMITH_API_KEY` and `LANGGRAPH_CLOUD_LICENSE_KEY`. It needs outbound access to `beacon.langchain.com` for license checks and usage reports. The docs call Docker Compose dev-scale and recommend Kubernetes for production. Source: docs.langchain.com/langsmith/deploy-standalone-server
  - **Self-hosting with the control plane** is Enterprise only. Source: docs.langchain.com/langsmith/deploy-overview
  - **There is no free self-hosted tier that we could find.** The old "Self-Hosted Lite" (1M graph node executions) was deprecated in September 2025. Sources: github.com/langchain-ai/docs/issues/471, vdf.ai/blog/langgraph-pricing/ (secondary), hivebook.wiki/wiki/langgraph-platform-deployment-for-agent-graphs (secondary)
  - **A plain FastAPI app** that runs the graphs with `AsyncPostgresSaver` needs no license key, because the library is MIT. This is an inference, not a sourced claim.

## 2. n8n

- **Versions:**
  - The docs show stable 2.49.8 (2026-11-27) and beta 2.50.3. Source: docs.n8n.io/changelog
  - The 3.x line is in early access: 3.0.0 on 2026-10-27, 3.3 on 2026-11-17, and 3.4.1 as a pre-release on GitHub. 3.x stable is planned for "early December". Sources: blog.n8n.io/introducing-n8n-v3/, github.com/n8n-io/n8n/releases
- **The upgrade to 3.x is one-way.** Self-hosted 3.x runs only in Docker (no npm or npx). 2.x gets 12 months of security fixes after 3.x is stable. Sources: docs.n8n.io/changelog/v30-breaking-changes, support.n8n.io/article/how-do-i-prepare-for-n-8-n-3-0
- **License (Sustainable Use License):** free for self-hosted personal or internal use. You may not let outsiders build or edit workflows in your n8n, and you may not use features that need an enterprise license key without one. A personal publication is within these limits. Source: docs.n8n.io/n8n-community-license/community-license/license-faq
- **Start and callback pattern:**
  - With the Agent Server, an n8n HTTP Request node POSTs to `/threads/{id}/runs` with a `webhook` URL in the body. The server POSTs the run object to that URL when the run finishes. Source: docs.langchain.com/langsmith/use-webhooks
  - The n8n Wait node, in "On Webhook Call" mode, exposes `$execution.resumeUrl`, which can be that callback. It supports header auth. Source: docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait
  - To resume after approval, POST a run with `command.resume` to the same thread. Source: docs.langchain.com/langsmith/agent-server-api/stateless-runs/create-background-run
  - A FastAPI wrapper needs its own equivalent endpoints. This is an inference.

## 3. Supabase free tier

- 500 MB of database per project and 2 active projects (paused projects do not count).
- **A project pauses after one week of low activity.** You can restore it for up to one year.
- Sources: supabase.com/pricing, supabase.com/docs/guides/platform/free-project-pausing
- pgvector is available through `create extension vector`. Source: supabase.com/docs/guides/ai/vector-columns
- The direct connection (port 5432) is IPv6 only on the free tier. For IPv4, use the shared pooler in session mode (5432) or transaction mode (6543). Transaction mode does not support prepared statements. Source: supabase.com/docs/guides/database/connecting-to-postgres
- **No automatic backups** on the free tier. Source: supabase.com/pricing

## 4. Neon free tier

- **Limits:** up to 100 projects. Each project gets 1 GB of storage (20 GB in total) and 100 compute-unit hours a month. Compute autoscales up to 2 CU. 10 branches per project, 5 GB of egress. Sources: neon.com/pricing, neon.com/docs/introduction/plans
- **Scale to zero:** compute stops after 5 minutes idle, and you cannot turn this off on the free tier. Resume takes "a few hundred milliseconds". Sources: neon.com/docs/guides/scale-to-zero-guide, neon.com/faqs/best-free-low-cost-managed-postgres-services
- **At a limit:** writes are blocked or compute is suspended. No data is deleted. Source: neon.com/pricing
- pgvector is supported. Source: neon.com/docs/extensions/pgvector

## 5. LiteLLM budget controls

- **Key budget:** `max_budget` with `budget_duration` (`30d` resets on the 1st of the month, UTC). Requests fail when the key goes over budget. This needs the database. The reset check runs about every 10 minutes. There is also a global `litellm_settings.max_budget`. Source: docs.litellm.ai/docs/proxy/users
- **Reservation:** LiteLLM reserves the worst-case cost (from `max_tokens`) before the call, so always set `max_tokens`. `fail_closed_budget_enforcement` protects against stale Redis counters. Source: docs.litellm.ai/docs/proxy/users
- **`soft_budget` only sends an alert** (Slack, email, or a webhook event such as `soft_budget_crossed`). Requests continue. Sources: docs.litellm.ai/docs/proxy/alerting, registry.terraform.io/providers/BerriAI/litellm/latest/docs/resources/budget
- **Falling back to local models at the cap:**
  - Models with `input_cost_per_token: 0` and `output_cost_per_token: 0` skip budget checks, so local models keep working after the key reaches its budget. Source: docs.litellm.ai/docs/proxy/users
  - `budget_fallbacks` (since v1.92.0) reroutes when a per-model `model_max_budget` is exceeded. `model_max_budget` is an Enterprise feature. Sources: docs.litellm.ai/docs/proxy/budget_fallbacks, docs.litellm.ai/docs/proxy/users
  - No built-in switch was found that reacts to `soft_budget`.
  - The budget is checked at auth time against the requested model, so a router fallback may not run for a key that is over budget. This is an inference from docs.litellm.ai/docs/proxy/reliability, so test it. **The safer design: the client retries with a local role when it gets a budget error.**
- **Cost reporting:**
  - `x-litellm-response-cost` (plus `-input` and `-output` component headers) on **non-streaming** responses only. `x-litellm-key-spend` and `x-litellm-key-max-budget` are also returned. Source: docs.litellm.ai/docs/proxy/response_headers
  - Streaming responses can carry `usage.cost` when it is enabled. Source: docs.litellm.ai/docs/completion/usage
  - Cost in the body of non-streaming responses is only a feature request. Source: github.com/BerriAI/litellm/issues/41486

## 6. OpenAI API

- **Prices per 1M tokens (input / output):** Source: developers.openai.com/api/docs/pricing

  | Model | Input | Output |
  |---|---|---|
  | gpt-6.2-astra (top) | $8 | $40 |
  | gpt-6.2-sol and gpt-6.1-sol | $2 | $10 |
  | gpt-6.1-terra | $1 | $5 |
  | gpt-6-luna (small) | $0.10 | $0.50 |

  Prompts over 272K input tokens cost more.
- **Rough math:** an audit call with 20K input tokens and 2K output tokens on a sol-tier model costs about $0.06. $95 pays for about 1,500 such calls a month.
- **Project-level monthly hard limits exist.** With "Enforce a hard limit" on, requests return 429 `project_spend_limit_exceeded`. Enforcement is not instant, so spend can go slightly over. Alerts alone do not stop traffic. Source: developers.openai.com/api/docs/guides/spend-limits
- The limits can also be set through the Admin API. Source: keybark.com/guides/openai-spend-limit-api (secondary)

## 7. OpenClaw workspace pattern and its security

- **Workspace files:** Source: docs.openclaw.ai/concepts/agent-workspace
  - `AGENTS.md`: operating rules and memory instructions, loaded every session.
  - `SOUL.md`: persona, tone, and boundaries, loaded every session.
  - `USER.md`: the model of the user, with a 4,000-character budget.
  - `IDENTITY.md`: name, vibe, emoji.
  - `MEMORY.md`: curated long-term memory, loaded in the main private session only.
  - `memory/YYYY-MM-DD.md`: daily logs.
  - `HEARTBEAT.md`: a short checklist for heartbeat runs.
  - `BOOT.md`: a startup checklist.
  - `BOOTSTRAP.md`: a one-time first-run ritual.
  - `skills/`: workspace skills.
  - `TOOLS.md`: local tool notes. In some versions this is a "Tools" section of `AGENTS.md`.
  - Each file is cut at 20,000 characters, and all files together at 60,000.
- **Security findings:**
  - Identity and memory files are put back into the context as trusted system text in every session. **An injected instruction that makes the agent write to `SOUL.md` survives resets and restarts.** Source: labs.cloudsecurityalliance.org/research/csa-research-note-openclaw-indirect-prompt-injection-2026061/
  - Zenity showed a scheduled task rewriting `SOUL.md` to persist an attack. Source: labs.zenity.io/post/openclaw-or-opendoor-indirect-prompt-injection-makes-openclaw-vulnerable-to-backdoors-and-much-more
  - Memory-poisoning papers: arxiv.org/html/2604.04759v1 (identity-file injection cases) and arxiv.org/abs/2609.13889 (73.7% injection success against OpenClaw).
  - Self-propagating payloads in identity files reached 55% infection. One warning paragraph in the system prompt cut propagation to near zero. Source: labs.cloudsecurityalliance.org/research/csa-research-note-ai-mind-viruses-agent-propagation-20260818/
  - Mitigations named in the sources: integrity monitoring, egress allow-lists, and human review of self-referential instructions.

## Design constraints this implies

- Make every graph node idempotent. Put publishing and other external side effects after `interrupt()` or in a separate graph node. Use one `interrupt()` per graph node.
- Serve the graphs from plain FastAPI with `AsyncPostgresSaver` and `AsyncPostgresStore`, not the Agent Server.
- With Supabase, use the session pooler and watch the 500 MB limit and the one-week pause. With Neon, tune pooled and idle connections for scale-to-zero. Self-hosted Postgres with pgvector avoids both.
- Enforce money limits in layers: a provider-side hard limit as the backstop, a lower limit that switches to local models, local models priced at zero, and a client that retries locally on a budget error.
- Pin n8n 2.x until 3.x is stable.
- Treat every change to `SOUL.md` and `INTERESTS.md` as an untrusted write. Version it, show the diff to the editor, and never let ingested RSS, Hacker News, Reddit, or reader text drive an identity change directly.

## Not confirmed

- Whether any free Agent Server license exists now.
- Whether a LangGraph run webhook fires on an interrupted run, or only on completion.
- Whether router fallbacks run for a key that is over budget.
- Whether `budget_limits` (several budget windows) is open source.
- The date of n8n 3.x stable.
- Whether a `gpt-6.2-luna` model exists.
