# Tech stack - what each concern uses and when it arrives

Add a component only in the stage whose evidence calls for it.

| Concern | Choice | Arrives |
|---|---|---|
| Language | Go, single module | 0 |
| HTTP API | stdlib `net/http` (Go 1.22+ routing) | 0 |
| Metrics / profiling | `prometheus/client_golang`, `net/http/pprof`; HdrHistogram in the load generator | 0 |
| Load generator | custom Go client, open-loop (see `load-profiles.md`) | 0 |
| Checker | Go CLI over the stage's source of truth (see `invariants.md`) | 0 |
| Local dev | Docker Compose: Prometheus, Grafana (+ Postgres, NATS, Redis as stages need them) | 0 |
| Task runner | Taskfile (`go-task`), works on Windows and Linux | 0 |
| CI | GitHub Actions: vet, golangci-lint, `go test -race`, multi-arch image build to GHCR. Parked in `deploy/ci/ci.yml` until moved to `.github/workflows/` | 0 |
| Database | Postgres 17, `pgx/v5`, `goose` migrations | 1 |
| Pooling | PgBouncer | 2 |
| Event log | own append-only file + snapshots + group commit (the fsync cost is the lesson) | 4 |
| Bus | NATS core for public data, NATS JetStream for private events; Redis Pub/Sub only for the "break it" run | 5 |
| WebSockets | `github.com/coder/websocket` | 5 |
| Leader election | Kubernetes Lease (`client-go/leaderelection`), revisit at the stage | 8 |
| Read side | TimescaleDB | 9 |
| Cluster | k3s on the Oracle ARM server (4 OCPU / 24 GB), Kustomize manifests, images `linux/amd64,linux/arm64` | first real load test |
| Cluster monitoring | kube-prometheus-stack (Helm), dashboards as JSON in `observability/` | first real load test |
| Public access | Cloudflare Tunnel (`cloudflared` Deployment) | when needed |
| Server setup | `deploy/bootstrap/` idempotent script, never recreate the instance | first real load test |
| Load-test infra | Terraform in `deploy/terraform/aws-loadgen/`: spot EC2, default VPC, no NAT/EKS/LB; `terraform destroy` after each run | first real load test |
