---
name: status-board
description: Publish or update a shareable board (an Artifact page) showing where a set of GitHub issues actually stands — an umbrella and its children, a backlog slice, a milestone, or a list. Marks every claim verified, judgment, or inherited; surfaces part-done work that a merged PR left open; republishes in place so the link stays stable. Use for "show me where this stands", "make me a board", "I need a picture", or from /run-umbrella at each checkpoint.
---

# Publish a status board

A board is a **rendering** of work that already exists in GitHub, published as a page the person can open
and share — it outlives the session and answers *where are we* without re-reading a thread. GitHub stays
authoritative; the board never becomes a second source of truth.

**Usage:** `/status-board <issue#>` (umbrella + children) · `/status-board <query>` (area, label,
milestone, assignee, `gh` search, or numbers) · bare → ask what to render. Read
`../_workflow-shared/profile.md` and `github-hygiene.md` first. Per the Artifact tool's own
rules, run its `quickstart`/`artifact-design` guidance before writing the page.

## 1. Look for an existing board first — always

This is the step that gets skipped, and skipping it is how a person ends up with four boards that
disagree. For an issue-anchored board, read the issue for a `**Board:**` line; otherwise `Artifact` with
`action: "list"` and look for a matching title. Found → publish with its `url` (update in place). Publishing
without `url` from a conversation that didn't create the board makes a *second* board, not a new version.

## 2. Gather the verified half

Everything machine-readable and re-checked this run — and only that may be marked **verified**:
issue states and close reasons, PR states/mergeability/review state/labels, merged PRs closing the set's
issues, check-run results on open PRs' heads (hygiene doc). Use REST (`gh api`). Where a tracker field has
no search syntax (project fields, areas), read it back with the tracker's own query rather than a search
that returns `[]` and exits 0 — an empty slice that looks like a finished answer. Include `state` in the
node selection: an unset field means "not backfilled" on a closed row and a real gap on an open one, so
count gaps over the **open** subset only.

## 3. Decide the judgment half

Priority, what's next, what's risky, what you'd cut. Each of these is **judgment**, written as such.

## 4. Write the page

Sections: **headline state** (N of M closed; what's in flight; what's blocked and on what — separating
blocked-on-code from blocked-on-a-decision); **rows** (issue, state, PR, CI, one-line status, mark);
**part-done work** (a merged PR that closed or referenced an item but left bullets undelivered — read the
PR against the issue's scope list, don't trust the closing keyword); **what needs the person** (decisions,
approvals); **what just changed** since the last version; **timestamp and source query**.

**Mark every claim `verified`, `judgment` or `inherited`** (a subagent or earlier session said it and you
didn't re-check). A board where everything reads as equally certain is worse than none. If the slice is a
query rather than a closed set, say which form it is — only a complete read supports "this is everything
open in X", and that decays with the next filed issue.

## 5. Publish, and record where the next session will look

Publish (private by default; the person decides on sharing). Put the URL on the umbrella/issue on a line of
its own — `**Board:** <url>` — the first time; that line is the mechanism a cold session looks for. For a
standing slice with no home issue, record the URL in the handoff and the profile or a pinned note.
Republish in place at every checkpoint.

## What not to do

Don't hand-edit the board to say something GitHub doesn't; don't mark a claim verified from memory; don't
republish without `url`; don't use the board in place of saying out loud what just happened.
