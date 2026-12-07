# Visual-QA screenshots go to a gitignored .shots/ directory inside the worktree

_Recorded 20261109-085706 by the NIGHTSHIFT planner._

## Context
T-0033 was blocked on both attempts. ns-screenshot writes to /tmp/shots by default, and the guard refuses to Read files outside /work, so workers could not look at the screenshots that G1 requires. T-0034 to T-0037 would have been blocked the same way.

## Decision
T-0041 adds `/.shots/` to .gitignore. Every audit task passes the explicit output path that ns-screenshot already supports (`.shots/<name>.png`) and reads the PNGs from there. This stays within the guard's stated rule (Read inside /work). It does not bypass the guard. If the guard also refuses PNGs inside /work, the worker reports blocked and does not try any other path. T-0033 is superseded by T-0042, which has the same scope. continue_from is not used because T-0033 produced no commits. Assumption: the worker's worktree is /work, as the guard message 'path is outside /work' implies.

## Consequences
Screenshots can never be committed, because they are ignored and acceptance checks that .shots is not tracked. G1 audits can proceed. If the guard still blocks reads, G1 stays blocked and needs a human change to the sandbox, which this run will report rather than work around. The T-0032 reviewer follow-ups on weak state assertions are adopted as T-0043 (G4). The remaining T-0031/T-0032 harness follow-ups (manifest/icon href rewrite, TestClient reuse, single-scenario CLI flag, exact-match mock queries, raw-SQL seeding) are deferred until the audits show they affect what the screenshots show.
