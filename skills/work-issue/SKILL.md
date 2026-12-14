---
name: work-issue
description: Project-agnostic skill to process one backlog issue by number — EVALUATE first (already done? stale? duplicate? under-defined? blocked?), then close it with evidence, write up the decision it needs, or implement it in an isolated worktree, gate it, open a PR and review it. Use for "work issue number", "pick up number", "process work item number", or to hand a backlog item to an agent. If the repo ships its own process-work-item skill, prefer that one.
---

# Work an issue — evaluate first, then act

**Usage:** `/work-issue <issue#>`. Read `../_workflow-shared/profile.md` and
`github-hygiene.md` first (profile, account, fresh shells, worktrees, foreground waits) — binding here.

The evaluation is the point, not preamble. A backlog holds items written before a fix landed
elsewhere, duplicates, and asks nobody scoped. Building one of those is worse than doing nothing: it
creates a PR to reason about and can re-add behaviour that was removed on purpose. **A verified "already
done, closing it" is a successful outcome. So is "this needs a decision; here are the options."**

## Step 1 — Read the issue in full

Require a number (ask; don't guess). `gh issue view <n> --comments`. Read the body and **every
comment** — issues get narrowed, redirected or half-resolved in their threads; the title and opening
paragraph are the stalest part. A "not in scope" list, stop rule or acceptance criterion is binding for
the rest of the run. Follow every reference (`Refs #`, "blocked by #", linked PRs): that is usually where
the staleness lives. If you were dispatched by a coordinator, the thread carries a brief naming what's
in flight in the same files — its scope boundary is binding, but it may be wrong (Step 2 still applies).

**Tell the person in 1–2 sentences what the issue actually is** before moving on — every time.

## Step 2 — Verify the premise against the code

Don't accept the issue's framing. On the latest default branch (`git fetch origin`):

- Does the described code still exist and behave that way? Read the files. A quoted snippet that no
  longer exists is the strongest staleness signal. Re-locate citations **by content, not line number**.
- Did something else fix it? `git log origin/<default> --oneline -- <path>` and `git log -S'<symbol>'`.
- Duplicate? `gh issue list --state all --search '<keywords>'`.
- Was the premise *removed* rather than fixed? A justification can die while the code it describes is
  untouched (the caller whose poll it reasoned about was deleted).
- Does an **open PR already implement it**? (`gh pr list --state open --search "#<n> in:body"`.) Then
  work on *that* PR — never a second PR, which restarts CI and splits the review history.
- Is the prescribed fix itself wrong? Check it would work and not worsen the defect.

## Step 3 — Classify (state it before acting)

| Class | Action |
|---|---|
| `READY-SMALL` / `READY-MEDIUM` | Step 5 (medium: or agree a first slice) |
| `NEEDS-DEFINITION` — premise holds, scope/approach needs a product or architecture decision | Step 6 |
| `ALREADY-DONE` / `STALE` / `DUPLICATE` | Step 4 |
| `BLOCKED` — needs a human: admin setting, a secret, billing/product approval, third-party access | Step 6 — say exactly what unblocks it |

**Cite evidence** for done/stale/duplicate: a path and line, or a merged PR. "It looks done" is not a
verdict — if you can't point at the thing, it's `READY-*`. Check **collisions** before building: in-flight
work on the same files, or a workspace-wide change (lockfile, shared config) another run is making; say
so and confirm rather than proceeding.

## Step 4 — Close it with evidence

No PR. Comment the evidence so a reader can verify without redoing the search (file+line or PR number),
then close — `completed` if what was asked is now true, `not planned` if unwanted or the premise
dissolved; for a duplicate close the newer and name the survivor. Report the closure to the person.

## Step 5 — Implement

**Already-open PR?** Check it out, sync the default branch into it (merge, don't rebase or force-push a
pushed branch), fix in place, push to the same branch — then still do "Review it" below.

Otherwise **isolate**: a new worktree on a branch named per the profile (`branch_naming`; it should
carry the issue number so parked work is findable with `git ls-remote origin '*<n>*'`). **Confirm it is
on the latest default branch**: `git fetch origin; git rev-list --count HEAD..origin/<default>` must
print 0 — a stale base makes the local gate prove the wrong thing and lets a concurrent change be
silently reverted at squash time.

Read the repo's rules matching the files you'll change (profile doc), then implement inside scope:

- **Honour not-in-scope literally.** Adjacent problems become follow-up issues, not extra diff.
- **What the code says about itself is part of the deliverable.** If your change falsifies a nearby
  comment, docstring, hint, error message or doc, fixing it is in scope. Don't write a claim you
  haven't checked.
- **Don't replace one invented value with another** (fake phone number, made-up figure): remove it or
  source a real one.
- **Prove any test you add bites.** Commit the fix, mutate the source, run the test, *see red yourself*,
  restore, see green. Then check **which assertion** reddened — a proxy (a CSS class literal) isn't the
  claim. Beware a wait/timeout something other than your change can satisfy (a debounce satisfying a
  default wait). An existing test asserting the losing behaviour may be the wrong one — read before
  assuming your fix is.
- **Record anything a future reader needs on the issue** (decision, stale premise, deliberate
  residual) — not only in the PR body; sweeps read issues.
- Never `git stash`; WIP commits instead.

**Commit and push *before* the gate**, as separate commands (never `&&`-chained), then read back
`git status --porcelain` (empty) and `git rev-list --count @{u}..HEAD` (0). A long gate backgrounded or
interrupted with nothing pushed is indistinguishable from an abandoned job. Footer/title per the profile.
Note that a push to a branch with no PR yet starts no CI — the gate is local until the PR opens.

Then run the **gate** (profile) in the foreground, output redirected to a unique log you then read; one
run at a time per worktree; a docs-only change still needs whatever repo-level gates cover docs/config/
workflows. If it fails: fix, commit, push, re-run — `origin` is never behind the worktree during a gate.

### Review the branch before there is a PR

The first review happens on the branch, before the PR exists. With the gate green and everything pushed,
run `/code-review` (or the repo's own review) on the branch diff against the default branch, from the
worktree. Fix or consciously dismiss each finding, commit, push, re-run the gate — **one batched push, not
one per finding.** This is the step that gets skipped and replaced by a post-PR review, which only moves the
same fixes onto an open PR where every push re-runs CI.

Open the PR **as a draft** (`gh pr create --draft`) linking the issue (`Closes #<n>`) with the profile's
title format; state in the body which shape you chose when the issue left several open, **and what the
branch review found and what you ran**. Never push the default branch, never force-push, never merge.

### Review it, then mark it ready — don't leave that to whoever dispatched you

Applies to a new PR *and* a fix pushed to an existing one (a reviewer's own fixes are unreviewed code).
Commit anything uncommitted first. `/review-pr <PR#>` takes no `--final`/gate-lane flag here (a self-review
is not an independent final review); once fixes land, run `/recheck-pr <PR#> --no-ready`: this skill marks the
PR ready itself, and recheck-pr's Step 8 offer would mark it ready before this item is finished.

**If the profile says CI skips drafts (`ci_skips_drafts`)** the draft has no CI to wait for, and every push
to a *ready* PR re-runs all of it, so:

1. Run `/review-pr <PR#>` on the draft now (spec, security, claims, repo rules; CI is not applicable yet).
2. Fix what it and `/recheck-pr` find **on the draft, in one batched push**, and re-run the gate.
3. Only then mark it ready, once, following the hygiene doc's "Marking a draft ready, then waiting for its CI"
   step by step. **The head must be the SHA of the newest review marker, and that marker's verdict clean:** every
   finding ✅ or ⏭ by a person, nothing new left open. If the last `/recheck-pr` pushed fixes of its own,
   they are unverified, so run `/recheck-pr <PR#> --no-ready` again first. If it left findings open, fix them
   (one batched push) and recheck. Then `mergeable`
   must be true and the draft's runs finished (bounded), then `gh pr ready <PR#>` and confirm `.draft == false`.
   Then `ready_at`: count the events before, and wait for the count to rise. Never mark it ready to "see the
   checks".
4. Wait for CI to conclude with that procedure's loop, in the foreground (`timeout: 600000`; key checks for this
   base only). On `NOT REPORTED`, follow its step 5: on a conflict, `--undo` and confirm. Otherwise repeat the
   bounded call in this turn, up to three times in all, and report it as not concluded if it still is. A red
   check is fixed with one batched push, for what CI found only.

**Otherwise** (CI runs on drafts too) wait for CI to conclude first, in the foreground, then review as
above — still batching every round of fixes into one push. Mark the PR ready only once the review is done
and CI is green, or per the profile's convention if it says otherwise.

## Step 6 — Write up the decision (NEEDS-DEFINITION / BLOCKED)

Deliverable is the write-up, not code: the real question, the options with the tradeoff that separates
them, a recommendation and what it costs to be wrong; for BLOCKED, exactly which human action unblocks
it. Post it on the issue and stop. No PR against an unagreed scope.

## Step 7 — Report

One short block: what the issue is (one sentence, repeated); class + evidence; what you did (PR #,
closed, write-up); anything out of scope deserving its own issue; PR/queue state; and a line
**`Unasked decisions:`** — `none`, or each decision you could not put to a person (a fix/leave default
a review took, a finding left open) with the default applied, so a coordinator can ask it instead of
relaying "your call". If you opened a PR you already reviewed it — say what the review found. The issue
closes when the PR merges; don't close it by hand too.
