# GitHub & shell hygiene shared by the workflow skills

Each rule below exists because ignoring it produced a *confident wrong answer* rather than an error.

## Account, API, fresh shells

- **Pin the account first.** On a machine with several `gh auth` accounts the *active* token may not
  see the repo; both REST (`404`) and GraphQL ("could not resolve") then read as "wrong PR number".
  ```bash
  gh auth status
  export GH_TOKEN=$(gh auth token --user <account>)
  gh api "repos/$REPO/pulls/<n>" --jq .number     # must print the number, not 404
  ```
- **Prefer `gh api` (REST) over `gh pr view/edit/diff/comment`.** The porcelain goes through GraphQL,
  which can fail outright or silently do nothing (notably `gh pr edit` for labels/body). REST answers
  in lowercase (`open`, `success`) — compare case-insensitively.
- **Every Bash call is a fresh shell.** No variable or function survives: not `GH_TOKEN`, `REPO`,
  `anchor_sha`, worktree paths, or a helper function. Re-export / re-define in each call that needs
  them. Values that must outlive a call (anchor SHA, prior label, level) you carry in your own head.
- **Pass `-F body=@file`** for comment bodies, with a scratch filename unique to this run (`/tmp` and
  the stash are shared with every concurrent session).
- **Comments list oldest-first**: the newest match of a marker is `| last`, not the first.
  Under `--paginate`, `[...] | last` picks per page — unwrap and `| tail -1` instead.

## Anchor, then isolate

- **Read the head SHA before fetching** (`anchor_sha`), fetch `refs/pull/<n>/head`, `git cat-file -e`
  it, then review a **detached worktree at that SHA**. The marker you post must name the tree you
  read; never re-read the head to stamp it.
  ```bash
  main_root="$(git worktree list --porcelain | sed -n '1s/^worktree //p')"   # the MAIN tree, not --show-toplevel
  wt="$main_root/.claude/worktrees/<skill>-<n>"
  git worktree add --detach "$wt" "$anchor_sha" && git -C "$wt" rev-parse HEAD   # must equal anchor_sha
  ```
  If `$wt` already exists, inspect (`git status --porcelain --ignored`, `git log -1`) — never
  force-remove blind; a WIP commit there may be the only copy of someone's fixes.
- **Never review or build in the shared checkout.** Other sessions move it under you.
- **Re-assert after anything delegated returns** (`/code-review`, a subagent, another skill):
  `git rev-parse HEAD` must still equal `anchor_sha`; if not, `git checkout <sha>` (by SHA, never by
  branch name) and re-read anything you looked at since.
- **Remove the worktree on every exit path** (`cd "$main_root"; git worktree remove "$wt"`), except
  when it holds your only copy of unpushed fixes — then keep it and say where.
- **Never `git stash`** (shared stack across worktrees). Use a WIP commit.
- **Commit before anything can mutate the tree** — a mutation proof, a delegated review, a rebase.

## Reading CI

- Read **every** check run on the head, **paginated** (`gh api repos/$REPO/commits/$sha/check-runs
  --paginate --jq '.check_runs[] | "\(.conclusion) (\(.status)) \(.name)"'`). Filtering to one named
  aggregator hides a red sibling; not paginating drops runs past 30.
- Green = every run `completed` with `success`/`skipped`/`neutral`. Any other conclusion is red,
  *whichever check and however unrelated it looks*. `queued`/`in_progress` = not concluded.
- **Empty is not green.** It means not-yet-reported, a base the workflows don't run on, a merge
  conflict (GitHub cannot build the merge ref, so CI never starts), or a disabled workflow. Check
  `.base.ref` against the workflows' branch filters, then `mergeable` (it is `null` on the first read
  after a push — ask again), and report the bound honestly rather than naming a guessed cause.
- **A draft in a repo whose CI skips drafts (`ci_skips_drafts`) has no CI.** Every job `skipped`, or only an
  aggregate check that passes on a draft, is **not green** — it says nothing was validated. Judge CI only on a
  non-draft head, and require that the checks the change should trigger actually ran (`success`), not just
  that none failed. Mark the PR ready first (`gh pr ready <n>`; `gh pr ready <n> --undo` converts it back).
- Read CI on the **current** head, not `anchor_sha`, when deciding a promoting verdict after pushing
  fixes — the anchor predates them.
- `mergeable`/`mergeStateStatus` mean "no conflicts", never "CI passed". A label is not evidence.

## Waiting

**Every wait is a foreground wait.** Block until the answer arrives and continue in the same turn —
never `Monitor`, never `run_in_background`, never a turn that ends "I'll check when it finishes".
(The harness recommends backgrounding; dispatched agents that did so left finished work unreviewed.)
```bash
# Pass timeout: 600000 on this Bash call — the default 120000 ms kills it at two minutes.
deadline=$(( $(date +%s) + 540 ))            # below the ceiling so the bound can report
until <condition>; do
  [ "$(date +%s)" -ge "$deadline" ] && { echo "NOT REPORTED"; break; }
  sleep 15
done
```
### Marking a draft ready, then waiting for its CI (one procedure; `/work-issue` and `/recheck-pr` both use it)

1. **The head must be the commit you reviewed.** Re-read `head.sha` and require it to equal the SHA you
   pushed or checked. Never `git push && gh pr ready` back to back: the two events race, and the ready run
   can test the old head. Also require `mergeable: true` (`null` = still computing, so read again). A
   conflicted PR gets no merge ref, so its CI cannot run, and merging the base in is a push, which is free
   only while the PR is a draft. **And let the draft's own runs finish first:** every check run already on
   the head `completed`. A run still in flight from the last draft push would otherwise land after the ready
   and be read as a post-ready result. Wait for it as every wait here is waited, in one bounded foreground
   `Bash` call (`timeout: 600000`). If runs are still going at the bound, leave the PR a draft and report it:
   ```bash
   deadline=$(( $(date +%s) + 540 ))
   until [ "$(gh api "repos/$REPO/commits/<sha>/check-runs?filter=all" --paginate \
             --jq '.check_runs[] | select(.status != "completed") | .id' | grep -c .)" = 0 ]; do
     [ "$(date +%s)" -ge "$deadline" ] && { echo "DRAFT RUNS STILL GOING"; break; }; sleep 15
   done
   ```
2. **`gh pr ready <n>`, then confirm with REST:** `gh api "repos/$REPO/pulls/<n>" --jq .draft` must print
   `false`. REST has no draft-to-ready endpoint (`PATCH /pulls/<n>` takes no `draft` field), so this one call
   is the GraphQL porcelain's. Confirm it rather than trusting it. The same applies to `gh pr ready <n> --undo`,
   whose REST read must then print `true`.
3. **Choose `ready_at`, and print it** (the next Bash call is a fresh shell).
   - **`ci_skips_drafts: false`** (CI runs on drafts), or a PR with no ready event: `ready_at=""`. Every run on
     the head is a real result, so every run counts as current. This is a choice, not a failed read.
   - **`ci_skips_drafts: true`, after a ready you just performed:** take it from the PR's event log, not your
     clock. Count the `ready_for_review` events **before** `gh pr ready` (step 2), then re-read every few seconds,
     for up to a minute, until the count has gone up, and take the newest. That rejects both an empty read (the
     log lags the mutation, and a failed call prints nothing) and a stale one left by an earlier ready/undo
     cycle. If the count never rises, stop and report it.
   - **`ci_skips_drafts: true`, a PR someone else readied:** the newest event's time.
   ```bash
   tmp=$(mktemp)
   gh api "repos/$REPO/issues/<n>/events" --paginate --jq '.[] | select(.event == "ready_for_review") | .created_at' > "$tmp"
   grep -c . "$tmp"; tail -1 "$tmp"; rm -f "$tmp"      # count, newest
   ```
4. **Wait in the foreground** (`timeout: 600000`) with the loop below. A run is *current* when it started at or
   after `ready_at`. The loop **ignores runs from before the ready that ended `skipped` or `cancelled`** (the
   draft's no-ops, plus runs a concurrency group cancelled), and **any `cancelled` run that a later run of the
   same check superseded** (same app and job name, and the same workflow when that is known; a re-run
   attempt's earlier suite may be unknown, and then app and name decide), whatever `ready_at` is. It never takes a skip as a verdict.
   **Every other run counts individually**, with no grouping, so a red run is never hidden behind a newer one
   of the same name. It concludes when:
   - every counted run has completed;
   - at least one current run actually ran (not `skipped`; all-skipped validated nothing);
   - for **three consecutive polls**, about 30 seconds, *every* run was already complete and the set of runs
     did not change. Jobs gated by `needs:` register only after their upstream finishes, so the quiet is
     measured from completion, not while runs are still going;
   - if the profile names key checks (`ci_checks`), each has a current run that is not `skipped`. Pass only
     the key checks that run **on this PR's base** (read `.base.ref` against the workflows' branch filters).
     An aggregate check created only for some bases is no key on the others, or the wait can never end. **When
     unsure whether a key runs on this base, leave it out:** a missing key only weakens the verdict to the settle
     window, which you report, while a wrong key stalls the wait until its bound.

   Without key checks, a late-registering job can still slip past the settle window. Name the repo's aggregate
   check there whenever it has one, and say in your report whether the verdict rested on key checks or on the
   settle window alone.
   ```bash
   # fresh shell: export GH_TOKEN; set REPO, sha, ready_at (step 3, or "" by choice), keys ("" or "A|B", this base's)
   deadline=$(( $(date +%s) + 540 )); prev=""; same=0
   while :; do
     raw=$(gh api "repos/$REPO/commits/$sha/check-runs?filter=all" --paginate \
       --jq '.check_runs[] | ((.started_at // "") >= "'"$ready_at"'") as $cur
         | select($cur or ((.conclusion // "") | IN("skipped", "cancelled") | not))
         | "\(if $cur then "cur" else "old" end) \(.id) \(.status) \(.conclusion) \(.check_suite.id)|\(.app.slug) \(.name)"' | sort -k2,2n)
     wf=""                                   # suite -> workflow map, fetched only when a cancel needs it
     if printf '%s\n' "$raw" | awk '$4 == "cancelled"' | grep -q .; then
       wf=$(gh api "repos/$REPO/actions/runs?head_sha=$sha&per_page=100" --paginate \
         --jq '.workflow_runs[] | "\(.check_suite_id) \(.workflow_id)"') \
         || echo "WARN: no workflow map (actions:read?); a cancel is superseded only by a later same-name run" >&2
     fi
     runs=$(printf '%s\n' "$raw" | awk 'NR == FNR { if (NF) w[$1] = $2; next } NF {
           split($5, s, "|"); name = substr($0, length($1 " " $2 " " $3 " " $4 " " $5 " ") + 1)
           l[++n] = $1 " " $2 " " $3 " " $4 " " name; c[n] = $4; app[n] = s[2]; nm[n] = name
           wfid[n] = (s[1] in w) ? w[s[1]] : "" }
         END { for (i = 1; i <= n; i++) { drop = 0
                 if (c[i] == "cancelled") for (j = i + 1; j <= n; j++)
                   if (app[j] == app[i] && nm[j] == nm[i] && (wfid[i] == "" || wfid[j] == "" || wfid[j] == wfid[i])) drop = 1
                 if (!drop) print l[i] } }' <(printf '%s\n' "$wf") -)
     all_n=$(printf '%s\n' "$runs" | grep -c .)
     done_n=$(printf '%s\n' "$runs" | awk '$3 == "completed"' | grep -c .)
     ran_n=$(printf '%s\n' "$runs" | awk '$1 == "cur" && $3 == "completed" && $4 != "skipped"' | grep -c .)
     fp="$done_n:$(printf '%s\n' "$runs" | awk '{ printf "%s,", $2 }')"
     key_n=$(printf '%s\n' "$runs" | awk -v ks="$keys" 'BEGIN { n = split(ks, k, "|") }
       $1 == "cur" && $3 == "completed" && $4 != "skipped" { name = substr($0, length($1 " " $2 " " $3 " " $4 " ") + 1)
         for (i = 1; i <= n; i++) if (name == k[i]) seen[name] = 1 } END { c = 0; for (x in seen) c++; print c }')
     need_n=$(printf '%s\n' "$keys" | tr '|' '\n' | grep -c .)
     if [ "$done_n" = "$all_n" ] && [ "$fp" = "$prev" ]; then same=$((same + 1)); else same=0; fi; prev=$fp
     if [ "$done_n" = "$all_n" ] && [ "$ran_n" -gt 0 ] && [ "$same" -ge 2 ] && [ "$key_n" = "$need_n" ]; then
       echo "CONCLUDED:"; printf '%s\n' "$runs"; break; fi
     if [ "$(date +%s)" -ge "$deadline" ]; then echo "NOT REPORTED after 9m"; printf '%s\n' "$runs"; break; fi
     sleep 15
   done
   ```
   Then: any counted run with a conclusion other than `success`/`skipped`/`neutral` is **red**, whichever check it
   is, including a pre-ready run from another trigger on this SHA. A failed run that a later re-run replaced
   still reads red here. That errs safe, so say so if you believe it is superseded rather than calling it green.
5. **`NOT REPORTED` → re-read `mergeable` before calling it slow.** An empty or a non-empty rollup says nothing
   either way about a conflict here, since the draft may or may not have left runs. `false` → the PR conflicted
   after step 1: `gh pr ready <n> --undo`, confirm `.draft` is `true`, and say so. Otherwise name what is still
   running. A key check, or a check you expected, that is missing from the printed list may have only an old
   skipped run, which the loop hides: list them with `gh api "repos/$REPO/commits/$sha/check-runs?filter=all"
   --paginate --jq '.check_runs[] | "\(.started_at) \(.conclusion) \(.name)"'`. Its workflow may not re-run on
   `ready_for_review`, and then only a push starts it. Then say what will finish the job.
6. **Before acting on a verdict, re-read the head.** The wait polls a fixed SHA. If the PR's head has moved
   meanwhile, the verdict is about a commit that is no longer the PR. Set nothing, and say the new head needs
   its own check.

Copy this loop with `Read` from this file. Never take it from an expanded skill prompt: the skill loader can
rewrite dollar-digit tokens with the invoking skill's arguments, and the `awk` above uses them.

Run the gate (`make check` etc.) in the foreground too, and read its output directly — a pipe to
`tail`/`head` reports *their* exit status, and `echo "EXIT=$?"` after a compound command is always 0.
Redirect to a uniquely named log and read it. Commit **and push** before starting a long gate so a
parked or dead session loses nothing.

## Delegated work that does not return

A delegated pass that never returns is **unfinished — never "clean"**, and never a licence to review
it yourself and present that as the delegated result. Say it did not return, and put the choice
(re-run / accept without it / stop) to a person.
