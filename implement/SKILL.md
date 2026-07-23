---
name: implement
description: "Implement a piece of work based on a PRD or set of issues."
disable-model-invocation: true
---

Implement the work described by the user in the PRD or issues.

## Process

1. Read the PRD / issue and relevant repo guidance. State assumptions, scope, files likely to change, and a verification plan.
2. If the user has not already approved repo edits in the current turn, stop and ask for approval before modifying source, tests, docs, or config.
3. Use `/tdd` where possible, at pre-agreed seams. Work in small vertical slices.
4. Run typechecking regularly, single test files regularly, and the smallest useful broader check at the end. Do not run expensive full-suite checks unless they are appropriate for the repo and user request.
5. Once done, use `/code-review` to review the work.
6. Report changed files, important diff summary, verification commands and results, remaining risks, and any manual follow-up.

Do not stage, commit, tag, push, open a PR, publish an issue, or mutate remote state. Instead, provide suggested manual commands and suggested text, such as a commit message or PR body, for the user to run themselves.
