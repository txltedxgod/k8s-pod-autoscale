# k8s-pod-autoscale

[English](README.md) · [Українська](README.uk.md)

Легкий автоскейлер Deployment для Kubernetes на **Go** (`k8s.io/client-go`), що опитує HTTP JSON ендпоїнт черги по таймеру (`time.Ticker`) та оновлює кількість реплік Deployment.

---

## Принцип роботи

- Опитує `-metric-url` (очікує JSON `{"queue_depth": <int>}`) кожні `-interval` (за замовчуванням `10s`).
- Розраховує цільову кількість реплік для `-deployment` у `-namespace` з обмеженнями `minReplicas = 2`, `maxReplicas = 15` і `targetQueueDepth = 100`.
- Оновлює Deployment через `Deployments().Update(...)`, використовуючи конфігурацію всередині кластера або `-kubeconfig`.

## Швидкий старт

```bash
go run main.go \
  -kubeconfig=$HOME/.kube/config \
  -namespace=default \
  -deployment=worker-service \
  -metric-url=http://queue-service:8080/metrics/queue-depth \
  -interval=10s
```

### Розгортання в Kubernetes

```bash
kubectl apply -f deploy/rbac.yaml
kubectl apply -f deploy/deployment.yaml
```

> **Примітка**: Запуск контейнера поза кластером Kubernetes потребує монтування валідного `kubeconfig`.

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

Юніт-тести (`pkg/controller/scaler_test.go`) перевіряють логіку масштабування на базі `k8s.io/client-go/kubernetes/fake`.

## Ліцензія

[MIT](LICENSE)
