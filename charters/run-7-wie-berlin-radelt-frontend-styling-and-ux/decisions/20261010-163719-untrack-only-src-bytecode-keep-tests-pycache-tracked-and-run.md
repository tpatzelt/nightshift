# Untrack only src/ bytecode; keep tests/__pycache__ tracked and run pytest with PYTHONDONTWRITEBYTECODE=1

_Recorded 20261010-163719 by the NIGHTSHIFT planner._

## Context
T-0011 tried to untrack all 77 tracked .pyc files. It was parked on both attempts, and only because the gate rejects any deleted file under tests/, tests/__pycache__ included. The planner cannot change that gate. T-0012 depended on the parked T-0011, as did T-0004 and T-0005, so the whole G1 chain was blocked.

## Decision
New task T-0013 untracks only the 28 .pyc files under src/berlinbikes/**/__pycache__ and adds `__pycache__/` and `*.pyc` to .gitignore. The 49 tracked files under tests/__pycache__ and tests/helpers/__pycache__ stay tracked. Every acceptance command now runs pytest as `env PYTHONDONTWRITEBYTECODE=1 uv run pytest ...`, so neither Python nor pytest's assertion rewriter writes bytecode, and each task ends with `test -z "$(git status --porcelain)"`. T-0011 stays parked. Its saved commits are not reused because they delete the tests/ bytecode. The analysis protection exception from the earlier ADR (`analysis/*.py` instead of `analysis/**`) applies to T-0013 only. Assumption: the gate's run of test_cmd does not itself dirty the worker's tree, as T-0001 passing shows.

## Consequences
The G1 chain is unblocked: T-0012, T-0004 and T-0005 now depend on T-0013 instead of T-0011. tests/__pycache__ bytecode stays in git as dead weight until the gate allows deleting non-.py test paths, which the T-0011 worker suggested in a followup. If a worker forgets the env var, the tracked tests/ .pyc get rewritten, and the clean-tree acceptance command catches it before review.
