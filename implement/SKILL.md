---
name: implement(实现功能·手动)
description: 基于spec或ticket实现功能，内部先驱动tdd做红绿循环，完成后跑code-review审查，最后提交。Implement work from spec or tickets.
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

Commit your work to the current branch.
