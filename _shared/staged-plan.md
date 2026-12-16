> Frozen copy of the original plan (2026-11-29). Live progress lives in [README.md](../README.md); stage contracts in `stages/`.

# Building a Stock Exchange That Scales — Staged Plan

Nov 29, 2026 · @Daniel

## Goal and method

Build a mini stock exchange the naive way first, push it until it breaks, and fix only what the evidence points at. The point is to earn every architectural choice instead of copying it.

Every stage runs the same loop:

1. **Build** the simplest version that could work.
2. **Break it** with the load generator until a metric falls over.
3. **Find the evidence**: the graph, profile or failed invariant that shows why.
4. **Fix one thing**, re-run the same load, and record before/after numbers.

Rule: no fix without a measurement that justifies it. If the numbers don't move, the hypothesis was wrong.

## Infrastructure and cost

Expected cost is about $0/month, plus a few dollars of AWS spot time for load tests. Everything runs on k3s on the Oracle ARM server (4 OCPU / 24 GB, currently billed $0).

| Component | Where | Cost |
| --- | --- | --- |
| k3s cluster | Oracle server | $0 |
| Postgres, NATS or Redpanda, Redis | inside k3s | $0 |
| Prometheus, Grafana, tracing | inside k3s or Grafana Cloud free tier | $0 |
| HTTPS and public access | Cloudflare Tunnel on your existing domain | $0 |
| CI/CD | GitHub Actions (public repo) | $0 |
| Load generator | AWS spot instance, only during test runs | \~$0.05–1 per run |

Notes:

- Build multi-arch (arm64) container images; the server is ARM.
- Never run the load generator on the same server as the system under test.
- Keep the Oracle instance: don't terminate or recreate it, since it may not come back at 24 GB. Use boot volume backups and keep the setup in code (bootstrap script + manifests).
- Set budget alerts: OCI at $1, AWS at $5–10.
- On AWS avoid EKS (~~$70+/month control plane), NAT Gateways (~~$30+/month idle), and leftover load balancers or EBS volumes. Use Terraform so cleanup is one destroy.

## Stages

Each stage's fix creates the next stage's problem. The "likely result" lines are hypotheses to verify, not answers to assume.

### Stage 0 — Measurement harness

- **Build:** a load generator (k6 or a custom Go client) simulating traders with bursts, mixed order types and a few hot symbols. Metrics in Prometheus + Grafana: throughput, p50/p99 latency, error rate. CPU profiling with pprof / flame graphs.
- **Correctness checker:** fills add up to matched quantities, no balance goes negative, no order fills twice. Run it after every load test.
- **Lesson:** without numbers and invariants, every later stage is guesswork.

### Stage 1 — Naive monolith

- **Build:** REST API; each order is one Postgres transaction; match by querying the opposite side (`ORDER BY price, created_at`).
- **Break it:** first run with no row locking and let the checker catch double fills. Then add `SELECT … FOR UPDATE`.
- **Likely result:** correct, but throughput flattens and p99 explodes on hot symbols.
- **Lesson:** lock contention; matching is inherently sequential per symbol.

### Stage 2 — Optimize inside the database

- **Build:** indexes, PgBouncer connection pooling, Postgres tuning.
- **Likely result:** a real gain, then a hard ceiling on the hottest symbol.
- **Lesson:** tuning raises a bad architecture's speed, not its ceiling. Know when to stop tuning and redesign.

### Stage 3 — In-memory order book

- **Build:** one single-threaded matcher per symbol (goroutine or actor with its own queue); database writes become asynchronous.
- **Break it:** kill the process mid-load.
- **Likely result:** 10–100x throughput, then lost orders and a database that disagrees with what was traded.
- **Lesson:** why single-threaded can beat multi-threaded; the speed vs durability trade-off.

### Stage 4 — Durability through an event log

- **Build:** append every order to a log before matching; rebuild the book by replay; add snapshots.
- **Break it:** fsync on every write, and watch latency.
- **Fix:** group commit (batch writes, then one fsync).
- **Lesson:** event sourcing as the obvious answer rather than a buzzword; the real cost of fsync.

### Stage 5 — Real-time market data

- **Build (naive):** the matcher writes updates directly to WebSocket clients.
- **Break it:** connect deliberately slow clients and watch them stall matching. Then put Redis Pub/Sub in between, kill a gateway mid-load, and let the checker catch lost fill notifications.
- **Fix:** WebSocket gateway fleet fed by an internal bus; per-client buffers; conflation for slow clients; sequence numbers with snapshot + delta resync; private events on a log with replay.
- **Lesson:** backpressure; the critical path never waits on consumers. Details in Real-time design notes below.

### Stage 6 — Squeeze one matcher

- **Build:** profile the matcher under load and optimize the hot path: fewer allocations, GC tuning, ring buffers between pipeline steps (LMAX Disruptor), batching.
- **Break it:** send 80% of traffic to one symbol and find the single-core ceiling.
- **Likely result:** large gains from removing allocations and lock handoffs, then a hard limit set by one core.
- **Lesson:** how far one thread can go, and what evidence would justify sharding later.

### Stage 7 — Balances and retries

- **Build:** a pre-trade risk check that reserves funds before an order reaches the book; idempotency keys on order submission.
- **Break it:** race two orders that each spend the full balance; make clients retry on timeout and watch duplicate orders appear until idempotency is in.
- **Lesson:** reservations prevent double spending; exactly-once is built from at-least-once + idempotency.

### Stage 8 — Failover

- **Build:** replicate the event log to a standby matcher; leader election.
- **Break it:** kill the leader mid-trade.
- **Proof:** replaying the same log produces identical output (deterministic replay).
- **Lesson:** leader election, split-brain, chaos testing.

### Stage 9 — The read side

- **Build:** trade history, OHLC candles, per-user portfolio queries.
- **Break it:** run analytics queries against the write path and watch matching slow down.
- **Fix:** separate read models (CQRS) and a time-series database such as TimescaleDB.
- **Lesson:** why reads and writes get split.

### Later (optional) — Sharding by symbol

Only if Stage 6 shows one matcher can't keep up: several matchers sharded by symbol behind a routing gateway, with balance reservations moved to a shared risk service. Skipped for now.

## Real-time design notes

WebSockets and pub/sub are not alternatives: WebSockets connect clients to your servers, pub/sub moves messages between your servers. The matcher never touches a client socket.

*Diagram: The matcher publishes each event once; gateways do the fan-out (real-time delivery · matcher, bus and log, gateway fleet)*

Public data can be lost and recovered by resync; private events must never be lost.

|  | Public market data | Private user events |
| --- | --- | --- |
| Examples | prices, order book, trades | order filled, balance changed |
| Delivery | broadcast to every subscriber of a symbol | routed to one user's connection |
| Loss | OK if detected: sequence numbers, snapshot on gap | not OK: a lost fill is a bug |
| Offline users | nothing; snapshot on reconnect | replay "everything since event X" |
| Slow clients | conflate to latest state, or disconnect | buffer, then replay from the log |
| Transport | Redis Pub/Sub or NATS is fine | Redis Streams, NATS JetStream, Kafka or Redpanda |

Why the matcher must not hold connections:

- A slow client's full write buffer would stall matching.
- Matching is CPU-bound and sequential; connections are memory- and fd-bound and scale horizontally.
- Deploying one should never drop or pause the other.

Redis Pub/Sub pitfalls: fire-and-forget with no replay, and slow subscribers get disconnected when their output buffer overflows.

Connection-level problems to measure later: L4 vs L7 load balancing, reconnect storms when a gateway dies (fix with jittered client backoff), and how many sockets one server can hold (file descriptors, memory per connection, kernel tuning).

## Progress tracker

Fill in the numbers as you finish each stage; the before/after column is what goes on your CV and in interviews.

| Stage | Status | Throughput (orders/s) | p99 latency | What broke | Fix that worked |
| --- | --- | --- | --- | --- | --- |
| 0 — Measurement harness | Not started |  |  |  |  |
| 1 — Naive monolith | Not started |  |  |  |  |
| 2 — DB optimization | Not started |  |  |  |  |
| 3 — In-memory book | Not started |  |  |  |  |
| 4 — Event log | Not started |  |  |  |  |
| 5 — Market data | Not started |  |  |  |  |
| 6 — Single-matcher tuning | Not started |  |  |  |  |
| 7 — Balances and retries | Not started |  |  |  |  |
| 8 — Failover | Not started |  |  |  |  |
| 9 — Read side | Not started |  |  |  |  |

### Per-stage write-up template

Copy this for each stage into the repo (e.g. `docs/stage-N.md`); together they become the README and a blog series.

```markdown
# Stage N — <name>

## Hypothesis
What I expected to break, and why.

## Setup
Load profile, machine sizes, versions.

## What broke
The metric that fell over + the graph or profile that shows it.

## Fix
The one change I made, and alternatives I rejected.

## Result
Before vs after: throughput, p99, invariant checks.

## What I learned
One or two sentences.
```

## Next project: code-execution judge

After the exchange, build a LeetCode-style judge with the same build → break → fix loop. It reuses the k3s setup and adds isolation and autoscaling.

- **Isolation:** use gVisor on the Oracle server; Firecracker needs KVM, which the Oracle VM most likely lacks (check `ls /dev/kvm`).
- **Autoscaling:** add short-lived AWS spot instances as extra workers to show scale-out; a few dollars per test session.
- **Starting point:** naive version runs submissions directly in a container, then break it with fork bombs, memory hogs, infinite loops and network calls.
