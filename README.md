# k8s-pod-autoscale

[English](README.md) · [Українська](README.uk.md)

Lightweight Kubernetes Deployment autoscaler in **Go** (`k8s.io/client-go`) that polls an HTTP JSON queue-depth endpoint on a `time.Ticker` loop and updates Deployment replica counts.

---

## How It Works

- Polls `-metric-url` (expects JSON `{"queue_depth": <int>}`) every `-interval` (default `10s`).
- Computes desired replicas for `-deployment` in `-namespace` with `minReplicas = 2`, `maxReplicas = 15`, and `targetQueueDepth = 100`.
- Applies replica updates via `Deployments().Update(...)` using either in-cluster service account config or `-kubeconfig`.

## Quick Start

```bash
go run main.go \
  -kubeconfig=$HOME/.kube/config \
  -namespace=default \
  -deployment=worker-service \
  -metric-url=http://queue-service:8080/metrics/queue-depth \
  -interval=10s
```

### Kubernetes Deployment

```bash
kubectl apply -f deploy/rbac.yaml
kubectl apply -f deploy/deployment.yaml
```

> **Note**: Running the container outside Kubernetes requires mounting a valid `kubeconfig` file.

## Testing

```bash
go vet ./...
go test -v -race ./...
```

Unit tests (`pkg/controller/scaler_test.go`) verify scaling calculations against `k8s.io/client-go/kubernetes/fake`.

## License

[MIT](LICENSE)
