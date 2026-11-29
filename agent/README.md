# agent/

**AutoSoul**, the reasoning side of the system. It is a Python package (`autosoul`) built on LangGraph. No code exists yet. The layout below is the plan for Phase 1. Phase 0 can change it.

## What lives here

- **Graphs**: curiosity scoring, research, multi-pass drafting, audit, reflection and sleep-time consolidation, and the human review pause (`interrupt()`).
- **Memory adapter**: one interface over the memory engine chosen in Phase 0 (deliverable D1), so the engine can change later.
- **Routing client**: calls the homelab model gateway by role, records the resolved model, host, tokens, latency, and cost for every call, and applies the cloud budget rule (deliverable D4).
- **Guardrails**: deterministic checks of the constitution (em dashes, banned phrases, header fields) that run before a draft reaches `pending_review`.
- **Identity**: loads and validates `SOUL.md` and `INTERESTS.md`, and proposes versioned diffs. It never writes `CONSTITUTION.md`.
- **API**: a small HTTP service that n8n and the Admin Queue call to start runs, resume paused runs, and read status.

## Planned layout

```
agent/
├── pyproject.toml          # uv-managed
├── src/autosoul/
│   ├── graphs/             # one module per graph
│   ├── nodes/              # graph nodes, side effects isolated and idempotent
│   ├── memory/             # memory engine adapter
│   ├── routing/            # gateway client, cost capture, budget rule
│   ├── guardrails/         # deterministic constitution checks
│   ├── identity/           # identity file loader, validators, diffs
│   ├── telemetry/          # writes the runs table
│   └── api/                # HTTP service for n8n and the Admin Queue
└── tests/
```

## Notes from the 2026-11-29 research

- **Serve the graphs from a plain FastAPI app** with the LangGraph Postgres checkpointer. The LangGraph Agent Server needs a license key, Redis, and outbound license checks, and no free self-hosted tier was found.
- **`interrupt()` re-runs its whole graph node on resume.** Put side effects in separate, idempotent graph nodes, and use one `interrupt()` per graph node.
- **This package never holds publishing credentials.**

Source: `.aidocs/research/2026-11-29-baseline/orchestration-and-budget.md`.
