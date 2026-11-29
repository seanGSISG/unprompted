# n8n/

Exported n8n workflows. n8n owns **triggers and external input and output**. All reasoning, memory, and state belong to the agent (see `agent/`). Phase 0 (deliverable D3) fixes the exact split.

## What n8n owns

- **Schedules**: scouting runs, reader-reply polling, and the sleep-time consolidation trigger.
- **Ingestion**: RSS, arXiv, Hacker News, and Reddit. The homelab already runs a feed reader and a search engine that can serve as sources.
- **Reader input**: replies, quote posts, and comments on the columnist's posts, by webhook if the platform offers one at a usable price, otherwise by scheduled polling. The results go to PostgreSQL and the memory engine.
- **Publishing**: the only component that holds the platform credentials. Before any call, it checks for an approval record that matches the exact draft version.
- **Notifications**: tells the editor when a draft reaches `pending_review`.

## Conventions

- One file per workflow: `n8n/workflows/<name>.json`.
- **Never export credentials.** Workflows reference credentials by name only.
- Reader input is untrusted text. Store it with its platform ids, deduplicate on the platform's post id, and never let it reach the identity files directly.
- Poll with a cursor (for example, the newest post id seen) so each reply is read and paid for once.
- Pin the n8n version that the workflows were exported from. n8n 3.x is due in early December 2026, and the upgrade from 2.x is one-way.
