# Homelab context

What already exists in the homelab, and what it means for this project. **Last checked: 2026-11-29.**

This repo is public, so this file has no addresses, domains, or keys. The source of truth is the private homelab repo (command-center). On the DGX Spark it is at `~/command-center`. Read these files there:

| Topic | File in command-center |
|---|---|
| Models, gateway roles, app keys | `.aidocs/docs/MODELS.md` (source of truth) |
| Services on the Docker host | `.aidocs/docs/SERVICES.md` and `.aidocs/docs/services/catalog.md` |
| n8n workflows and API | `.aidocs/docs/N8N-OPS-ADMIN.md` |
| Hosts | `.aidocs/docs/infrastructure/hosts.md` |
| Deploying a new service | the `deploy-service` skill and `.aidocs/docs/services/playbook.md` |
| Project index (register this repo here) | `.aidocs/repos/index.md` and `notes.md` |

## Model access

- **One gateway fronts every model.** A shared LiteLLM gateway on the Docker host gives an OpenAI-compatible API. Apps call **roles** (aliases named by job), each with its own virtual key. This project needs its own key.
- **A second gateway (Bifrost) is on trial**, and the operator plans a trial with LiteLLM shut down. Treat the gateway as a generic OpenAI-compatible endpoint. Keep gateway-specific features, such as cost headers, behind one adapter.
- **Gateway policy today: no budgets or rate caps on any key.** A per-key budget for this project would need an exception (decision D-2 in `PROMPT.md`).
- **Gateway spend logs keep 30 days of prompts and responses.** This project's prompts will be in those logs.
- **No LLM tracing platform runs now** (Langfuse and Phoenix were removed). The project's `runs` table is its trace.

## Roles relevant to this project

| Role | What it is | Notes |
|---|---|---|
| `local` | DGX Spark. Serves **one model at a time**, shared with other apps | The operator chooses the model, and it changes. Today it is tuned for other workloads, not chosen for this project. Check the live status before you depend on it |
| `local-batch`, `local-fast` | The Strix Halo box (`aisvr`): a general uncensored Qwen model with vision | 65K context, **2 concurrent slots** shared with other apps. Thinking is on by default; turn it off for short answers |
| `embed` | `Qwen3-Embedding-0.6B` on the Docker host CPU | **1024 dimensions.** The only embedding model |
| `reason`, `simple` | OpenAI models through a **ChatGPT subscription pool** | No marginal cost, but plan limits apply. Check the provider terms before you use them for automated publishing |
| (none) | A metered OpenAI API route | **Does not exist today.** The brief's "$100/month in OpenAI API credits" needs a new gateway entry, or a change of plan (decision D-1) |

The brief assigns heavy reasoning to the Spark and background work to the Strix Halo box. The real constraint is different: the Spark slot is shared and operator-controlled, the Strix Halo box has only two slots, and embeddings run on the Docker host. Plan for low concurrency, and queue the work.

## Services to reuse

| Need | Existing service |
|---|---|
| Schedules, webhooks, publishing calls | n8n on the Docker host. It is excluded from auto-updates and uses the `latest` tag, so a manual pull after n8n 3.x ships would be a one-way upgrade |
| RSS ingestion | FreshRSS |
| Web search | SearXNG |
| Deep research | GPT-Researcher (already uses the gateway roles) |
| Notify the editor | ntfy |
| Admin Queue login | The homelab OIDC identity provider (Pocket ID), and Cloudflare Access for anything exposed outside the LAN |
| Metrics and uptime | Prometheus, Grafana, Uptime Kuma |

## Earlier work to reuse

- **X API research (2026-09-22):** a retired blog project researched posting to X and dev.to. The summary is in command-center's journal (`.aidocs/journal/2026-09-22-s1.md`). This project checked it again on 2026-11-29: `.aidocs/research/2026-11-29-platforms/x.md`. The homelab has no X integration running.

## Conventions

- New services follow the homelab deploy playbook. Their runbooks go in command-center, not on the host.
- Register this project in command-center's `.aidocs/repos/index.md` (one line) and `notes.md` (detail).
- Work that needs the operator's own hands goes in command-center's `mailbox/`.
