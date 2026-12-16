# ICM review - how well icm-architect fits this project

Reviewed 2026-12-16 with [icm-architect](https://github.com/RinDig/icm-architect) (MIT), installed locally at `.claude/skills/icm-architect/` (git-ignored).

## Verdict
**Good fit for the docs/experiment layer, poor fit for the Go code, so the repo is a hybrid.** The build -> break -> evidence -> fix loop is naturally an ICM pipeline: each stage is a numbered folder with a contract, a checked output and a handoff (`results.md` -> next stage's hypothesis). The ICM idea that "every step ends at a check" matches the plan's rule of no fix without a measurement. Code doesn't fit, because each stage rewrites the previous one. Numbering code folders would copy the system ten times. Git branches carry the per-stage code snapshots instead.

Form chosen: **Pipeline** (sequence of `stages/NN_*`), with a small factory shelf in `_shared/`.

## Deliberate breaks from the ICM defaults
- **Code is not numbered and has no `CONTEXT.md`.** `cmd/`, `internal/`, `deploy/` and `observability/` follow Go/infra conventions. The stage contract that motivates a code change is its contract.
- **Commands use `task` and `go`, not `python`.** `Taskfile.yml` is the command list. `_tools/links.py` is the one Python script.
- **Stages run once.** This is a pipeline of experiments, not a production line. Inside a stage, the repeating unit is the load-test run, and comparable runs share a profile from `_shared/load-profiles.md`.
- **Status also has a git half.** A stage is done when `output/check.md` says `pass`. Merging the branch to `main` is the follow-up step in `_shared/git-workflow.md`, not a second status source.

## Walk test (cold agent, 2026-12-16)
- **Passed:** the agent read `AGENTS.md` -> `CONTEXT.md` -> stage `CONTEXT.md` (3 reads). From those it named the project, the current stage, the contract path, inputs, outputs, the check and the branch.
- `python -I _tools/links.py .` -> 0 broken links.
- Sizes: `AGENTS.md` ~30 lines. Each contract is ~500 tokens, well under the 8k step budget.

Findings fixed after the walk:
- Removed the hardcoded "Current stage" line from the root `CONTEXT.md`. The current stage is now derived from disk (the highest stage without `check.md: pass`), and the branch name comes from the folder name. This removed the repeated branch column.
- The README tracker was named as a status source. It is now described as a human summary filled in at merge time.
- Moved the deviation rationale out of the routing file into this file.
- Stage 0 outputs now name the clean-run log and the dashboard file. The check names both logs exactly.
- Defined "ICM" in `AGENTS.md`. Marked `_shared/staged-plan.md` as a frozen copy whose tracker is not live.

Findings rejected:
- "The stage table in the root `CONTEXT.md` duplicates `staged-plan.md`." Kept: ICM's pipeline template puts the pipeline on one screen in L1, five words per stage. The detail stays in the plan.

## Re-run
Ask the agent to "audit this folder" with the skill installed. Repeat when a stage starts if the structure has grown.
