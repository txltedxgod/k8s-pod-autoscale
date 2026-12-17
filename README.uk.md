# k8s-pod-autoscale

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/k8s-pod-autoscale/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/k8s-pod-autoscale/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Легкий автоскейлер Deployment для Kubernetes на **Go** (`k8s.io/client-go`), що опитує HTTP JSON ендпоїнт черги по таймеру (`time.Ticker`) та оновлює кількість реплік Deployment.

## Ключові особливості

- **Чітка структура на Go** — основні компоненти зосереджені в `Dockerfile`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Клієнт / Цілі] --> CORE[Основні пакети Go]
    CORE --> OUT[Метрики / Вивід]
```

## Структура проєкту

```text
Dockerfile
deploy/ (deployment.yaml, rbac.yaml)
go.mod
go.sum
main.go
pkg/ (controller, metrics)
```

## Швидкий старт

```bash
go build ./...
```

### Docker

```bash
docker build -t k8s-pod-autoscale .
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
