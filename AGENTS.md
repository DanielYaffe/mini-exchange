# mini-exchange

A mini stock exchange built the naive way first, broken under load, and fixed one measured change at a time. What leaves it: working code per stage plus before/after numbers and a write-up per stage.

## Where things live

| Folder | What it holds |
|---|---|
| `stages/` | the experiment pipeline, one numbered folder per stage, each with its contract (`CONTEXT.md`) |
| `_shared/` | factory: the original plan, invariants, load profiles, git rules (stable across stages) |
| `_templates/stage/` | blank starters: a new stage is a copy of this folder |
| `_tools/` | scripts; `links.py` checks every link and input path |
| `_meta/` | notes about the workspace itself: the ICM (Interpretable Context Methodology) review and deliberate deviations |
| `cmd/`, `internal/` | Go code (standard Go layout, not numbered: code evolves across stages) |
| `deploy/` | Docker Compose (local), k3s manifests, server bootstrap, Terraform for the AWS load generator |
| `observability/` | Grafana dashboards and Prometheus rules |

## Route by what just happened

| If | Go to | Then stop at |
|---|---|---|
| starting or continuing work | [CONTEXT.md](CONTEXT.md), then the current stage's `CONTEXT.md` | the stage's check |
| a stage passed its check | [_shared/git-workflow.md](_shared/git-workflow.md): merge to `main`, branch the next stage | new stage folder copied from `_templates/stage/` |
| asked for status | scan `stages/*/output/check.md` (rule in [CONTEXT.md](CONTEXT.md)) | report what exists |
| changing Go code | the stage contract that motivates the change | `task test` passes |
| deploying or load testing | `deploy/` and [_shared/load-profiles.md](_shared/load-profiles.md) | results written to the stage's `output/` |

## The one rule

No fix without a measurement that justifies it, and nothing moves to the next stage until the last one's check passes.
