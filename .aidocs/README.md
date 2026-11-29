# .aidocs/

Agent-facing documentation. People should start at the root `README.md`.

| Path | What it holds |
|---|---|
| [`context/homelab.md`](context/homelab.md) | The homelab models and services this project should reuse, and the constraints they impose |
| [`research/`](research/) | Dated research packs. Each claim has a source and an access date |

## Rules

- One folder per research topic: `research/<YYYY-MM-DD>-<topic>/`.
- Fact sheets record facts. Recommendations go in `ARCHITECTURE.md` or an ADR.
- Re-verify any claim that is more than 30 days old, or marked "not confirmed", before a decision depends on it.
- This repo is public. Do not copy internal addresses, domains, keys, or personal data into these files.
