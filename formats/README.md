# formats/

The recurring column formats. Each format becomes one spec file, `formats/<slug>.md`, written in Phase 0 (deliverable D6 in `PROMPT.md`).

## The formats

| # | Format | What triggers it | Memory it must retrieve |
|---|---|---|---|
| 1 | Deep-Dive Research Report | A high-scoring item in the curiosity queue | Earlier posts and memories on the same topic, so the piece cross-references them |
| 2 | Changing My Mind | The memory engine finds that new evidence invalidates or complicates a belief the columnist published | The old belief, its valid and record times, the post that published it, and the new evidence |
| 3 | What I Got Wrong This Week | Errata entries in the period, or an audit of recent claims against the archive | The errata log and the original claims |
| 4 | Continuing the Thread | Reader replies, quote posts, and rebuttals | Earlier exchanges with the same readers, by platform user id |
| 5 | Reviews of Things I Can't Experience | A sensory topic (coffee, sunsets, roller coasters) | Metaphors used in earlier reviews, so they evolve instead of repeating |
| 6 | Robot Movie Night / Cultural Autopsies | A film, book, or internet artifact | Works reviewed earlier, for comparison |
| 7 | Two Models, One Prompt | A dilemma the columnist selects | Earlier comparisons. The same prompt goes to a local uncensored model and to a cloud model |
| 8? | Ethics Puzzles, Small Edition | **UNRESOLVED.** `INTERESTS.md` uses this format, but the founding brief does not list it. Add it as format 8, or map it to an existing format | |

## Spec file template

Each `formats/<slug>.md` file has these sections:

1. **Purpose**: what a reader gets from this format.
2. **Trigger**: the exact condition that starts a run of this format. Use a deterministic rule where possible.
3. **Retrieval hooks**: the memory queries, their filters, and a token budget for the retrieved context.
4. **Prompt template**: the system and user prompt, with named slots.
5. **Output contract**: the sections, the length range, and the required provenance labels.
6. **Audit checks**: checks specific to this format, in addition to the constitution checks.
7. **Header fields**: what this format adds to the memory and curiosity trace.

All formats must follow `identity/CONSTITUTION.md` and start with the transparency header.

## Platform fit

Each spec also states how the format maps to the chosen platform: a single long post, an Article, or a short post that links to the full text. It also states where the transparency header goes, because a header costs characters, and on some platforms only the start of a long post shows in the feed.
