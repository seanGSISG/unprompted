# 0001. Monorepo layout and component boundaries

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

The system has four parts that change at different speeds: the columnist's identity files, a reasoning agent (LangGraph, Python), automations (n8n), and a review UI (the Admin Queue). They share one database schema and one vocabulary. The homelab's project template asks for `.aidocs/`, `docs/`, and `CLAUDE.md` in every project.

## Decision

Use one repository with one top-level folder per component:

- `identity/`: the constitution, soul, and interests files, kept apart from code so that ownership rules are easy to see and enforce.
- `formats/`: one spec per column format.
- `agent/`, `admin/`, `n8n/`, `db/`, `deploy/`: the components.
- `docs/` for people, `.aidocs/` for agents, `docs/adr/` for decisions, and `CONTEXT.md` for vocabulary.

Each component folder starts with a `README.md` that states its purpose and constraints. Code is added only when a phase needs it.

## Consequences

- One PR can change the schema and its callers together.
- The Python agent and the TypeScript UI need separate toolchains in one repo.
- Ownership of `identity/` must be enforced at runtime (read-only mounts and database grants), because folder boundaries alone do not stop the agent.
