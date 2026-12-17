# k8s-pod-autoscale

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/k8s-pod-autoscale/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/k8s-pod-autoscale/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Lightweight Kubernetes Deployment autoscaler in **Go** (`k8s.io/client-go`) that polls an HTTP JSON queue-depth endpoint on a `time.Ticker` loop and updates Deployment replica counts.

## Highlights

- **Focused Go codebase** — structured around `Dockerfile`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Client / Targets] --> CORE[Core Go Packages]
    CORE --> OUT[Metrics / Output]
```

## Project layout

```text
Dockerfile
deploy/ (deployment.yaml, rbac.yaml)
go.mod
go.sum
main.go
pkg/ (controller, metrics)
```

## Quick start

```bash
go build ./...
```

### Docker

```bash
docker build -t k8s-pod-autoscale .
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
