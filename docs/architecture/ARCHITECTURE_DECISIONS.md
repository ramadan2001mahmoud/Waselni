# ADR-001

## Title

Overall Software Architecture

## Status

Accepted

## Context

The Waselni platform requires an architecture that supports rapid MVP development while remaining scalable for future growth. The architecture must enable a small team to deliver a working marketplace quickly without sacrificing the ability to evolve into a distributed, high-scale system as the platform grows. The chosen architecture must balance development speed, maintainability, testability, and long-term scalability.

## Decision

The following architectural decisions are adopted for the Waselni platform:

* **Architecture Style:** Modular Monolith
* **Design Pattern:** Clean Architecture
* **Documentation Model:** C4 Model
* **API Style:** REST
* **Database:** PostgreSQL
* **Authentication:** JWT
* **Authorization:** RBAC
* **Deployment Strategy:** Cloud Ready
* **Scalability Strategy:** Modular First, Microservices Later

## Consequences

### Positive

- Faster initial development and deployment compared to a distributed microservices architecture.
- Simplified testing, debugging, and deployment during the MVP phase.
- Clean Architecture enforces separation of concerns, keeping the codebase maintainable.
- Modular structure within the monolith allows clear boundaries between domains.
- The C4 Model provides a clear, hierarchical way to document and communicate the architecture.
- PostgreSQL offers a mature, reliable, and feature-rich relational database.
- JWT and RBAC provide a standard, stateless authentication and authorization mechanism.
- Cloud-ready deployment ensures the platform can run on modern cloud infrastructure from day one.

### Negative

- The monolith will eventually reach a scaling limit where modular decomposition into microservices becomes necessary.
- A single deployment unit means any change requires redeploying the entire application.
- Team coordination becomes more challenging as the codebase grows.
- Resource isolation between modules is not as strong as in a distributed system.

### Future Migration Strategy

When the platform outgrows the modular monolith, individual modules will be extracted into independent microservices. The modular boundaries defined by Clean Architecture will serve as the natural service boundaries for extraction. The API Gateway pattern will be introduced to route traffic between monolith and microservices during the transition period. Database separation will follow service extraction, with each microservice owning its data store.

# ADR-002

## Title

Technology Stack Selection

## Status

Accepted

## Context

The Waselni platform requires a modern, maintainable, cloud-ready technology stack that supports rapid MVP delivery while remaining scalable for future growth.

## Decision

* Mobile Application: Flutter
* Admin Dashboard: Next.js
* Programming Language: TypeScript
* Backend Framework: NestJS
* API Style: REST API
* Containerization: Docker
* CI/CD: GitHub Actions

## Consequences

### Positive

* Strong Type Safety
* Shared language across frontend and backend
* Excellent developer experience
* Large ecosystem
* Easy scalability

### Negative

* Team must be familiar with TypeScript.
* Initial project structure is more complex.

### Future

GraphQL, WebSockets, and additional frontend clients may be introduced without replacing the existing architecture.

---

# ADR-003

## Title

Database Strategy

## Status

Accepted

## Context

The platform manages relational business data including users, providers, services, bookings, reviews, and notifications.

## Decision

* Database: PostgreSQL
* ORM: Prisma
* Migration Strategy: Prisma Migrations
* Soft Delete Policy: Enabled where appropriate
* UUID Primary Keys
* UTC timestamps

## Consequences

### Positive

* Strong relational integrity
* Excellent performance
* Reliable migrations
* High maintainability

### Negative

* Relational modeling requires careful planning.

### Future

Support read replicas, partitioning, caching, and sharding if required.

---

# ADR-004

## Title

Authentication & Authorization Strategy

## Status

Accepted

## Context

The platform requires secure authentication and role-based authorization for multiple user types.

## Decision

* JWT Access Tokens
* Refresh Tokens
* RBAC
* Secure Password Hashing
* Email Verification
* Phone Verification
* Multi-Factor Authentication for privileged accounts

## Consequences

### Positive

* Strong security model
* Scalable authorization
* Stateless APIs

### Negative

* Token lifecycle management increases implementation complexity.

### Future

Support OAuth providers, Single Sign-On (SSO), and Passkeys.

---

# ADR-005

## Title

Deployment & Infrastructure Strategy

## Status

Accepted

## Context

The platform should support reliable deployment, monitoring, and future horizontal scaling.

## Decision

* Docker
* Cloud-ready deployment
* GitHub Actions
* Environment-based configuration
* Centralized logging
* Health checks
* Automated backups

## Consequences

### Positive

* Consistent deployment
* Easier maintenance
* Faster releases
* Improved reliability

### Negative

* Additional DevOps setup is required.

### Future

Support Kubernetes, multi-region deployment, CDN integration, and infrastructure auto-scaling.
