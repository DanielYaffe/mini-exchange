# mini-exchange - the stage pipeline

The flow in one line: build the simplest version, break it with load, find the evidence, fix one thing, record before/after.

**Current stage** = the highest-numbered folder in `stages/` whose `output/check.md` does not start with `pass`. Its branch is `stage/` + the folder name with `_` replaced by `-` (e.g. `00_measurement-harness` → `stage/00-measurement-harness`).

| Stage | Job |
|---|---|
| `00_measurement-harness` | loadgen, metrics, invariant checker |
| `01_naive-monolith` | REST + one Postgres txn/order |
| `02_db-optimization` | indexes, PgBouncer, tuning |
| `03_in-memory-book` | single-threaded matcher per symbol |
| `04_event-log` | append-before-match, replay, group commit |
| `05_market-data` | WebSocket gateways fed by a bus |
| `06_single-matcher-tuning` | profile and squeeze the hot path |
| `07_balances-and-retries` | reservations, idempotency keys |
| `08_failover` | replicated log, leader election |
| `09_read-side` | CQRS read models, TimescaleDB |

Only stages that have started have a folder (no folders for stages that don't exist yet). The full description of every stage lives in `_shared/staged-plan.md`.

Each stage's own `CONTEXT.md` holds its inputs, outputs and check. The handoff: a stage's `output/results.md` (numbers + what broke) is the next stage's working input and the source of its hypothesis.

Factory (stable, every stage): `_shared/staged-plan.md`, `_shared/invariants.md`, `_shared/load-profiles.md`, `_shared/tech-stack.md`, `_shared/git-workflow.md`
Product (new each stage): each stage's `output/` and `writeup.md`

Status is whatever exists: a stage is done when its `output/check.md` first line is `pass`; it is then merged into `main` (`_shared/git-workflow.md`). The README tracker is a human summary filled in from `output/results.md` at merge time, not a status source.

Where this layout breaks the ICM defaults on purpose, and why: `_meta/icm-review.md`.
