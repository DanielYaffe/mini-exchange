# {NN}_{stage-name} - {the job in five words}

Status: not started
One job: {the single thing this stage proves or fixes}.
Branch: `stage/{NN}-{stage-name}`

## Inputs
- Working (this stage): `../{prev-stage-folder}/output/results.md` (what broke last time = this stage's hypothesis)
- Reference (every stage): `../../_shared/staged-plan.md` (only the "Stage {N}" section)
- Reference (every stage): `../../_shared/invariants.md`
- Reference (every stage): `../../_shared/load-profiles.md`

Do NOT load: other stages' folders or write-ups, the rest of `staged-plan.md`, old result files.

## Process
1. If an input is missing or empty, stop and say which.
2. Write the hypothesis into `writeup.md` before touching code.
3. Build the simplest version that could work. Run `task test`.
4. Break it: run the named load profile, then the checker. Tag `stage-{NN}-baseline`.
5. Find the evidence: the graph, profile or failed invariant that shows why. Save it to `output/`.
6. Fix one thing, re-run the same profile, run the checker. Tag `stage-{NN}-done`.

## Outputs
- `results.md` -> `output/` (copied from `_templates/stage/results.md`: before/after numbers, commit SHAs, profile)
- evidence files (flamegraph SVG, dashboard screenshot, checker log) -> `output/`
- `writeup.md` -> this folder (filled in)

## Check
`go run ./cmd/checker` passes on the "after" run and `output/results.md` shows the same load profile for before and after. Write `output/check.md`, first line `pass` or `fail: <why>`.
