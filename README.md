# workflow-skills

Project-agnostic workflow skills for Claude Code: `review-pr`, `recheck-pr`, `work-issue`,
`work-backlog`, `file-umbrella`, `run-umbrella`, `review-queue`, `status-board`.
See `skills/_workflow-shared/README.md` for what each keeps and `profile.md` for per-repo config.

## Install (every machine, any OS)

Prereqs: `git`, `gh` (logged in), `jq`. On Windows, Git for Windows (Claude Code's Bash runs through
Git Bash) — `winget install Git.Git GitHub.cli jqlang.jq` — plus `git config --global core.longpaths true`.

```
/plugin marketplace add kevintgallo/workflow-skills
/plugin install workflow-skills@kgallo-workflow
```
PRs are opened as drafts and reviewed before `gh pr ready`; in repos whose CI skips drafts this means a PR
costs one CI run, not one per fix (profile field `ci_skips_drafts`, see `skills/_workflow-shared/profile.md`).
In such a repo, a clean `/recheck-pr` on a draft asks whether to mark it ready, then waits for CI and finishes it,
so the check comes before ready when you go through it. There is no offer when the pass can't ask, when it
pushed fixes itself (those need another check first), or with `--no-ready`. Nothing stops a plain `gh pr ready`.

Skills appear namespaced, e.g. `/workflow-skills:review-pr`. Update on each machine with
`/plugin marketplace update kgallo-workflow`.

If you previously copied these into `~/.claude/skills/`, delete those copies once the plugin is
installed, or you will have two of each.
