# Load profiles - named, reusable loads so before/after runs compare like with like

A result is only comparable to another result that used the same profile name, version and machine sizes. Change a profile by adding a new version, never by editing one that has results.

| Profile | Shape | Purpose |
|---|---|---|
| `smoke-v1` | 50 orders/s, 30 s, 10 symbols, uniform | does it work at all; run on every change |
| `steady-v1` | open-loop ramp 100 -> max orders/s in steps of 30 s, 50 symbols, Zipf-skewed (3 hot symbols get ~50%) | find the throughput knee and p99 at each step |
| `burst-v1` | steady 500 orders/s with 10x bursts for 2 s every 20 s | queueing and recovery behaviour |
| `hot-symbol-v1` | 80% of traffic to one symbol | single-matcher ceiling (Stage 6) |

Order mix (all profiles unless stated): 60% limit, 25% market, 15% cancel; prices within +/-2% of a moving mid; quantities 1-100.

Rules:
- The load generator is open-loop: it sends at the target rate regardless of responses, and measures latency from the intended send time (avoids coordinated omission).
- Real numbers come only from the AWS spot load generator against k3s; local runs are for debugging.
- Every result records: profile name, commit SHA, load-generator instance type, server size, duration.
