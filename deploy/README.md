# deploy/

Compose files and deployment notes. This starts in Phase 1.

## Expected services

- The agent API (FastAPI and LangGraph).
- The Admin Queue UI.
- PostgreSQL with pgvector, if the database is self-hosted (decision D-4).
- A graph database, if the chosen memory engine needs one. For example, Graphiti needs Neo4j or FalkorDB.

## Conventions

- Follow the homelab's service deployment playbook. It is in the private homelab repo (command-center), with the `deploy-service` skill. Its runbook for this app goes there too.
- Pin every image to a version or a digest. Do not use `latest`.
- Secrets come from an `.env` file that is never committed. `.env.example` at the repo root lists the variable names.
- Models are not deployed here. They are reached through the homelab model gateway.
