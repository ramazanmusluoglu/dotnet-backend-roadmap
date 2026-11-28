# .NET Backend Roadmap

A practical, production-focused learning roadmap for developers building APIs and SaaS products with modern .NET.

## How to use this roadmap

1. Fork the repository and use the checkboxes to track progress.
2. Build a small deployable feature for every topic instead of studying it only in isolation.
3. Add tests and a short engineering note that explains the trade-offs you made.
4. Revisit production-readiness topics whenever the project architecture changes.

## Contents

- [C# foundations](#1-c-foundations)
- [ASP.NET Core](#2-aspnet-core)
- [Data access](#3-data-access)
- [Testing and quality](#4-testing-and-quality)
- [Production readiness](#5-production-readiness)
- [Suggested portfolio project](#suggested-portfolio-project)
- [Redis cache decision checklist](docs/caching-checklist.md)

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

Practical guide: [Redis Cache Decision Checklist](docs/caching-checklist.md)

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

## Contributing

Useful improvements are welcome. Open an issue or Discussion for roadmap suggestions, or submit a focused pull request that adds a practical checklist, example, or production lesson. Keep additions technology-specific and explain when a recommendation should or should not be used.

## Guiding principle

Prefer small, deployable increments. Every topic should end with working code, tests and a short engineering note describing the trade-offs.

If this roadmap helps you, consider starring the repository so other .NET developers can discover it.

---

Maintained by [Ramazan Musluoğlu](https://github.com/ramazanmusluoglu).
