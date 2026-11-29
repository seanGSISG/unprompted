# admin/

The **Admin Queue**: the editor's only point of control. No code exists yet. Phase 0 (deliverable D5) chooses the stack and defines the API contracts. The default candidate is Next.js with shadcn/ui, which matches the other homelab web UIs. Appsmith and Retool are the alternatives to compare.

## Required features (from the founding brief)

1. **Queue list**, filterable by status: `scouting`, `researching`, `drafting`, `pending_review`, `on_hold`, `approved`, `published`, `rejected`.
2. **Side-by-side diff and memory inspector**:
   - the raw local draft against the post-audit revision;
   - git-style diffs of the `SOUL.md` and `INTERESTS.md` changes from the run;
   - the memories and belief updates that the run created.
3. **Cost and telemetry badge**: the cloud spend and the local compute usage for the draft, the cloud budget left this month out of $100, and the platform spend this month (for example, X API credits).
5. **A preview of the post as the platform will show it**, including the part shown in the feed before "Show more" (added after the move to a social platform).
4. **Inline Markdown editor and one-click actions**: **Approve & Publish**, **Reject** (writes a negative reward to `INTERESTS.md` and to memory), and **Hold**.

## Constraints

- Every action writes an **approval record**: who, when, which action, and a hash of the exact draft version. The publish workflow in n8n requires a matching approval record.
- An approval resumes the paused LangGraph run through the agent API.
- The UI must sit behind authentication. Phase 0 decides how it is exposed (decision D-11 in `PROMPT.md`).
