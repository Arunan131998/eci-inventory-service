# Inventory Service

ECI Inventory microservice for multi-warehouse stock, reservation, release, and ship movements.

## Features
- Versioned API: `/v1/inventory`
- Atomic reservation with idempotency
- Warehouse allocation (single-warehouse preferred, otherwise split)
- Reservation TTL cleanup reaper
- Movement audit APIs
- Low-stock tracking metric

## Core Endpoints
- `GET /v1/inventory`
- `POST /v1/inventory/reserve`
- `POST /v1/inventory/release`
- `POST /v1/inventory/ship`
- `GET /v1/inventory/movements`

## Kubernetes (Minikube)
- `k8s/inventory-config.yaml`
- `k8s/inventory-db.yaml`
- `k8s/inventory-service.yaml`
