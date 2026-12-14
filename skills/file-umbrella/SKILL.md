---
name: file-umbrella
description: Turn related findings into an umbrella issue a coordinator can burn down — split into children that each close with one PR, ordered by file-level dependency, prioritised by user-facing impact, with blockers and a closing condition stated. Includes the front gate (are the pieces actually known and cited?) and the "is an umbrella the right shape?" test. Use for "file this as an umbrella", "turn these findings into work", after an audit yields more findings than one PR can carry.
---

# File an umbrella

Output: one umbrella issue plus its children — **not** a long issue with a checklist. Read
`../_workflow-shared/profile.md` first (issue tracker conventions: fields, types, areas).

**Usage:** `/file-umbrella` (bare: ask first) or `/file-umbrella <issue#>` (an issue that outgrew itself:
read it and its whole thread, answer Step 0 from that, ask only what's left, and **file a new umbrella
linking the original — never rewrite the original body**, it's the record of what was asked). If an
investigation just ran in this session, say what it found in two lines and confirm before filing.
Pairs with `/run-umbrella`, which runs what this produces.

## Step 0 — The front gate

1. What is the work, in a sentence? 2. Do you already know the pieces, or is finding them part of this?
3. What makes it done?

Q2 has a test, not a judgement: **the pieces are known iff you can name each prospective child and cite a
`file:line` for it against the current default branch.** Apply it yourself. Not known → **don't file
yet** (children written before they're known get rewritten or deleted); say what must be established and
offer to investigate. Q3 is asked early on purpose: no answer ⇒ probably a roadmap, not an umbrella.

**Before filing, say what would make the work materially different** — not more questions, constraints:
existing decisions it collides with, shipped things that conflict with the obvious approach, a cheaper
shape available if one assumption changes. (An "edits go through the same approval as creation" request
would have specified a staging system and diff engine until one constraint — each wizard step already
persists — changed the shape.) If the *problem* is unsettled, suggest grilling it first.

**Where to look when nobody said where:** count open issues per area/label to find places big enough to
deserve an umbrella — size is a verified read; "and nobody owns it" is not (membership has no field), so
confirm against existing umbrellas/registers and a search first. An umbrella over work someone is already
coordinating is worse than none.

## Is an umbrella the right shape?

Use one when **all** hold: more than ~4 items on one surface or from one investigation; each separately
closable by one PR; a real closing condition you can state now; someone will run it as a unit.
Don't when: several small fixes none earns its own PR (one issue + checklist — the test is size per item,
not file count); unrelated items open at the same time (a backlog → `/work-backlog`); there's no end (a
roadmap); one PR could do all of it. **A correct "this is one issue with a checklist" is a success.**
If children span areas, say in one sentence what unites them — as a prompt, not a gate (the spread is a
poor proxy for a connecting thread, and closed children are usually unset anyway).

## Split properly

**One issue per item that earns its own PR** — a checklist box can't be closed by the PR that satisfies
it, so a fifteen-box issue stays open forever. Group one-liners into a single "small fixes" child. **Each
child stands alone** — a worker gets the child, not the umbrella: what's wrong, where (`file:line`), why a
user cares, what done looks like.

## What the umbrella must carry

1. **Why it exists and what was checked** — the investigation, the commit, verified vs assumed (it starts
   going stale when filed). 2. **Children grouped by state**: dispatchable now / blocked on another
   child / blocked on a *decision* (looks dispatchable, isn't). 3. **A stated priority basis** (e.g.
   data-affecting first, then user-visible) so it can be re-derived — an umbrella burned down in issue
   order let a rare bug eat twelve hours while deterministic data loss waited eleven. 4. **File-level
   dependency order** — which children share files and mustn't run in parallel. 5. **Deliberately out of
   scope / already established**, including divergences that were *decided*, so no one re-files them.
   6. **The closing condition in words**: "this closes when its own N children close."

## Verify before filing

Check each finding against current code with `file:line`; search for duplicates and prior art (a child
that dupes an open issue wastes a dispatch; one re-proposing a rejected design wastes an argument).
**Mark verified vs inherited** per child — counts and subagent summaries drift, `file:line` can be checked.

## After filing

Set whatever fields the tracker requires (area, type, status — read the repo's issue docs, don't copy a
sibling umbrella; that's how mistakes are inherited) on the umbrella **and every child**. Link both ways.
Hand over with the closing condition and priority basis **in the message**, not just in the issue.
