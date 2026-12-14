---
name: review-pr
description: Project-agnostic PR review by number — delegates the correctness pass to /code-review, then adds what a diff-level tool cannot see (spec match against the linked issue, security, the repo's own quality bar, false self-descriptions, test honesty) and a standards checklist derived from the repo's own CLAUDE.md / .claude/rules / ADRs. Reviews at a pinned SHA in an isolated worktree, posts ONE marker-stamped comment, then asks fix / leave / defer / waive. Use for "review PR number", "do a code review on this PR". If the repo ships its own pr-review skill, prefer that one.
---

# Review a PR — correctness, spec, claims, and the repo's own rules

**Usage:** `/review-pr <PR#> [level]` — `level` (`low|medium|high|max`) is forwarded verbatim to the
delegated `/code-review`; omitted means **`medium`**. This skill never raises it on its own and never
uses `ultra` (billed, user-triggered). A diff touching money / auth / writes / concurrency gets one
line in the comment — *"ran at medium; `/review-pr <n> max` is available"* — not a heavier pass.

Before anything: read `../_workflow-shared/profile.md` (resolve the project profile) and
`../_workflow-shared/github-hygiene.md` (account, REST, fresh shells, worktrees, CI, waiting).
Both are binding here.

The follow-up half is `/recheck-pr`: once fixes land, it verifies the findings were fixed instead of
re-running this whole review.

## Step 1 — Resolve, claim, anchor, isolate

1. Require a PR number; never guess.
2. Pin the `gh` account, then read the PR via REST: state, title, head/base refs, `head.sha`, labels,
   body, `isCrossRepository`. If not `open`, confirm with the person before continuing.
3. **Soft lock.** If the profile defines `review_labels` and the PR already carries `in_progress`, stop
   and ask — another pass may be live (two passes post competing baselines and push to one branch).
   Otherwise claim `in_progress` *before* checking out (add first, clear others, read back). Note the
   **prior** label: Step 8 restores it if this pass concludes nothing. No `review_labels` → no lock,
   and say so in the report so nobody reads a clean run as a guarded one.
4. `anchor_sha=$(…head.sha)` **before** fetching; fetch; `git cat-file -e`; create the detached
   worktree (hygiene doc). The pass runs there, always. If it can't be created, say in the comment
   and report that **this pass ran without its own worktree** and name the tree used.
5. Pull the diff and file list over REST (`Accept: application/vnd.github.v3.diff`). A review needs no
   checkout — say so when you invoke anything that might want one.

## Step 2 — Correctness, delegated

Invoke `/code-review <level> <PR#>` — **level first** (after the target it is silently ignored and the
last-used level is reused; if the run says "Reusing effort level", say so in the comment). Always name
the level; pass **no flags** (`--comment`/`--fix` pre-empt this skill's single comment and its ask).

- **Commit anything uncommitted in the tree you were invoked from first** (WIP commit, never stash):
  the delegated pass can check out branches and silently discard uncommitted edits.
- Tell it findings come back to this pass and add a **hypothesis** if you have one (a prior round hit
  a defect here; a docstring makes a claim worth attacking). Targeted reviews beat general sweeps.
- When it returns: `git rev-parse HEAD` must equal `anchor_sha` (hygiene doc).
- **Returned = a completion signal** (the Skill result, or a workflow state file with `status:
  completed`) — a returned run with no findings is a clean review. **No completion signal at all is
  un-returned: `unfinished`, never `clean`.** Poll any state file it leaves in a bounded foreground
  loop and try `SendMessage`/`ListAgents` before concluding, list the channels tried in the comment,
  and expect late delivery: if findings arrive after you concluded, fold them in and post a
  correction that says the pass returned, lists its findings, and says they were folded in.
- If it didn't complete, finish your own read first so the person sees what you found, then
  `AskUserQuestion`: **re-run** (same level), **accept this pass without it** (only a person may pick
  this; record "the delegated `/code-review` did not complete; <who> accepted"), or **stop** (Step 8's
  incomplete row). A pass that cannot ask stops. Never present your own read as the delegated pass.
- If `/code-review` doesn't exist in this environment, do the correctness pass yourself and say so.

**Then add what it cannot know** — read the diff yourself and the originating issue (`gh issue view`
on whatever the PR links, not the PR's own summary):

- **Spec match** — does it do what the issue asked, no more, no less? Honour the issue's not-in-scope
  list and stop rules.
- **Security** — secrets committed, input validation at boundaries, authn/authz on new routes,
  injection/SSRF/path traversal, overly broad CORS or permissions, credentials in client bundles or
  config literals.
- **The repo's quality bar** — as its CLAUDE.md/AGENTS.md states it. Default if silent: no unrequested
  abstraction, no dead code or half-finished paths, comments only for non-obvious *why*.
- **Self-describing claims** — does every comment, docstring, hint, error message, test name and
  PR-body statement stay *true* of the code after this change? The costliest defects are confident
  claims that are false (an ordering guarantee that was never the working property; an error naming a
  remedy that can't work). **Attack the clause that reads as most settled** — the hedged one is
  usually the true one.
- **Test honesty** — re-run at least one of the author's mutation proofs and check **which assertion
  reddened**: one reddening only on a CSS literal while the structural assertions passed, a proof that
  passes some runs with the fix removed, a wait that something other than the change can satisfy, a
  correct change silently disarming an existing test.

## Step 3 — The repo's own standards

Per the profile doc, read every `.claude/rules/*.md` whose `paths:` match a changed file, plus the
`CLAUDE.md`/`AGENTS.md` sections and ADRs they cite. Evaluate **only** the areas whose trigger files
are in the diff, and judge against what those documents actually say. Typical areas worth looking for
in any repo: auth/route conventions, config and secrets handling, DB/migration rules, API-client or
proxy wiring that must change in lockstep with a new endpoint, deployment discipline (no manual
changes to live environments — flag any script or runbook that instructs one), docs placement,
dependency/lockfile rules. If the repo has no written standards, say "no project standards found" and
skip — do not import another repo's.

## Step 4 — Merge and tag

One report, two headers: `## General Code Review` and `## Standards Review`. Each finding: file/line,
one-sentence defect, concrete failure scenario (what input/state → what breaks). Most severe first.
A clean section says "No issues found." plainly. **Tag every finding `blocking` or `non-blocking`:**
blocking = correctness, data, security, CI, **or a false claim a reader would act on**; non-blocking =
wording, a stale pointer, style, hardening that changes nothing a caller relies on. Unsure → blocking.

## Step 5 — Post one comment

Plain comment (not a formal review — it shouldn't count as an approval):

```bash
gh api "repos/$REPO/issues/<n>/comments" -F "body=@<unique tmpfile>" --jq .html_url
```

Head it with, verbatim (`/recheck-pr` greps for it):
```
<!-- review-pr:sha=<anchor_sha> -->
_Reviewed at `<short sha>` · delegated review level: <level> (<caller-chosen | default>)_
```
Add disclosures a later reader needs: no own worktree, un-returned/accepted-without delegated pass,
"Reusing effort level", a dirty caller tree. What is missing from a review belongs in the review.

## Step 6 — Ask

Nothing found and the delegated pass returned → report clean, go to Step 8. **"Nothing found" and
"nobody looked" differ**: an incomplete delegated pass is never clean.

Otherwise `AskUserQuestion`: **fix now** or **leave for the developer**. When *every* finding is
non-blocking, also offer **defer** and **waive**, sorted by a filing bar:

- *Never cosmetic* (so filed, never waived on their own): a false claim; a check that would stay green
  if the thing it names broke; a violation of a written repo rule; stale documented defaults; anything
  touching correctness, data, security, money or concurrency.
- *Cosmetic* (recommend waive, never file): line width, a redundant wrapper, import order, a
  meaning-neutral typo/synonym, PR-body formatting.
- Unsure → it clears the bar. All-cosmetic → offer waive only (a placeholder issue is noise).

**Defer** files one follow-up issue listing only findings that clear the bar, then PATCHes the Step 5
comment (re-find it by marker; fresh shell) with `**Deferred to #N: <ids>.**` (and
`**Waived by owner: <ids>.**` for the cosmetic rest). **Waive** files nothing and PATCHes
`**Waived by owner: <ids>.**`. Waiving a finding that clears the bar is the owner's explicit call,
never a default.

Only a person can defer/waive or choose fix-vs-leave — call the tool even in a background session. A
pass that **cannot ask** (tool absent/erroring, or the invoker's brief says not to) never defers or
waives; it takes the default its invoker named — with none, *leave* — and PATCHes one line onto the
comment recording that a person was not asked. **When the answer returns, re-read the head** — if it
moved from `anchor_sha`, act on no answer and take Step 8's moved-head row.

## Step 7 — If fixing

Fork PR (`isCrossRepository`) → don't push; the comment is the deliverable. Otherwise, in the
detached worktree: confirm HEAD = `anchor_sha`, apply fixes, run the project gate (foreground; unique
log filenames; never stash), **re-read the head immediately before pushing and abort if it moved** (WIP
commit, keep the worktree, say where, still go to Step 8), then
`git push origin "HEAD:refs/heads/<headRefName>"` — a push to a branch someone else owns, so state
exactly what you're about to push. Footer per profile. Fixes this pass wrote are unreviewed code: they
are verified by `/recheck-pr`, not promoted by the pass that wrote them.

## Step 8 — Exit (every path comes through here)

With `review_labels`, set exactly one outcome (add → clear others → read back), re-deriving shell
state first:

| How it ended | Label |
|---|---|
| Delegated pass didn't complete and the person chose stop / couldn't be asked — **first row, beats all below** | the **prior** label (or none; clear `in_progress`) |
| Clean, delegated pass returned, CI green on the current head | `clean` |
| Clean, delegated pass returned, but the PR is a **draft** and the profile has `ci_skips_drafts` (CI has not run) | **no promoting label** — leave the prior one; report "reviewed, awaiting ready + CI; `/recheck-pr <n>` offers to mark it ready, wait for CI and finish it". `clean` needs CI on the ready head. Don't tell the person to `gh pr ready` first: the check comes before ready |
| Fixes pushed, delegated pass returned, CI green on pushed head | `clean` — but say fixes need `/recheck-pr` first if the profile has an independent final gate |
| Every open finding non-blocking and deferred/waived by a person, CI green | `clean` |
| Findings left for the developer; fork PR; moved head; stopped after the claim; CI red | `needs_work` (or `on_hold` if defined) |
| CI not concluded | wait (foreground), then re-apply this table; if you can't wait, `needs_work` and say why |

A promoting label is never set on a draft in a `ci_skips_drafts` repo: all-`skipped` is not green
(hygiene doc). A promoting label asserts three things: **reviewed, every blocking finding fixed (non-blocking ones
fixed/waived/deferred by a person), CI green on every check run on the head.** Read CI per the hygiene
doc. Skip labels entirely (but still clean up) when the PR isn't `open`, the invoker said not to touch
labels, or the profile has none. Then remove the worktree (unless Step 7 aborted with WIP in it) and
report: verdict, the delegated level, which checks you read, label set (or why none), anything
disclosed above.
