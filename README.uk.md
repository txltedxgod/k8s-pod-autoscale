# k8s-pod-autoscale

[English](README.md) · [Українська](README.uk.md)

Custom Kubernetes controller for dynamic queue and metric-based pod autoscaling written in Go

## Швидкий старт

```bash
docker build -t k8s-pod-autoscale .
docker run --rm k8s-pod-autoscale
```

```bash
go build ./...
go test ./...
```

## Ліцензія

[MIT](LICENSE)
