---
name: work-backlog
description: Work a standing backlog of unrelated issues as a bounded session slice — decide what is worth doing at all (closures and refusals count), verify each stale premise before dispatching, amend an item whose prescribed fix is wrong, enumerate a write surface instead of grepping it, and hand any cross-item defect pattern to /file-umbrella. Use for "work the backlog", "burn down what's assigned to me", "process my open issues". For a single issue use /work-issue; for a connected set use /run-umbrella.
---

# Work a backlog slice

**Usage:** `/work-backlog <query>` — an area/label/milestone/assignee, a `gh` search, or issue numbers.
Bare → ask what the slice is. **One issue is not a slice** — hand it to `/work-issue`. Read
`../_workflow-shared/profile.md` and `github-hygiene.md` first.

**This skill is deliberately thin: everything in `/run-umbrella` applies unchanged** (dispatch briefs,
file-collision sets, concurrency cap, review loop, recording, staying on goal, no self-edits mid-run)
**except what follows.** Read that skill in full first.

## A backlog never closes, so the unit is a slice

An umbrella has a closing condition; a backlog doesn't, so nothing says when to stop. At the start
**state the boundary aloud**: how many issues, over what query, how many you expect to reach. At the end
the handoff is the **ranked remainder** — what you did *not* pick up and why the ranking put it there;
that ranking exists nowhere else once the session ends. Keep a standing board (`/status-board <query>`)
rather than a burn-down. A slice defined by a field you can't query reliably (e.g. an issue "area" with
no search syntax) must be *read back* from the tracker, not assumed; say which slice form you used,
because only a complete read supports a completeness claim — and a count decays with the next filed issue.

## Selection, not ordering

An umbrella arrives with its children decided; **choosing what is worth doing at all is the work here**,
and the best outcomes are routinely closures and refusals — an item whose own design already shipped, an
item whose stated build trigger never fired in production. Budget for that: for a meaningful fraction of
items `ALREADY-DONE`/`STALE`/`DUPLICATE`/`NEEDS-DEFINITION` is the *expected* result. Rank in this order:

1. **Does the premise still hold?** (first — dissolved premises are never ranked, never dispatched)
2. **Is the defect reachable?** A real-but-unreachable item is a hardening pass however bad it reads.
3. **User-facing impact** — governs the order of whatever survives 1 and 2.

## Verify the premise before ranking

Backlog items are months old against a codebase that moved. Check each premise yourself (code exists,
behaves so, not fixed elsewhere, not a duplicate, justification not deleted). An item can be **right
about the shape and wrong about the reach** — record *reachability separately from correctness* and
rank on it: the unfiled twin beside an unreachable item may be the live bug.

## Amend before you dispatch

A backlog item may prescribe a fix that doesn't work or makes things worse (e.g. a row lock that removes
an accidental partial shield). When evaluation shows that, **amend the issue visibly first**: a comment
with the reasoning *and* a banner at the top of the body naming what changed and when (severity /
premise / mechanism / remedy), changed passages marked, superseded text **struck through, not deleted**.
The body is the record of what was originally asked; a worker who reads only the body must not miss it.

## Enumerate the write surface; don't grep for it

A grep audit (module-level state, locks, globals, caches) is blind to writes that depend on *what is
loaded from the DB*. For the item under evaluation: **for every route, method, sweeper or reconciler that
writes, name what it writes and what serialises it** — one row each in a table, guard named. A guard you
can't name is a gap, not "probably fine". Scope it to the item's write paths (never a sweep of whole
services on your own authority — surface that as a decision). The enumeration can outrank the item that
prompted it. It is a finding, not a licence to fix: file each gap as its own issue.

## Cross-item patterns are this skill's unique product — and its exit

Only a backlog can show *unrelated* items sharing one defect class. **Trigger: two unrelated items, one
class.** *Unrelated* = different surfaces and originating work (three findings in one service are one
item). *One class* = **the same fix sentence closes them**, and that sentence must name the edit, not
the area — if it would fit any bug on the surface it's a bucket. Record the class on each item as you
dispatch or close it (board row or running note) and read the trigger off that list. Then **hand over,
don't run the cluster here**: `/file-umbrella` on the findings, then `/run-umbrella` on what it files. If
the pattern is a *rule*, file it as its own issue for someone else to promote — don't promote your own
findings into policy mid-run.
