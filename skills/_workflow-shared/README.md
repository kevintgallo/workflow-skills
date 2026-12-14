# Generalized workflow skills

Personal, project-agnostic workflow skills. Names are chosen so they
never collide with a repo's own `.claude/skills/*` (and review markers differ too: these write/read
`<!-- review-pr:sha=… -->`, not `<!-- pr-review:sha=… -->`).

| Skill | Core value |
|---|---|
| `/review-pr` | delegated correctness + spec/security/claims/test-honesty lenses + repo-rules checklist; SHA-anchored, worktree-isolated; one marker comment; fix/leave/defer/waive; CI read right |
| `/recheck-pr` | verify each prior finding at the current head, scan only the increment, carry forward earlier findings |
| `/work-issue` | evaluate first (done/stale/dup/blocked), close with evidence or write up the decision, else isolate→implement→push→gate→PR→review |
| `/work-backlog` | select not order; verify premises; amend visibly; enumerate write surface; cross-item patterns → umbrella |
| `/file-umbrella` | front gate, shape test, one issue per PR-sized child, closing condition |
| `/run-umbrella` | coordinator never implements; collisions; briefs w/ citations; review→recheck loop; checkpoints |
| `/review-queue` | capped parallel review workers; ask immediately on findings; merge only verified heads |
| `/status-board` | verified/judgment/inherited board, republished in place |

Project specifics live in the repo: CLAUDE.md/AGENTS.md, `.claude/rules/*.md`, and an optional
`.claude/workflow-profile.md` (template in `profile.md`). Shared mechanics: `github-hygiene.md`.
