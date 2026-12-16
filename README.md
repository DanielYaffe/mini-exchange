# mini-exchange

A mini stock exchange built the naive way first, pushed until it breaks, and fixed only where the evidence points. Each stage earns its architecture with before/after measurements.

Every stage runs the same loop: **build** the simplest thing → **break** it with the load generator → **find the evidence** → **fix one thing** and re-measure. No fix without a measurement that justifies it.

- The plan: [_shared/staged-plan.md](_shared/staged-plan.md)
- Tech stack: [_shared/tech-stack.md](_shared/tech-stack.md)
- How branches work (one per stage, `main` = latest finished stage): [_shared/git-workflow.md](_shared/git-workflow.md)
- Stage write-ups: `stages/NN_*/writeup.md`

## Progress

| Stage | Status | Throughput (orders/s) | p99 latency | What broke | Fix that worked |
| --- | --- | --- | --- | --- | --- |
| 0 — Measurement harness | In progress |  |  |  |  |
| 1 — Naive monolith | Not started |  |  |  |  |
| 2 — DB optimization | Not started |  |  |  |  |
| 3 — In-memory book | Not started |  |  |  |  |
| 4 — Event log | Not started |  |  |  |  |
| 5 — Market data | Not started |  |  |  |  |
| 6 — Single-matcher tuning | Not started |  |  |  |  |
| 7 — Balances and retries | Not started |  |  |  |  |
| 8 — Failover | Not started |  |  |  |  |
| 9 — Read side | Not started |  |  |  |  |

## Quick start

Requires Go and [Task](https://taskfile.dev), plus Docker for the local metrics stack.

```sh
task test     # vet + tests
task run      # start the exchange on :8080 (/healthz, /metrics, /debug/pprof)
task up       # Prometheus :9090 and Grafana :3000
```

## Working with AI agents

The repo follows the [ICM](https://github.com/RinDig/icm-architect) layout for its docs and experiments: start at [AGENTS.md](AGENTS.md).
