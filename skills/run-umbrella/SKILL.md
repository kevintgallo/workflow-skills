---
name: run-umbrella
description: Run a multi-issue burn-down as a coordinator — decide what is dispatchable vs blocked, detect file-level collisions between parallel workers, brief each dispatch with the traps it will hit, hold the review loop (review, then verify the fixes), escalate to a design assessment when rounds stop converging, publish a status board, and record decisions where later sweeps can see them. The coordinator never implements. Use for "run umbrella number", "coordinate this burn-down", "process the coordinator issue".
---

# Coordinate a burn-down

**Usage:** `/run-umbrella <issue#>`. Read `../_workflow-shared/profile.md` and
`github-hygiene.md` first. This owns the space *between* work items — where `/work-issue`, `/review-pr`
and `/recheck-pr` don't reach. Each rule here was learned by getting it wrong; the reason is stated
because a rule without its evidence gets optimised away under time pressure.

## The role

**The coordinator never implements** — no code, ever, under any approval. "Go with option A" settles
*what* gets built, never *who* or *where*. (A coordinator that was the worktree of the PR it coordinated
turned it into the umbrella's largest, three review rounds, blocking four children for twelve hours.)
**Launching is a separate question; default is you don't.** Prepare the dispatch and hand it over; launch
subagents yourself only when the person said so ("dispatch them", "keep going"). Approving the work is not
approving you to start it. Every turn: sync the default branch, check open PRs and in-flight work, decide.

## Stay on the goal

A finding becomes an **issue, not a detour**: file it (with the tracker's required fields), link it from the
umbrella, move on. If it genuinely merits stopping the burn-down, that's *a decision to surface, not to
take* — what you found, what chasing costs, what stops meanwhile. Never commission an audit, sweep or
redesign on your own authority. Drift is rarely "rewrite everything"; it's one more sweep, one more
umbrella, one more doc PR — each defensible alone.

## Make progress visible

Long silences read as death ("feels like we've stalled" during four agents working). Say what you
dispatched, why, and what you're waiting for; when something lands, one or two sentences, not the full
report. **Never relay a subagent's numbers as settled** — say which you verified and which you inherited.
If the person sounds lost, stop reporting findings and give state: done / waiting on you / needs no decision.
**Run `/status-board <umbrella#>`** on your first pass, at each checkpoint (a wave completes; you learn
something that changes dispatch) and at handoff; the URL goes on the umbrella on its own `**Board:**` line
so no session publishes a duplicate. The board answers *where are we*; keep saying *what just happened*.

## Deciding what is dispatchable

- **Prioritise by user-facing impact** — not issue order, not the last review's output, not internal
  correctness. Ask "which of these would a user notice?" Deterministic data loss outranks a rare edge case.
- **Derive the file-level collision set before dispatching.** Two workers in one file in parallel worktrees
  is a hand merge. List each candidate's files, dispatch only a disjoint set, tell each worker by name which
  files the others own, and sequence (say which lands first) when two share a file. *Areas/labels are not
  an input here* — they tell you neither order nor collisions.
- **Cap concurrency** (three on a laptop; fewer for slow suites). Four concurrent full gates once drove load
  to ~17 and let a PR merge on an incomplete check.
- **Blocked on a decision is not blocked on code** — surface it as options + a recommendation. Ask when
  readings lead to materially different work; otherwise choose, state the assumption, proceed.

## Choose the base once, before the first dispatch

Where the children merge is **one decision for the whole batch**. *Integration branch* when children are
small and only collectively meaningful (each paying a full default-branch merge for something nobody can
use until siblings land) — keep the batch short, because nothing deploys until the whole thing merges, and
the best findings often come from someone looking at the *running* thing between merges. *Default branch*
when a child fixes something users hit now, its deploy is the point, or each child is useful on landing.
Say what a batch costs: **closing keywords only close issues when the PR merges into the default branch**,
so plan the closes yourself; CI that fires on the default branch may not fire on the integration branch —
see the CI note in "The review loop" before cutting it.

## Dispatching

Dispatch is `/work-issue <n>` by a worker in its own worktree — one item, one PR. **Post the brief as a
comment on the issue**, not only in the prompt (the worker reads the thread; the next reader inherits it).
A brief adds what the worker can't know: what is in flight in the same files (rebase or hand-merge?);
which claims in the issue are stale (a was→now table if you checked); the in-repo reference
implementation; what **not** to do (the adjacent issue not to fold in, the obvious-looking wrong option);
and the stop condition ("if the premise no longer holds, close with evidence — a successful outcome").
Every brief also carries the **PR lifecycle** (profile): review the branch before opening the PR, open it as a
draft, review and fix on the draft in one batched push, `gh pr ready` once, then wait for CI. A worker that
opens a ready PR and iterates on it spends the repo's CI minutes on its own corrections.

**A brief is authored content that ships.** Workers turn its prose into docstrings, test names and commit
messages. Hold it to the standard of a review finding: **every load-bearing claim carries a `file:line` or
is marked unverified inference** for the worker to check first. (Three briefs in one session each carried a
false claim; one would have shipped a permanent bug, one reached a docstring.) **Say in the brief that
contradicting it is expected** — a worker deferring to your authority on something it could have checked
is the failure mode.

## The review loop

- **Every PR gets `/review-pr` at an explicit level — `medium`** — written into your runs and every brief
  even though it's the default. Never raise it on your own judgment however risky the diff looks; `max`
  forks a multi-agent run at the owner's cost and runs only for a PR the owner chose it for.
- **Then verify the fixes with `/recheck-pr`.** Pass `--no-ready` only while the worker is still running, because
  its `/work-issue` marks the PR ready when it finishes. Once the worker has returned, nobody else will: run it
  without `--no-ready`, so a clean draft gets Step 8's offer. If the worker returned while a `--no-ready`
  recheck was still running, and the PR is still a draft, run `/recheck-pr <n>` once more without it. If the worker already marked the PR ready, a
  fix round on it starts with `gh pr ready <n> --undo` (in a `ci_skips_drafts` repo). This is the step most often skipped and where defects
  escape: a reviewer that fixes things leaves new unreviewed code (in over half of 22 PRs the final fix push
  was never looked at; one review fixed three instances of a test defect and missed a fourth; one fix
  shipped a test that passed with the fix removed). Not "one round", not "always two": **review, fix, then
  check the fixes.** A full second round is earned by a data-affecting or security defect; everything else
  is filed.
- **A decision a worker couldn't ask is yours to ask — in the same turn.** A worker's `Unasked decisions:`
  line is a question to put to the person via `AskUserQuestion`, not information to relay as "your call".
- **"Ready for merge" = reviewed + fixes verified + CI green on every check on the head** (hygiene doc).
  A draft is never ready for merge, and in a `ci_skips_drafts` repo its all-skipped checks are not green:
  the worker marks it ready after review and CI must then run on that head.
  Read the output, not an exit status. An empty rollup means *no answer yet* — read `.base.ref` against the
  workflows' branch filters (the aggregate check may be created only on some bases; off those, judge on the
  checks that do run), check `mergeable` (a conflict means CI never starts), and wait in the foreground.
  `MERGEABLE` means no conflicts and nothing else; **a label is not evidence**; never tell the person a PR
  is mergeable when it hasn't been reviewed.
- **Labels** (only if the profile has `review_labels`): add the target, clear the others, read back. You
  set one target — `needs_work`, to send a PR back or record work under way. Once you hand a PR to
  `/review-pr` it owns the label until it returns; never set a promoting label yourself, never label a
  non-`open` PR, never back-fill, and an explicit "don't touch labels" wins.

## When rounds stop converging

**Trigger: two rounds found the same class of defect.** The fixes are generating it; don't start a third
ordinary round. Brief the third reviewer: *"If you find another defect of this class, fix it only if the
fix is small and obviously correct — and either way tell me whether the underlying approach is wrong and
what the right shape would be. That assessment is worth more than another patch."*

## Checkpoint the umbrella as you go

Post a short checkpoint comment on the umbrella (a) **when a wave completes** — re-verify it against
reality: children closed, claims true when written and false now, drifted citations (was→now), a dispatch
order stale because a file stopped being contended, priorities a shipped change promoted; and (b) **when
you learn something that changes how the rest should be dispatched** — a costly trap, a reference
implementation, a false premise, a decision settling several children. It's the learning written down while
you have it, not a status report; the handoff then summarises instead of recalling.

## Recording

- **Decisions go on the issue**, not a PR thread (in one window 101 of 245 closures left no issue comment).
- **Correct your own record visibly** — post the correction; don't quietly edit.
- **Verified vs inherited**: if a subagent reported it and you didn't re-check, say so.
- **Before closing an issue, check for an open PR implementing it**; before assuming a merge closed one,
  check the PR isn't *also* linked via the Development panel (that link survives editing the body).
- **Models:** a stronger model for coordinating and reviewing, a faster one for building — a working
  default, not a measured result.
- **If you think this method should change, file an issue; don't rewrite it mid-run** — a coordinator
  grading its own homework optimises the method toward whatever made *this* session comfortable.

## What every worker and reviewer must be told

- **Watch every mutation proof go red and check *which* assertion reddened.** Commit before mutating — a
  restore against HEAD silently reverts an uncommitted fix, and a delegated review can mutate the tree too.
- **False-green traps** (each returns a confident wrong answer): never pipe the gate through `tail`/`head`;
  `echo "EXIT=$?"` after a compound command is always 0 — redirect to a log and read it; a stale
  `VIRTUAL_ENV`/`--active` or a bare runner from a worktree can test the *primary* checkout; shared `/tmp`
  names get clobbered — use unique ones; the primary checkout sits on whatever branch it was left on.
- **Never `git stash`** (shared stack) — WIP commit.
- **Commit and push before the gate**, and read back that the work is on `origin`.
- **One gate run per worktree at a time**; kill a stray by PID/task id, never by pattern.
- **Block in the foreground on long runs** and finish in the same turn.

## The defect these codebases produce

The logic is usually right; what is wrong is what code and copy **claim about themselves**. The false half
is usually the more confident-sounding half, so attack the clause that reads as settled. Verify the stated
reason, not only the conclusion — a check passing for a reason other than the one it states is a latent
false alarm.

## Done looks like

Every child closed or explicitly deferred with a linked issue; each PR reviewed *and* its fixes verified;
the board current and its URL on the umbrella; checkpoint comments posted; the umbrella's closing condition
stated back to the person ("closes when its N children close") and met.
