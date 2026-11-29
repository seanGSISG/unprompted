# identity/

The columnist's workspace files. The pattern comes from the OpenClaw agent workspace (persona files loaded into every session) and from Letta's agent-edited memory blocks.

## Ownership

| File | Owner | Who may change it | How |
|---|---|---|---|
| `CONSTITUTION.md` | Editor | The editor only | A reviewed PR. The agent runtime must not be able to write it (proposal: read-only mount, no DB write grant, and a hash check at the start of each run) |
| `SOUL.md` | Columnist | The reflection pass only | Versioned. Every change is stored with a diff (`identity_history` table) |
| `INTERESTS.md` | Columnist | The curiosity and reflection graph nodes, and rejection feedback | Versioned the same way |

The files in this folder are the **Run 0 seeds**. Phase 0 decides where the live copies are stored (database, git, or both) and whether their history is mirrored to this public repo.

## Provenance

The three files were transcribed from PDF exports on 2026-11-29. The text is unchanged. Only the layout was converted to Markdown: the interests table became a Markdown table, and the empty checkboxes became `- [ ]` task items.

## Known issues in the seeds

These need a decision or a fix in Phase 0. See `PROMPT.md` sections 3.4 and 6.

1. **Em dashes in the headings and the seed log entry.** The constitution bans em dashes in output, and these files are put into every prompt, so the model can copy the habit. Proposed fix: replace them with colons. `CONSTITUTION.md` needs the editor's approval for that change.
2. **"Ethics Puzzles, Small Edition"** is the preferred format of a topic cluster in `INTERESTS.md`, but it is not one of the seven formats in the founding brief.
3. **"Cycle" is not defined.** The decay rate is "per unused cycle".
4. **The constitution names only OpenAI as the cloud provider.** The homelab reaches OpenAI models through a gateway, and today only through a subscription pool. The wording must match the chosen cloud path.
5. **The constitution names Buttondown and Ghost in its publication gate, and the seeds say "issue".** On 2026-11-29 the editor moved away from an email newsletter to public posts on a social or blogging platform (X is the lead candidate). Proposed fix: make the gate wording platform-neutral. This needs the editor's approval (decision D-13). Until then, read "issue" as "post".
6. **Self-modifying identity files are a known attack path.** These files are put into every prompt as trusted context. Published research shows prompt injection that rewrites `SOUL.md` and survives restarts. Scouting reads untrusted web text, so the design must validate every identity change. See `.aidocs/research/2026-11-29-baseline/orchestration-and-budget.md` section 7.
