# Issue tracker: GitLab

Issues and PRDs for this repo live as GitLab issues. Use the [`glab`](https://gitlab.com/gitlab-org/cli) CLI for read-only operations. For writes, prepare recommendations only; the user runs them manually.

## Conventions

- **Create issue recommendation**: suggest `glab issue create --title "..." --description "..."`. Use a heredoc for multi-line descriptions.
- **Read an issue**: `glab issue view <number> --comments`. Use `-F json` for machine-readable output.
- **List issues**: `glab issue list -F json` with appropriate `--label` filters.
- **Comment recommendation**: suggest `glab issue note <number> --message "..."` with the exact body. GitLab calls comments "notes".
- **Label recommendation**: suggest `glab issue update <number> --label "..."` / `--unlabel "..."`.
- **Close recommendation**: suggest `glab issue close <number>`. Since `glab issue close` does not accept a closing comment, suggest posting the explanation first with `glab issue note <number> --message "..."`, then closing.
- **Merge requests**: GitLab calls PRs "merge requests". Use read-only `glab mr view` / `glab mr diff`; suggest `glab mr create`, `glab mr note`, etc. only as manual commands.

Infer the repo from `git remote -v` — `glab` does this automatically when run inside a clone.

## Merge requests as a triage surface

**MRs as a request surface: no.** _(Set to `yes` if this repo treats external merge requests as feature requests; `/triage` reads this flag.)_

When set to `yes`, MRs run through the same labels and states as issues, using the `glab mr` equivalents:

- **Read an MR**: `glab mr view <number> --comments` and `glab mr diff <number>` for the diff.
- **List external MRs for triage**: `glab mr list -F json`, then keep only MRs whose author is not a project member/owner (a contributor's MR, not a maintainer's in-flight work).
- **Comment / label / close recommendations**: suggest `glab mr note`, `glab mr update --label`/`--unlabel`, or `glab mr close`; do not run them.

Unlike GitHub, GitLab numbers issues and MRs separately, so `#42` is unambiguous once you know which surface the maintainer means.

## When a skill needs issue publication

Prepare a GitLab issue recommendation: title, description, labels, and copyable `glab issue create` command. Do not create it.

## When a skill says "fetch the relevant ticket"

Run `glab issue view <number> --comments`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets. Treat every write below as a recommendation unless the user manually performs it.

- **Map**: recommend a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. Suggested command: `glab issue create --label wayfinder:map`. (On GitLab tiers with native epics, an epic may hold the map instead; a labelled issue works everywhere.)
- **Child ticket**: recommend an issue carrying `Part of #<map>` at the top of its description and labels `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`), plus `wayfinder:claimed` once claimed.
- **Blocking**: GitLab's native `/blocked_by #<n>` quick action (or a `Blocked by: #<n>, #<n>` line in the description as fallback). A ticket is unblocked when every issue it lists is closed.
- **Frontier query**: `glab issue list -F json` scoped to the map's children, drop any with an open blocker or the `wayfinder:claimed` label; first in map order wins.
- **Claim recommendation**: suggest `glab issue update <n> --label wayfinder:claimed`.
- **Resolve recommendation**: suggest `glab issue note <n> --message "<answer>"`, `glab issue close <n>`, and a context pointer update to the map's Decisions-so-far.
