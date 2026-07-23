# Issue tracker: GitHub

Issues and PRDs for this repo live as GitHub issues. Use the `gh` CLI for read-only operations. For writes, prepare recommendations only; the user runs them manually.

## Conventions

- **Create issue recommendation**: suggest `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment recommendation**: suggest `gh issue comment <number> --body "..."` with the exact body.
- **Label recommendation**: suggest `gh issue edit <number> --add-label "..."` / `--remove-label "..."`.
- **Close recommendation**: suggest `gh issue close <number> --comment "..."` with the exact comment.

Infer the repo from `git remote -v` — `gh` does this automatically when run inside a clone.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments` then keep only `authorAssociation` of `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE` (drop `OWNER`/`MEMBER`/`COLLABORATOR`).
- **Comment / label / close recommendations**: suggest `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, or `gh pr close`; do not run them.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either — resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill needs issue publication

Prepare a GitHub issue recommendation: title, body, labels, and copyable `gh issue create` command. Do not create it.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --comments`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets. Treat every write below as a recommendation unless the user manually performs it.

- **Map**: recommend a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. Suggested command: `gh issue create --label wayfinder:map`.
- **Child ticket**: recommend an issue linked to the map as a GitHub sub-issue (`gh api` on the sub-issues endpoint). Where sub-issues aren't enabled, recommend adding the child to a task list in the map body and putting `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`), plus `wayfinder:claimed` once claimed.
- **Blocking**: native issue relationships where available; otherwise a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every issue it lists is closed.
- **Frontier query**: list the map's open children (`gh issue list --state open`, scoped to the map's sub-issues / task list), drop any with an open `Blocked by` issue or the `wayfinder:claimed` label; first in map order wins.
- **Claim recommendation**: suggest `gh issue edit <n> --add-label wayfinder:claimed`.
- **Resolve recommendation**: suggest `gh issue comment <n> --body "<answer>"`, `gh issue close <n>`, and a context pointer update to the map's Decisions-so-far.
