# .NET Backend Roadmap

A practical, production-focused learning roadmap for developers building APIs and SaaS products with modern .NET.

## 1. C# foundations

- [ ] Types, records, generics, collections and LINQ
- [ ] Async/await, cancellation tokens and parallelism
- [ ] Exceptions, nullable reference types and memory basics
- [ ] SOLID principles and common design patterns

## 2. ASP.NET Core

- [ ] Minimal APIs and controller-based APIs
- [ ] Dependency injection and configuration
- [ ] Authentication, authorization and secure secret handling
- [ ] Validation, middleware and global error handling
- [ ] OpenAPI documentation, versioning and rate limiting

## 3. Data access

- [ ] Relational modelling and SQL fundamentals
- [ ] Entity Framework Core mappings and migrations
- [ ] Query performance, indexes and transactions
- [ ] Caching with Redis
- [ ] Background jobs and message queues

## 4. Testing and quality

- [ ] Unit, integration and contract tests
- [ ] Testcontainers for real infrastructure dependencies
- [ ] Static analysis and consistent code style
- [ ] Structured logging and correlation IDs

## 5. Production readiness

- [ ] Docker and environment-based configuration
- [ ] Health checks, metrics and distributed tracing
- [ ] CI/CD with GitHub Actions
- [ ] OWASP API Security fundamentals
- [ ] Resilience: retries, timeouts and circuit breakers
- [ ] Load testing, profiling and capacity planning

## Suggested portfolio project

Build a multi-tenant SaaS API with:

- Clean modular architecture
- PostgreSQL and EF Core
- Redis caching
- JWT authentication and role-based authorization
- Background processing
- Automated tests
- Docker-based local environment
- CI/CD pipeline and production observability

## Guiding principle

Prefer small, deployable increments. Every topic should end with working code, tests and a short engineering note describing the trade-offs.

---

Maintained by [Ramazan Musluoğlu](https://github.com/ramazanmusluoglu).
