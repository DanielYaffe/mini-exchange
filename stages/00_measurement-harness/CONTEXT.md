# 00_measurement-harness - load, metrics and invariant checks

Status: in progress
One job: build the tools every later stage is measured with: a load generator, metrics and dashboards, profiling, and the invariant checker.
Branch: `stage/00-measurement-harness`

## Inputs
- Working (this stage): none (first stage)
- Reference (every stage): `../../_shared/staged-plan.md` (only "Stage 0" and "Infrastructure and cost")
- Reference (every stage): `../../_shared/invariants.md`
- Reference (every stage): `../../_shared/load-profiles.md`
- Reference (every stage): `../../_shared/tech-stack.md`

Do NOT load: later stages in `staged-plan.md`, the real-time design notes, the judge project section.

## Process
1. Write the hypothesis into `writeup.md` (what a harness must catch to be trusted).
2. Load generator `cmd/loadgen`: open-loop, profiles `smoke-v1`, `steady-v1`, `burst-v1` from `load-profiles.md`; reports throughput, p50/p99, errors (HdrHistogram) and exposes Prometheus metrics.
3. Target `cmd/exchange`: a stub that accepts orders over HTTP and records them, enough to exercise the harness (real matching starts in Stage 1). Exposes `/metrics` and `/debug/pprof`.
4. Checker `cmd/checker`: invariants I1-I5 from `invariants.md`, run against the stub's record. Prove it works by feeding it a deliberately broken record (a double fill, a negative balance) and seeing it fail.
5. Local stack: `task up` starts Prometheus and Grafana from `deploy/compose/`; dashboard JSON in `observability/dashboards/` shows throughput, p50/p99, error rate.
6. Run `task loadtest PROFILE=smoke-v1`, then `task check`; capture a pprof flamegraph of the stub.

## Outputs
- `results.md` -> `output/` (harness's own numbers: max rate the loadgen can drive on one machine)
- `checker-clean-run.log` -> `output/` (checker on a clean smoke run)
- `checker-broken-run.log` -> `output/` (the deliberate failure, proving the checker catches it)
- `flamegraph.svg` -> `output/`
- `exchange.json` -> `../../observability/dashboards/` (Grafana dashboard; lives with the code because later stages reuse it)
- `writeup.md` -> this folder (filled in)

## Check
`checker-clean-run.log` ends in `pass` **and** `checker-broken-run.log` ends in `fail: ...` naming the planted double fill and negative balance. Write `output/check.md`, first line `pass` or `fail: <why>`.
