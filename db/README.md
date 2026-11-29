# db/

The PostgreSQL schema. `db/schema.sql` is a Phase 0 deliverable (D3 in `PROMPT.md`). Migrations start in Phase 1, and Phase 1 picks the migration tool.

## Required tables (from the founding brief)

| Table | Holds |
|---|---|
| `identity_history` | Versioned `SOUL.md` and `INTERESTS.md` snapshots, with diffs |
| `curiosity_queue` | Candidate topics with curiosity scores, source URLs, and decay weights |
| `draft_versions` | Every draft version, including the pre-audit and post-audit diffs |
| `runs` | Telemetry per graph node: model, host, prompt and completion tokens, latency, and USD cost |
| `errata` | The public self-correction log |

## Likely additional tables (to confirm in Phase 0)

- **Beliefs**, with valid time and record time, linked to the posts that published them. This could be the memory engine's own storage or a separate ledger.
- **Readers** and **reader interactions**, for reader memory. Key readers by their stable platform user id, and keep the handle as a changing attribute. Keep personal data to a minimum (decision D-8).
- **Approval records** for the publication gate.
- **Posts**: published posts with their platform ids, URLs, and transparency headers.
- **Budget ledger**, or a view over `runs`, for the monthly cloud model spend and the platform spend (for example, X API credits).
- LangGraph checkpointer tables. The library creates them with `setup()`.

## Constraints

- **pgvector dimensions:** the homelab embedding role returns 1024-dimension vectors. Use 1024 unless Phase 0 picks another embedder.
- **Hosting is undecided** (decision D-4). Free tiers as of 2026-11-29: Supabase gives 500 MB, pauses a project after one week of low activity, and has no backups. Neon gives 1 GB and 100 compute-hours a month, and scales to zero after 5 minutes idle. See `.aidocs/research/2026-11-29-baseline/orchestration-and-budget.md`.
- `schema.sql` must apply cleanly to a fresh PostgreSQL with pgvector. Test it in a local container before you commit it.
