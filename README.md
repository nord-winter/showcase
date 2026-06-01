# Vladislav Simutin (Vin)

Platform engineer — **Go · GCP · Kubernetes · Terraform · Observability · AI/RAG**

[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](https://go.dev/)
[![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)](https://grafana.com/)

Five standalone repositories — each one a runnable, readable example of a production pattern in a domain I work in.

---

## Reviewer path (~5 min)

| Order | What to open | Proves |
|-------|----------------|--------|
| 1 | [observability-stack](https://github.com/nord-winter/observability-stack) → `docker compose up --build` | Metrics, Grafana, k6 |
| 2 | [go-patterns](https://github.com/nord-winter/go-patterns) → `go test ./...` | Go concurrency + patterns |
| 3 | [terraform-gcp-modules](https://github.com/nord-winter/terraform-gcp-modules) → decision matrix + `dev-vm-schedule` example | Cost / infra judgment |
| 4 | [terraform-gcp-modules/docs/adr-vm-lifecycle.md](https://github.com/nord-winter/terraform-gcp-modules/blob/main/docs/adr-vm-lifecycle.md) | Advanced VM on-demand pattern (honest trade-offs) |
| 5 | [k8s-platform](https://github.com/nord-winter/k8s-platform) → `helm template my-service ./helm/service-chart` | Platform K8s defaults |

---

## Repositories

| Repo | Domain | Headline |
|------|--------|----------|
| [go-patterns](https://github.com/nord-winter/go-patterns) | Go | Idiomatic concurrency, design patterns, and CLI |
| [observability-stack](https://github.com/nord-winter/observability-stack) | Observability | Prometheus + Grafana + k6 — `docker compose up` |
| [terraform-gcp-modules](https://github.com/nord-winter/terraform-gcp-modules) | Infrastructure | GCP modules — Scheduler, Cloud Run, VM lifecycle, MIG |
| [k8s-platform](https://github.com/nord-winter/k8s-platform) | Kubernetes | Production manifests + Helm chart |
| [ai-infra](https://github.com/nord-winter/ai-infra) | AI / RAG | RAG pipeline, ReAct agent, MCP server in Go |

---

## Quick verify

```bash
# go-patterns
cd go-patterns && go test ./... && go run ./cli worker --jobs 5

# observability — Grafana :3000, Prometheus :9090, app :8080
cd observability-stack && docker compose up --build

# terraform — validate only (apply needs a GCP project)
cd terraform-gcp-modules/examples/dev-vm-schedule && terraform init -backend=false && terraform validate

# k8s — render Helm chart
helm template my-service k8s-platform/helm/service-chart

# ai-infra — no API keys needed
cd ai-infra && go run ./cmd/demo
```

---

## Contact

- [GitHub](https://github.com/nord-winter)

---

## License

Apache License 2.0
