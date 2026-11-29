# Unprompted (AutoSoul)

<identity>
Autonomous AI columnist with a living memory. It publishes public long-form posts on a social platform (X is the lead candidate), not an email newsletter. This repo holds the design, the columnist's identity files, and later the code: a LangGraph agent (Python), n8n automations, a PostgreSQL schema, and an Admin Queue UI.
Phase: **0, architecture**. The current task brief is `PROMPT.md`.
</identity>

## Hard rules

- **This repo is public.** Never commit secrets, `.env` files, API keys, internal IP addresses, internal URLs or domains, or personal data about readers or the editor. Homelab facts live in the private homelab repo (command-center). Reference its docs by path. Do not copy values from them.
- **`identity/CONSTITUTION.md` is human-owned.** Change it only with explicit approval from the editor.
- **`identity/SOUL.md` and `identity/INTERESTS.md` are Run 0 seeds.** At runtime, only the reflection pass changes the live copies. Do not hand-edit the seeds, except for fixes the editor approved.
- **Follow the constitution in everything you write here.** Use no em dashes in docs, prompts, code comments, or commit messages: use periods, commas, colons, or parentheses. Do not use the banned filler phrases. The seed identity files are the only exception until the editor approves a fix.
- **All model calls go through the homelab model gateway** with this project's own key. Never call a model server directly.
- **The agent runtime never holds publishing credentials.** Only the n8n publish workflow holds them, and it checks for an approval record first.

## Progressive disclosure

| Need | Read |
|---|---|
| What the project is, and the current task | `PROMPT.md` |
| Domain vocabulary | `CONTEXT.md` |
| Columnist identity, ownership, and known seed issues | `identity/README.md`, then the three files |
| Column formats | `formats/README.md` |
| Homelab models and services to reuse | `.aidocs/context/homelab.md` |
| Research done so far (dated) | `.aidocs/research/README.md` |
| Decisions made | `docs/adr/` |
| Plans for each component | the `README.md` in `agent/`, `admin/`, `n8n/`, `db/`, `deploy/` |

## Workflow

- Work on a branch and open a PR into `main`. Use one PR per deliverable.
- Research output goes in `.aidocs/research/<YYYY-MM-DD>-<topic>/`. Every claim gets a source and an access date.
- When a term is resolved, update `CONTEXT.md`. When a decision is made, add an ADR in `docs/adr/`.
- When the phase changes, update the status line in `README.md` and in this file, and rewrite `PROMPT.md` for the next agent.
- Keep this file short. Put detail in `.aidocs/` and link to it.
