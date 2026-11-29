# Memory engines: fact sheet

- **Collected:** 2026-11-29, by a research subagent during the scaffold session.
- **Method:** live web sources. Version dates come from the PyPI JSON API (`pypi.org/pypi/<pkg>/json`) unless a note says otherwise. GitHub release pages for Letta, Cognee, Mem0, and LangMem were not read.
- **Caution:** the claims were not checked again one by one. Verify a claim before a decision depends on it.

## 1. Letta (formerly MemGPT)

- **Version and license:** `letta` 0.34.12 (2026-10-12), Apache-2.0. The newer line is Letta Code, v0.34.72 (2026-11-27). Sources: pypi.org/pypi/letta/json, github.com/letta-ai/letta-code/releases
- **Change of direction (2026-03-16):** Letta is moving memory to git-backed files. It is retiring the server-side memory tools, server-side sleep-time agents, templates, and tool rules, and moving sleep-time work to client-side subagents. Source: letta.com/blog/our-next-phase/
- **Self-hosting:**
  - The Docker image is "no longer an actively maintained or supported" product surface. It can still use your own Postgres through `LETTA_PG_URI`, which needs pgvector. Source: docs.letta.com/guides/server/docker
  - The supported route is now `letta server --backend local`, with state in local git repositories. Sources: docs.letta.com/self-hosting, docs.letta.com/letta-agent/memory
  - Not confirmed: whether the new local backend can use Postgres.
- **Memory blocks:** labeled, size-limited, always in context, and can be shared between agents. Source: docs.letta.com/guides/core-concepts/memory/memory-blocks
- **Sleep-time:**
  - The legacy server feature fires every N steps (default 5) and edits the primary agent's blocks. Source: docs.letta.com/guides/agents/architectures/sleeptime
  - The new "dreaming" is a client-side subagent. It runs on a step count or on context compaction, and it works in git worktrees. Source: docs.letta.com/guides/agents/sleep-time-agents
- **MemFS is real and shipped** (announced 2026-02-12). Each agent gets a git repository, shown as Markdown files with YAML frontmatter. Every edit is a commit. Files at the root load into the system prompt on every turn. There are no bi-temporal fields: the history is the git history. Sources: docs.letta.com/concepts/memfs, letta.com/blog/context-repositories
- **Local models:** vLLM, Ollama, LM Studio, and llama.cpp are supported. The Docker server also needs an explicit embedding model. Sources: docs.letta.com/models/vllm, docs.letta.com/self-hosting, docs.letta.com/guides/selfhosting/
- **Pitfall:** Letta is a whole agent runtime, not a memory library, and it is changing fast.

## 2. Graphiti (Zep)

- **Version and license:** `graphiti-core` 0.32.1 (2026-11-24), Apache-2.0. Source: pypi.org/pypi/graphiti-core/json
- **Backends:**
  - Neo4j 5.26, FalkorDB 1.1.2, Neptune with OpenSearch, and Relate (an embedded driver added in 0.32). Source: github.com/getzep/graphiti
  - The Kuzu driver was removed in 0.32.0. Source: github.com/getzep/graphiti/releases
  - **There is no Postgres backend.** Source: vectorize.io/articles/graphiti-review (2026-11-20). This source is a competitor.
- **Bi-temporal edges:** `valid_at`, `invalid_at`, `created_at`, `expired_at`, and `reference_time`. A contradicted edge is invalidated, not deleted. Sources: github.com/getzep/graphiti/blob/main/graphiti_core/edges.py, mintlify.com/getzep/graphiti/concepts/temporal-model (a third-party mirror)
- **LLM requirements:**
  - Graphiti needs reliable structured output. Small or local models often fail during ingestion. Keep `SEMAPHORE_LIMIT` low. Source: the README
  - `OpenAIGenericClient` has `structured_output_mode` set to `json_schema` (the default) or `json_object`. Use `json_object` if your server accepts a schema but does not enforce it. Source: the README
  - Anecdote: one issue comment reports qwen2.5:7b passing 6 of 6 in `json_schema` mode. Source: github.com/getzep/graphiti/issues/868
- **Embedder:** OpenAI by default. sentence-transformers and others are available as extras. Source: PyPI
- **MCP server:** experimental, runs with FalkorDB or Neo4j, and has no authentication. Source: github.com/getzep/graphiti/blob/main/mcp_server/README.md
- **Zep Community Edition:** deprecated and unsupported. Source: help.getzep.com/faq
- **LangGraph:** no first-party integration confirmed.

## 3. Cognee

- **Version and license:** 1.6.11 (2026-11-26), Apache-2.0. Source: PyPI
- **Backends:**
  - Graph: Ladybug (the default, formerly Kuzu), Neo4j, Neptune, and `postgres_demo`. The docs call the Postgres graph store "demo, not production-ready". A production Postgres graph adapter is a licensed product. Source: docs.cognee.ai/setup-configuration/graph-stores
  - Vector: LanceDB (the default), pgvector, and others. Source: docs.cognee.ai/setup-configuration/vector-stores
  - Relational: Postgres. Source: docs.cognee.ai/guides/store-configurations
- **Temporal:** dates become `Timestamp` nodes, and `SearchType.TEMPORAL` answers before, after, and between queries. `temporal_cognify` is deprecated. There is no valid-or-invalid model and no supersession. Source: docs.cognee.ai/guides/temporal-knowledge-graph
- **LangGraph:** the `cognee-integration-langgraph` package gives add and search tools with per-session scoping. Source: docs.cognee.ai/integrations/langgraph-integration
- **Local models:** Ollama and llama.cpp are supported. "Custom" covers OpenAI-compatible servers such as vLLM. The default structured-output path is `litellm_native`; instructor is now opt-in. Sources: docs.cognee.ai/setup-configuration/llm-providers, docs.cognee.ai/setup-configuration/structured-output-backends
- **Pitfall:** the embedded graph store allows only one writer at a time (file lock). Source: docs.cognee.ai/guides/store-configurations

## 4. Mem0 (open source)

- **Version and license:** 2.2.1 (2026-09-25), Apache-2.0. Source: PyPI
- **Graph memory was removed from the open-source version.** It is Platform-only now. The Neo4j, Memgraph, Kuzu, AGE, and Neptune drivers are gone. The open-source version only links entities in a separate `{collection}_entities` vector collection. Source: docs.mem0.ai/migration/oss-v2-to-v3
- **Updates:** extraction is one ADD-only LLM call, with no UPDATE or DELETE. **Contradictory facts both stay.** Sources: docs.mem0.ai/migration/oss-v2-to-v3, docs.mem0.ai/migration/platform-v2-to-v3
- **Storage:** a SQLite history store (`~/.mem0/history.db`). pgvector is supported as a vector store. Sources: docs.mem0.ai/open-source/overview, docs.mem0.ai/components/vectordbs/dbs/pgvector
- **Temporal:** no valid-time fields confirmed.
- **LangGraph:** a tutorial only, with no store adapter. Source: docs.mem0.ai/integrations/langgraph
- **Local models:** the library lists openai, ollama, and litellm providers. The bundled server image ships only openai, anthropic, and gemini. Sources: docs.mem0.ai/open-source/configuration, docs.mem0.ai/open-source/setup

## 5. LangMem

- **Version and license:** 0.0.30 (2025-10-27), MIT. Source: pypi.org/pypi/langmem/json
- **Maintenance:** no release in more than a year. GitHub still shows dependency updates as of 2026-11-03. Source: scored.tools/blog/langmem-review-2026
- **Relation to LangGraph:** the memory managers do not depend on a store. The stateful tools use the LangGraph `BaseStore`. Source: langchain-ai.github.io/langmem/concepts/conceptual_guide/
- **Postgres:** `PostgresStore` and `AsyncPostgresStore` support pgvector semantic search through an `index` config. Source: reference.langchain.com/python/langgraph.store.postgres/aio/AsyncPostgresStore
- **Temporal:** none.

## 6. Contenders that were not in the founding brief

- **Hindsight (Vectorize):** 1.3.0 (2026-11-24), MIT. **Postgres only** (pgvector, pgvectorscale, and others). It records when a fact happened and when it was learned. It refines observations instead of overwriting them, and it has temporal retrieval and a reflect step. Since 1.2.0, reflect uses a response schema, because some vLLM models ignore forced tool choice. The README shows no explicit validity window or supersession field. Sources: PyPI `hindsight-api`, hindsight.vectorize.io/developer/installation, github.com/vectorize-io/hindsight, hindsight.vectorize.io/blog/2026/11/03/version-1-2-0, mnemoverse.com/docs/research/state-of-agent-memory-2026
- **Honcho (Plastic Labs):** server v3.5.0 (2026-10-30), **AGPL-3.0**. Postgres with pgvector, and an OpenAI-compatible LLM base URL. It runs background "dream" reasoning for each peer. Sources: github.com/plastic-labs/honcho, github.com/plastic-labs/honcho/releases
- **MemOS:** Apache-2.0, active through 2026-08. PyPI `memos` 0.37.0 (2026-06-19). Source: github.com/MemTensor/MemOS
- **MemMachine:** 0.4.0 (2026-10-08), Apache-2.0. Neo4j for episodic memory, SQL for profiles. Source: github.com/MemMachine/MemMachine
- **Memobase:** stale. The last push was in January 2026. Source: kxdevelopers.com/blogs/best-ai-agent-memory-libraries-2026

## Constraints for a Postgres-first design

- **Only Hindsight and Honcho are Postgres-native.** Mem0 uses pgvector but has no temporal graph. LangMem and Letta's legacy server also store data in Postgres.
- **Graphiti is the only engine with explicit bi-temporal edges, and it needs a graph database** (Neo4j, FalkorDB, or Neptune), or the embedded Relate driver. It has no Postgres driver.
- **Cognee's Postgres graph adapter is demo-grade.** The production adapter is licensed.
- **Mem0 open source has no graph and never updates a memory.** You would have to build supersession and valid time yourself.
- **Letta is changing shape.** The Docker server is deprecated, and MemFS and dreaming favor git files.
- **Structured-output reliability is the shared risk.** Graphiti, Cognee, and Hindsight all depend on LLM extraction. Plan for a larger local model and a `json_object` fallback.

## Not confirmed

- Whether Letta's local backend can store state in Postgres.
- Cognee and Mem0 release pages (only PyPI dates were checked).
- LangGraph adapters for Graphiti, Hindsight, Honcho, and Mem0 (none found).
- How Hindsight and Honcho behave with Qwen models on vLLM, and whether any engine supports `Qwen3-Embedding-0.6B`.
- Honcho releases after 2026-10-30.
