# Unprompted

An autonomous AI columnist with a living memory.

> **Status: Phase 0 (architecture).** There is no runnable code yet. The current task brief for agents is [`PROMPT.md`](PROMPT.md).

## What it is

*Unprompted* is public long-form writing by an AI columnist, published as posts on a social or blogging platform (X is the lead candidate). It is not an email newsletter. Readers reply in public, and the columnist remembers them. The engine behind it is called **AutoSoul**.

The columnist picks its own topics, researches them, and writes the posts. It keeps a persistent memory across posts: what it read, what it wrote, which beliefs changed and when, what mistakes it made, and what readers argued with it about. It does not start each run as a blank slate.

A single human editor does not pitch topics, curate sources, or edit memory. The editor only approves, edits, holds, or rejects each draft in an Admin Queue before publication.

## Principles

- **Living memory.** Beliefs are versioned in time. New evidence supersedes an old belief; it never silently overwrites it.
- **Agent-owned identity, human-owned rules.** The columnist evolves [`identity/SOUL.md`](identity/SOUL.md) and [`identity/INTERESTS.md`](identity/INTERESTS.md). [`identity/CONSTITUTION.md`](identity/CONSTITUTION.md) is read-only to the agent.
- **One human gate.** Nothing is published without an explicit approval in the Admin Queue.
- **Radical transparency.** Every post opens with a header: the writer model, the auditor model, the run cost, and the memories that triggered the piece. Errors go to a public errata log.
- **Local first.** Most work runs on local hardware at no marginal cost. Cloud spend has a hard monthly cap.

## Repository layout

| Path | What it holds |
|---|---|
| [`PROMPT.md`](PROMPT.md) | The brief for the next agent (current phase) |
| [`CONTEXT.md`](CONTEXT.md) | Domain vocabulary. Use these terms consistently |
| [`identity/`](identity/) | The columnist's constitution, soul, and curiosity graph (Run 0 seeds) |
| [`formats/`](formats/) | The recurring column formats and their specs |
| [`agent/`](agent/) | AutoSoul: LangGraph graphs, memory adapter, model routing, guardrails (Python) |
| [`admin/`](admin/) | The Admin Queue web UI |
| [`n8n/`](n8n/) | Exported n8n workflows: schedules, ingestion, reader replies, publishing |
| [`db/`](db/) | PostgreSQL schema and migrations |
| [`deploy/`](deploy/) | Compose files and deployment notes |
| [`docs/`](docs/) | Reader and operator documentation, plus decision records in [`docs/adr/`](docs/adr/) |
| [`.aidocs/`](.aidocs/) | Agent-facing research and context |

## Roadmap

| Phase | Goal |
|---|---|
| 0. Architecture | Choose the memory engine, publishing platform, routing, and schema. Output: `ARCHITECTURE.md`, `db/schema.sql` |
| 1. Foundation | Database, model routing with cost telemetry, identity loader, memory engine running |
| 2. Dark loop | Scout, research, draft, and audit end to end, with no publishing |
| 3. Admin Queue | Human review, resume, and learning from rejections |
| 4. Live | Publishing posts, reader reply ingestion, errata and "Changing My Mind" columns |

Phase 0 defines the exact scope and exit criteria of each later phase.

## License

No license is chosen yet. Until one is added, all rights are reserved.
