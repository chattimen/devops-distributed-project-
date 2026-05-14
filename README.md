# Chatti's Distributed Order System

**Author:** Imen Chatti  
**Project:** Gourmet-Go — Full Stack + DevOps  

A production-like distributed food ordering system built with:
- **Microservices** (Order, Kitchen, Accounting, Orchestrator)
- **gRPC** inter-service communication
- **Saga Orchestration Pattern** with compensation
- **PostgreSQL** databases (one per service)
- **Docker & Docker Compose** deployment
- **GitHub Actions** CI/CD pipeline
- **React-free UI** (single HTML file, served via Nginx)

## Architecture
UI (Nginx :8081)
│ REST
Orchestrator (:8080)
├─ gRPC → Order Service (:50051) ── order-db (PostgreSQL)
├─ gRPC → Kitchen Service (:50052) ── kitchen-db (PostgreSQL)
└─ gRPC → Accounting Service (:50053) ── account-db (PostgreSQL)

## Run with Docker Compose

```bash
docker-compose up
```

Then open: http://localhost:8081

## Docker Hub Images

- `chatti/chatti-order-service:latest`
- `chatti/chatti-kitchen-service:latest`
- `chatti/chatti-accounting-service:latest`
- `chatti/chatti-order-orchestrator:latest`

## CI/CD

GitHub Actions pipeline (`.github/workflows/ci.yml`):
1. Build with Maven
2. Package JARs
3. Build Docker images
4. Push to Docker Hub

## Workflow

**Happy Path:** Create order → Kitchen ticket → Authorize payment → APPROVED  
**Compensation:** Payment fails → Reject ticket → Order REJECTED
