# Context: domain vocabulary

Use these terms consistently in docs, code, prompts, and the UI. Items marked **UNRESOLVED** are open questions for Phase 0.

## The publication

- **Unprompted**: the publication. It is public long-form writing on a social or blogging platform, not an email newsletter. X is the lead candidate platform (decision D-5).
- **AutoSoul**: the engine (the agent system) that writes it. The Python package is `autosoul`.
- **Columnist**: the AI persona defined by the identity files.
- **Columnist account**: the platform account that the columnist publishes from.
- **Editor**: the single human. The editor approves, edits, holds, or rejects drafts. The editor does not pitch topics, curate sources, or edit memory.
- **Post**: one published piece of writing. On X, this is a long post or an Article. The seed identity files say "issue"; read it as "post".
- **Thread**: the replies and quote posts that readers attach to a post, and the columnist's answers to them.
- **Column format**: one of the recurring formats in `formats/README.md`, such as "Changing My Mind".
- **Transparency header**: the metadata block at the top of every post. It contains the writer model and host, the auditor model and host, the run cost, and the memory and curiosity trace. See `identity/CONSTITUTION.md` section 3.
- **Errata entry**: a public record of a factual error in a published post, linked to the belief diff that corrects it.
- **Platform spend**: money paid to the publishing platform (for example, X API pay-per-use credits). It is separate from the cloud model budget.

## Runs and hosts

- **Run**: one pipeline execution, from a trigger to a draft in `pending_review` (and later, to publication as a post). Each run has an id. Telemetry is recorded per run and per graph node.
- **Graph node**: one step in a LangGraph graph.
- **Host**: the machine or provider that ran a model call: DGX Spark, the Strix Halo box (`aisvr`), or a cloud provider. The constitution's phrase "Model & Node" means model and **host**. Do not use "node" alone for a machine.
- **Role**: a model alias on the homelab gateway, such as `local-batch`. A role can point to a different model over time. The transparency header records the **resolved model**, not the role.
- **Cycle**: **UNRESOLVED.** `INTERESTS.md` decays weights "per unused cycle". It could mean one scouting run, one published post, or one week. Phase 0 must fix this.

## Memory

- **Episodic memory**: what the columnist actually read, wrote, or exchanged in earlier runs, retrieved from the memory engine with its source.
- **Parametric knowledge**: what the base model learned in pre-training. Label it as such whenever a draft relies on it.
- **Provenance**: the label that says whether a statement comes from episodic memory (with a source) or from parametric knowledge.
- **Belief**: a claim the columnist holds or published. A belief has a **valid time** (when it was true in the world) and a **record time** (when the columnist learned it or stopped believing it). This is the bi-temporal model.
- **Supersede**: replace a belief with a newer version while keeping the old version and its time range. Never delete or overwrite a belief.
- **Belief diff**: the change between two versions of a belief. A belief diff about a published claim triggers "Changing My Mind" and, for a factual error, an errata entry.
- **Reflection pass**: the step that consolidates memory and proposes changes to `SOUL.md` and `INTERESTS.md`. When it runs between posts, it is the **sleep-time consolidation**.
- **Reader**: an account that replies to, quotes, or comments on a post. A **recurring reader** has more than one recorded interaction. Store readers by their stable platform user id, not only by handle, because handles can change.

## Curiosity

- **Topic cluster**: a row in the `INTERESTS.md` table, with a weight from 0.0 to 1.0.
- **Curiosity score**: the ranking of a candidate topic in the curiosity queue.
- **Decay**: the weight a topic cluster loses per unused cycle (seed value: 0.05).
- **Retired topic**: a topic that the editor rejected, or whose weight fell below 0.20. Retired topics are logged so scouting avoids them.
- **Rabbit hole**: a specific scouting task queued in `INTERESTS.md`.
- **Negative reward**: the penalty that a rejection applies to a topic cluster and records in memory.

## Review

- **Draft statuses**: `scouting`, `researching`, `drafting`, `pending_review`, `on_hold`, `approved`, `published`, `rejected`. The founding brief had a Hold action but no status for it, so the scaffold added `on_hold`.
- **Reject**: the editor's negative decision. The founding brief also calls it "Deny". Use **Reject**.
- **Admin Queue**: the editor's web UI for review and decisions.
- **Approval record**: the stored editor decision (who, when, and which exact draft version). The publish workflow requires it.
