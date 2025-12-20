# Electricilies

**Electricilies** is a modern website for selling electronic products, designed with a robust backend, a feature-rich frontend, and scalable infrastructure.

## Website

- [https://electricilies.github.io/](https://electricilies.github.io/)

## Repositories

- **Backend:** [https://github.com/electricilies/backend/](https://github.com/electricilies/backend/)
- **Frontend:** [https://github.com/electricilies/frontend/](https://github.com/electricilies/frontend/)
- **Infrastructure:** [https://github.com/electricilies/infrastructure/](https://github.com/electricilies/infrastructure/)
- **Test:** [https://github.com/electricilies/test/](https://github.com/electricilies/test/)

---

## Tech Stack

### Backend

- **Language:** Go (Golang) 1.25.5
- **Framework:** Gin (REST API)
- **Authentication:** Keycloak + JWT (via gocloak library)
- **Database:** PostgreSQL with pgx driver
- **Search:** ParadeDB (for product/user/document full-text search)
- **File Storage:** AWS S3 (MinIO alternative for local/dev)
- **Caching:** Redis
- **Payment:** VNPay integration (govnpay library)
- **Testing:** Go testing with testcontainers (PostgreSQL, Redis, Minio, Keycloak)
- **Documentation:** Swagger/OpenAPI with swag
- **Transaction Management:** transactor with pgx
- **Monitoring:** Prometheus client
- **Logging:** Zap with lumberjack rotation
- **Architecture:** Clean Architecture, Domain driven design (DDD) principles

### Frontend

- **Framework:** Next.js 15.5.7 with React 19.1.0
- **Language:** TypeScript
- **Authentication:** NextAuth.js 5.0.0-beta
- **UI Components:** shadcn/ui with Radix UI primitives
- **Styling:** Tailwind CSS 4 with custom animations
- **Form Management:** React Hook Form with Zod validation
- **HTTP Client:** SWR (stale-while-revalidate)
- **Animation:** Framer Motion
- **Icons:** Lucide React
- **Notifications:** Sonner (toast system)
- **Phone Input:** react-phone-number-input
- **Testing:** Vitest with jsdom and React Testing Library
- **Code Quality:** ESLint, Prettier, lint-staged
- **Git Hooks:** Husky with commitlint

### Infrastructure

- **Container Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions
- **Monitoring Stack:**
  - **Metrics:** Prometheus
  - **Logs:** Loki
  - **Visualization:** Grafana
  - **Log Collection:** Grafana Alloy (agent)
