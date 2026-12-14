# Project profile — how these skills adapt to a repo

The skills in this set (`review-pr`, `recheck-pr`, `work-issue`, `work-backlog`, `run-umbrella`,
`file-umbrella`, `review-queue`, `status-board`) carry **no project knowledge of their own**. Each
begins by resolving a *profile* for the repo it is standing in. Resolve it once per run, say the
result in two or three lines, and carry it in your head (shell state does not survive between Bash
calls — re-derive what a command needs).

## Resolution order (first hit wins, per field)

1. `.claude/workflow-profile.md` in the repo — optional, freeform markdown, any of the fields below.
2. The repo's own instructions: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE*`,
   `docs/adr/`, and every `.claude/rules/*.md`.
3. Inference: `git remote get-url origin`, `gh repo view`, `Makefile` / `package.json` scripts /
   `pyproject.toml` / `Cargo.toml` / `go.mod`, `.github/workflows/*`.
4. Ask — only for a field whose wrong guess is costly (which repo, which account, whether labels may
   be touched). Otherwise pick the conventional default and state it.

## Fields

| Field | Default if unspecified |
|---|---|
| `repo` | `owner/name` from `origin` |
| `gh_account` | the active `gh auth` account, *verified* to see the repo (see github-hygiene.md) |
| `default_branch` | `gh api repos/$REPO --jq .default_branch` |
| `gate` | the repo's documented pre-PR check (`make check`, `npm test && npm run lint`, `cargo test`, …); if none is documented, the CI workflow's commands |
| `branch_naming` | what recent merged branches look like (`git branch -r`, `gh pr list --state merged`) |
| `pr_title_format` | what recent merged PR titles look like |
| `commit_footer` | none, unless the harness/CLAUDE.md supplies attribution lines |
| `issue_tracker` | GitHub Issues via `gh`; honour any docs the repo has on issue fields/types/areas |
| `review_labels` | **none** — no label is touched unless the profile lists them (see below) |
| `ci_checks` | every check run on the head commit (see github-hygiene.md → "Reading CI"). Optionally name key checks, e.g. the repo's aggregate check, that must have really run after `gh pr ready`, as check-run (job) names joined by a bar. Write the bar plain in the profile; the backslash in this table is Markdown escaping only. Without them the post-ready wait can only settle on what has registered so far |
| `ci_skips_drafts` | inferred: **true** when a workflow's `pull_request` `types` include `ready_for_review` or its jobs test `github.event.pull_request.draft`, or `CLAUDE.md`/docs say CI skips drafts; otherwise **false** (CI runs on drafts too). It decides where review happens: see "PR lifecycle" below |
| `no_go` | things these skills must never do here. Always includes: push to the default branch, force-push, merge a PR unless asked, mutate live infrastructure |
| `rules_dir` | `.claude/rules/` — each rule file's `paths:` globs decide when it applies |

### PR lifecycle — the same everywhere, cheaper where CI skips drafts

Every PR these skills open is a **draft** (`gh pr create --draft`). A draft is the review stage: review it, fix
it, and only then `gh pr ready <n>`. Pushing to a PR re-runs its CI, so the rule is **one batched push per
round, and review before ready — never ready first and review after.**

- `ci_skips_drafts: true`: a draft costs no CI. Review (`/review-pr`, `/recheck-pr`) and fix on the draft, mark
  it ready once, wait for CI once, and push after that only for what CI found. A clean `/recheck-pr` on a draft
  offers to do the ready-and-wait step itself, in that order (its Step 8). `/work-issue` does it as its last step. A draft has **no CI result**:
  see github-hygiene.md → "Reading CI". Never mark ready just to see the checks.
- `ci_skips_drafts: false`: CI runs on the draft anyway. Still review before ready and still batch pushes; the
draft state only signals that the PR is not yet offered for merge.

### `review_labels` (optional)

If the repo tracks review state with labels, list them as the roles these skills use:

```
review_labels:
  in_progress: "review: in progress"   # claimed while a pass runs; doubles as a soft lock
  needs_work:  "review: needs work"
  clean:       "review: clean"
  on_hold:     "review: on hold"       # optional
```

Roles are mutually exclusive: **add the new label first, then clear the others, then read the labels
back.** Never clear first — a failed add would leave the PR with no state at all. With no
`review_labels`, skip every label step silently and report the verdict in the comment and in the
report instead.

## Reading the repo's rules for a change

`CLAUDE.md`/`AGENTS.md` load automatically; `.claude/rules/*.md` files load only when a *matching file
is read*, and `gh pr diff` reads no file. So for any review or implementation:

```bash
for f in .claude/rules/*.md; do echo "== $f"; sed -n '/^paths:/,/^---$/p' "$f"; done
```

Match the globs against the changed files (broadly — a near-fit loads the rule) and **read those rules
before judging or editing anything**. Build the project-standards checklist *from them*, not from
memory of some other repo.

## Template `.claude/workflow-profile.md`

```markdown
# Workflow profile
repo: acme/widgets
gh_account: my-work-account
gate: make check
branch_naming: <area>/<issue>-<desc>
pr_title_format: "<Area>: <what changed> (#<issue>)"
no_go: never merge; never touch deploy/ by hand
review_labels: (omit unless the repo uses them)
Extra review lenses: money paths need a second look; every new route needs an auth test.
```
