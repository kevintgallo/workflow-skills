---
name: recheck-pr
description: Follow-up to /review-pr — find the PR's last review marker, verify each flagged finding was actually fixed in the commits pushed since, scan only that increment for new or fix-introduced issues, post a status table, and update the review label. Use for "check the review issues were fixed", "verify PR number addressed the feedback", "re-check the review", or once fixes land after /review-pr.
---

# Recheck a PR — verify prior findings, catch new ones

**Usage:** `/recheck-pr <PR#> [--no-ready]`. `--no-ready` declines Step 8's offer to mark a clean draft ready:
pass it whenever the caller marks the PR ready itself (`/work-issue`, and `/run-umbrella` on a worker's PR). Read `../_workflow-shared/profile.md` and
`github-hygiene.md` first (account, REST, fresh shells, CI reading, foreground waits) — binding here.

A reviewer that fixes things leaves *new, unreviewed code*; across two burn-downs the final fix push
was never looked at in over half the PRs. This pass is the cheap way to look at it: it verifies
findings and scans the increment, it does not re-review the whole PR.

## Step 1 — Find the baseline

Require a PR number. Pin the account. Read the PR (state, `head.sha`, labels, `isCrossRepository`) and
the marker comments:

```bash
gh api "repos/$REPO/issues/<n>/comments" --paginate \
  --jq '.[] | select(.body | contains("<!-- review-pr:sha=")) | {id, created_at, sha: (.body|capture("sha=(?<s>[0-9a-f]{40})").s)}'
```

Comments come oldest-first: **the newest marker is the last**. No marker → stop; run `/review-pr`
first. Markers come from both `/review-pr` (findings under its two headers) and this skill (verdicts
in a `## Review Follow-up` table).

**The newest marker is the diff baseline, not the whole record of what's outstanding.** A full review
between two checks starts its list from scratch. So read **every earlier** marker comment too and
carry forward each finding that no later one shows as ✅ Fixed, ⏭ Deferred or ⏭ Waived.

If the PR carries the profile's `in_progress` label, stop and ask (a live pass will land a newer
marker). This pass sets no lock of its own; what protects its one destructive step is the head re-check
before any push.

## Step 2 — Did anything change?

`current_sha` = head now. Equal to the marker SHA → report "nothing pushed since the review" and stop,
changing no label. **Exceptions before stopping:** (a) the baseline records that the delegated
`/code-review` did not complete with no later correction or acceptance — an un-returned pass always
arrives here with equal SHAs, so put `/review-pr`'s three-way ask (re-run / accept / stop) now;
(b) a deferral or waiver was recorded after the marker and every carried open finding is non-blocking
(an untagged finding counts as blocking) — then go on to the status report so the label can move;
(c) the PR is clean at this head and only the ready-and-CI half is left — next paragraph.

**Case (c), checked only after (a).** All of these must hold, or change nothing and say which failed:
- (a) ran and found nothing outstanding;
- every finding Step 3 would carry, including those carried forward from earlier markers that a later full
  review never mentions, is ✅ Fixed, or ⏭ Deferred / ⏭ Waived **by a person** (never a default a pass took
  because it could not ask). A label carries no SHA, so this proof is the marker's verdict, never a label;
- the PR is `open`, and the invoker didn't say to leave labels alone.

Then:
- **A draft in a `ci_skips_drafts` repo:** go to Step 8 (offer to mark it ready).
- **Otherwise** (a ready PR, or a draft in a repo whose CI runs on drafts): judge CI on `current_sha` with the
  hygiene doc's wait loop and reading rules. Choose `ready_at` per that doc's step 3. In a `ci_skips_drafts`
  repo use the PR's newest `ready_for_review` time, so a draft's leftover no-op runs never pass for the ready
  run's result. Otherwise, or with no ready event, use `""`, and every run on the head counts. Then re-read the
  head, and if it has moved, set nothing and say so (step 6 there).
  - **Green:** with `review_labels`, set `clean` and read the labels back.
  - **Red:** with `review_labels`, set `needs_work`. Either way name the failing check, because a ready PR left
    looking clean beside a red run reads as mergeable. In a `ci_skips_drafts` repo the fix round starts with
    `gh pr ready <n> --undo` (confirm `.draft == true`), then one batched push, then `/recheck-pr`.
  - **Not concluded:** change nothing and say so.

  After a green or red verdict, post a short record comment headed
  `<!-- recheck-pr:ci=<sha> verdict=<green|red> -->` (not a review marker: Step 1 and Step 3 never read it). It
  names the checks read and whether key checks or only the settle window backed the verdict, so the label has a
  record behind it. Skip it when one with the same SHA and verdict already exists, because re-runs on an
  unchanged head must not stack copies.

This is how a PR marked ready after a clean check, or left ready by Step 8's timeout, gets finished.

Otherwise review the **increment**, in a detached worktree at `current_sha` (hygiene doc), with the
profile's rules matched against files changed in the increment:

- Author commits: `git log --no-merges <marker_sha>..<current_sha>` and their diffs.
- Merges of the base into the branch: `git diff --remerge-diff` per merge commit — a plain three-dot
  diff against the base hides what a conflict resolution changed.
- If the branch was force-pushed and the marker SHA is no longer an ancestor, say so and fall back to
  `merge-base` against the base, flagging that the increment can't be isolated.

## Step 3 — The outstanding set

Union of: findings under `## General Code Review` / `## Standards Review`, rows in any `## Review
Follow-up` table that are ❌ or ❓, and those carried forward in Step 1. Drop ✅. **Keep ⏭ Deferred (with
its issue) and ⏭ Waived as they are** — never re-verify, re-ask, or re-file them.

**A review that never happened is not zero findings.** If `## General Code Review` records that the
delegated pass did not complete and no later comment says it returned (scan *unfiltered* comments
created after the marker — a correction carries no marker) or that a person accepted, set
`outstanding_review=yes`: ask `/review-pr`'s three options; a pass that cannot ask stops and promotes
nothing.

## Step 4 — Verify each finding

Read the **current** file, not just the increment (the fix may sit on a different line). Verdict:
✅ Fixed (the described failure no longer applies) · ❌ Still open (unchanged, or changed without
addressing the failure scenario) · ❓ Unclear (say what's ambiguous; counts as blocking unless
non-blocking either way).

## Step 5 — Scan the increment

Apply `/review-pr`'s lenses **yourself**, scoped to the increment only: correctness, spec match,
security, quality bar, false claims, test honesty (re-run a mutation proof if tests were added), and
the standards checklist gated on trigger files. **Do not delegate to `/code-review`** — it can't be
scoped to an increment and would re-review everything. Look hard for regressions the fix itself
introduced, and for a test that now passes for the wrong reason.

## Step 6 — Report, ask, act

Compose `## Review Follow-up` (every finding, verdict, one-line note — the next check reads this
table) and, if any, `## New Issues Found`. Tag every still-open finding `blocking`/`non-blocking`.

Nothing open at all → skip to Step 7. Otherwise `AskUserQuestion` with `/review-pr` Step 6's rules
unchanged (when to ask, what "cannot ask" means, the filing bar, defer/waive only when everything open
is non-blocking, re-read the head when the answer returns): **add new issues to the feedback** (then
fix-now or leave), or leave them out; **defer** / **waive** as there. A pass that cannot ask still
**posts** new issues (fold them under the two headers) and fixes nothing — silently dropping them means
the next check can't see them. Record any unasked default in the comment. Fixes follow `/review-pr`
Step 7 verbatim, with `current_sha` as the SHA that must still match before pushing.

## Step 7 — Post and set the label

Plain comment headed by `<!-- review-pr:sha=<current_sha> -->` / `_Reviewed at <short sha>_` (not the
re-read head; not when the pass stopped on `outstanding_review=yes` — it verified nothing). Then, if
the profile has `review_labels`: every outstanding finding ✅/deferred/waived-by-a-person **and**
delegated review accounted for **and** CI green on every check of the *current* head → `clean`;
anything else open → `needs_work`; stopped without concluding → leave the prior label. On a **draft** in a
`ci_skips_drafts` repo there is no CI to be green: set no promoting label, report "verified, awaiting ready + CI", and go to
Step 8, which offers to do that (unless the pass stopped without concluding). Skip when the PR isn't `open` or labels are off-limits. Remove the worktree. Report verdict,
table, label set.

## Step 8 — Offer to mark a clean draft ready, wait for CI, finish it

The order on a draft is *check → `gh pr ready` once → wait for CI once → `clean`*. Left to the caller, the middle
of that gets skipped or reversed: an agent recommended `gh pr ready` *before* the last check, and that check then
found 8 more issues. Every later fix push would have re-run the whole CI on a commit nobody had verified. So
this step owns the order.

**Offer it only when all hold**, otherwise skip it silently:
- the repo has `ci_skips_drafts` and the PR is an `open` **draft**;
- this pass's verdict is clean at `current_sha`: every finding ✅ Fixed / ⏭ Deferred / ⏭ Waived by a person,
  nothing new open, and the delegated review accounted for. That is Step 7's draft case, or Step 2's case (c);
- **this pass pushed nothing.** Fixes it wrote are unverified, so say one more `/recheck-pr` checks them and
  then offers this step;
- `--no-ready` wasn't passed (Usage).

**Ask, never assume:** `AskUserQuestion`, *"Mark #<n> ready? This starts CI once, waits for it here, and marks it
clean if it is green."*, with the options **mark ready** and **leave it a draft**. Put in the question how far
the branch is behind its base (`gh api "repos/$REPO/compare/<base>...<current_sha>" --jq .behind_by`). This
step refuses a conflict but doesn't require the branch to be up to date, and merging the base is a push, which
is free only while the PR is a draft. **A pass that cannot ask never flips a draft**, and no invoker's default
answers this question. A wrong yes spends the CI.

**On yes, in this turn.** Each step is a fresh shell (re-export the token, re-set `REPO`). Follow the hygiene
doc's "Marking a draft ready, then waiting for its CI", with the SHA = `current_sha`:
1. Re-read the PR. If the head isn't `current_sha`, it's no longer an `open` draft, it carries the profile's
   `in_progress` label (a pass started meanwhile), or it is conflicted, leave it a draft, do nothing else, and say
   which. Wait for the draft's own runs to finish, bounded as the hygiene doc's step 1 says.
2. Count the `ready_for_review` events, run `gh pr ready`, confirm `.draft == false` over REST, then take
   `ready_at` per the hygiene doc's step 3. The count must rise, so an empty read or a stale one from an
   earlier ready/undo cycle is never used. Re-read for up to a minute, and stop and report if it doesn't.
3. Run the wait loop, copied with `Read` from the hygiene doc.
4. Re-read the head first. If it is no longer `current_sha`, set nothing and say the new head needs its own
   `/recheck-pr`. **Green:** with `review_labels` set `clean` and read the labels back. **Red:** with
   `review_labels`, `needs_work`; name the failing check. Either way, post the short record comment Step 2 (c)
   describes. A fix round now starts with
   `gh pr ready <n> --undo` (confirm `.draft == true`), then one batched push, then `/recheck-pr`.
   **`NOT REPORTED`:** re-read `mergeable`. `false` → `--undo`, confirm it, and say it conflicted. Otherwise the
   PR is left **ready** without `clean`, and one more `/recheck-pr <n>` finishes it through Step 2's case (c).

Report the outcome in one line: clean, red on which check, not concluded, or left a draft and why.
