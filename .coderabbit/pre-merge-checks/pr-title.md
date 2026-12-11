---
id: pr-title
name: Conventional Commit title
mode: warning
---

Pull requests are squash-merged, so the title becomes the commit message on main.

Pass when the pull request title follows Conventional Commits: `type(optional-scope): summary`, where type is one of feat, fix, docs, style, refactor, perf, test, build, ci, chore or revert, an optional `!` marks a breaking change, and the summary starts with a lowercase letter. The whole title is at most 120 characters.

Fail when the title has no type, uses another type, or puts anything before the type, such as a ticket key in brackets.
