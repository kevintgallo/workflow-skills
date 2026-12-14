---
name: review-queue
description: Work through every open PR waiting for review — find the queue, dispatch one capped background worker per PR to run /review-pr (or /recheck-pr if it already has a review marker), report as workers finish, ask the lead immediately about any PR that lands with findings, and merge only what comes back clean and the lead approves. Use for "process the review queue", "work through what's waiting on me", "review all open PRs".
---

# Process the PR queue

**Usage:** `/review-queue [--watch]`. Read `../_workflow-shared/profile.md` and
`github-hygiene.md` first. Replaces reviewing PRs one at a time by hand.

## Step 1 — Resolve repo and account

Pin the `gh` account that sees the repo (hygiene doc). State the repo and account in one line.

## Step 2 — Build the queue

The queue is, in order of preference: PRs carrying the profile's `queue_label` (if defined); otherwise
open, non-draft PRs that have no review marker at their current head and that the person's review is
requested on or that target the default/release branches. Read via REST:
`gh api "repos/$REPO/pulls?state=open" --paginate`, then per PR the labels, `draft`, `base.ref`,
`head.sha`, and the comments' `<!-- review-pr:sha=` markers. For each PR decide:

- **No marker** → `/review-pr <n> medium`.
- **Marker at an older SHA** (re-queue after fixes) → `/recheck-pr <n>`.
- **Marker at the current head** → skip ("already reviewed at this head"), list it.
- **Draft, conflicted (`mergeable: false`), or CI red** → list separately with the reason; don't spend a
  review on a PR that can't merge. A draft is the author's (or a worker's) review stage: with
  `ci_skips_drafts` it is expected to carry no CI, and it joins this queue when marked ready.
Show the queue (number, title, author, base, size, plan) before dispatching.

## Step 3 — Dispatch, capped

One background worker per PR in its **own worktree** (a worker spawned unisolated that makes its own
detached worktree is fine; the review skills create theirs). **Cap at three concurrently.** Every first
pass runs at **`medium`** — never auto-escalated; `max` only on a specific PR when the lead asked for it.
Brief each worker with: the PR number, the exact skill call, that it is **review only — it never fixes
findings itself** (a fix worker is separate and only if the lead asks), that it must call
`AskUserQuestion` only where the skill says (a worker brief that says not to ask means the skill takes
its documented cannot-ask path), and to **block in the foreground** on every wait and report back its
verdict, findings (tagged blocking/non-blocking), the comment URL, and an `Unasked decisions:` line.
Don't pass any independent-final/gate flag unless the lead is explicitly acting as the final reviewer.

## Step 4 — Report as workers complete

One or two sentences per PR the moment it lands: clean, or the findings. **Whenever any PR lands with
findings, ask the lead right away** (`AskUserQuestion`, showing what was found): send back to the
developer / dispatch a fix worker / defer / waive (the latter two only if all findings are non-blocking) —
including on PRs the lead didn't author. Don't batch questions to the end, and never relay a worker's
"your call" without putting it as a real question. A fix worker pushes to the PR branch with the head
re-check guard from `/review-pr` Step 7 and is followed by `/recheck-pr`.

## Step 5 — Merge step (only on the lead's go-ahead)

Merge only a PR that is: reviewed at its **current** head, all findings fixed/deferred/waived by a person,
fixes verified by `/recheck-pr`, CI green on every check (hygiene doc), no conflicts, base as expected.
Ask once for the batch ("merge #12, #15, #19?"). Then per PR, in a fresh shell:

```bash
# merge only the verified head: GitHub refuses if it moved
gh api -X PUT "repos/$REPO/pulls/<n>/merge" -f merge_method=<profile's method, default squash> -f sha=<verified_head_sha>
```
You cannot approve your own PR (422) — leave approval to the person if the repo requires it. Delete the
branch afterward only if the profile says to, and **never** a long-lived integration/release branch.
After each merge confirm via REST that `state=closed, merged=true` and that the linked issue closed (a
closing keyword only fires on merges into the default branch).

## Step 6 — Watch mode (`--watch`)

Re-run Step 2 on an interval with a bounded foreground loop; report only changes (new PR, new push to a
reviewed PR, CI turning green). Stop when the queue is empty or the lead says so.
