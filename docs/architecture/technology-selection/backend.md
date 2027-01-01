# Backend Language and Framework

🇬🇧 English | [🇹🇷 Türkçe](backend.tr.md)

This document covers which language and HTTP framework a new backend is written in. The stack has three options: **Go with chi**, **TypeScript with Hono** and **Java with Spring Boot**. The choice depends on project scale, on what the team already knows, on how tight the server resources are, and on how enterprise-like and long-lived the project is. Java is the last option, not the starting point. API design rules are the same whichever stack is chosen: see [REST API Design Guide](../../api/rest/rest-api-design.md).

## Summary by scale

| Scale | Choice | Why (one line) |
| --- | --- | --- |
| Small, resource-constrained | Go + chi | Single small binary, low memory, fast startup; fits a cheap VPS, edge or IoT device |
| Small, resources not a concern | TypeScript + Hono | Fastest to write; one language with the React frontend |
| Medium | TypeScript + Hono (Go + chi when resources or performance matter) | Good productivity for one team; Go when cost per request or memory becomes a constraint |
| Large, enterprise, long-lived | Java + Spring Boot | Mature ecosystem for security, transactions, integrations and many teams over many years |

## Default choice and why

- **Team experience comes first.** If the team already runs one of these three well in production, that is a strong reason to keep it, even when the table points elsewhere. The rules below decide when the team has no clear strength, or when a hard limit (memory, startup, device) rules the familiar option out.
- **Small projects start with Go + chi when resources are tight.** A Go service compiles to one static binary, uses little memory at idle and starts almost instantly. Many small processes fit on a single cheap VPS. The same code also builds for ARM boards and edge devices: a binary runs on one operating system and CPU type, so build one per target with `GOOS` and `GOARCH`. Set `CGO_ENABLED=0` to be sure the binary is static. chi is a thin router on top of the standard `net/http` package, so there is little framework to learn and little to upgrade. Since Go 1.22 `net/http` itself matches methods and path parameters (`GET /orders/{id}`), so a very small service may not need chi; chi still helps with middleware and route groups.
- **When resources are not a concern, TypeScript + Hono is the default.** This also holds for medium projects. The frontend is already TypeScript (React + Vite, see [frontend.md](frontend.md)), so one language covers the whole product, types and validation schemas can be shared, and one developer can move between frontend and backend. Hono is small, built on Web Standard `Request`/`Response`, and runs on Node.js, Bun, Deno and edge runtimes.
- **Java + Spring Boot is the last option.** It is chosen only when the project is large, enterprise-style, important and expected to live for many years, and that nature justifies the heavier runtime and the larger codebase. It is not chosen because "it is the safe choice".
- **One language per product.** Do not mix stacks inside one modular monolith. A second language appears only when a module is split into its own service for a proven reason (see [architecture-style.md](architecture-style.md)).

Whichever stack is chosen, every backend provides the same baseline:

- If there is an OpenAPI contract (recommended, not required), it matches the real behavior.
- Server-side validation of every input (body, query, path, header).
- Structured (JSON) logs with a trace ID on every request.
- Liveness and readiness endpoints for the container platform.
- Versioned database migrations that run on deploy.
- Configuration through environment variables; no secrets in the image.
- Graceful shutdown: stop accepting requests, finish in-flight work, then exit.
- A Docker image built in CI and deployed with Docker Compose (see [deployment.md](deployment.md)).

## Options

### Go + chi

- **When to choose it:** small or medium projects where RAM, CPU or cost is a real limit: a cheap VPS, many small services on one host, edge or IoT devices, CLI-like workers, high-throughput endpoints.
- **Signals:** the target host has little memory; the service must start fast or run as many instances; the workload has many concurrent connections and also real CPU work (Node.js handles I/O-heavy work well too, so I/O alone is not a reason); the deliverable should be a single binary with no runtime to install.
- **Trade-offs:** more code by hand for things other ecosystems give for free (validation, ORM-like mapping, admin tooling). Error handling is explicit and verbose. No shared types with the TypeScript frontend; the OpenAPI contract is the bridge. chi gives routing and middleware only; database access (e.g. `database/sql`, `pgx`, `sqlc`), validation and config are chosen separately and must be standardized per project.
- **What it costs to run:** the lowest of the three. A small Docker image (often a distroless or scratch base), low idle memory, no JIT warm-up.

### TypeScript + Hono

- **When to choose it:** small projects where resources are not a concern, and medium projects by default: products, SaaS, panels and their APIs built by one team.
- **Signals:** the team already writes the React frontend in TypeScript; speed of delivery matters more than memory per instance; types or Zod schemas should be shared between client and server.
- **Trade-offs:** Hono is a small web framework: routing, middleware and helpers, not a full stack; ORM, validation, background jobs and DI are chosen by the project (keep the choice the same across projects). The npm dependency tree is large and needs regular updates and audits. CPU-heavy work blocks the event loop and must move to worker threads or a separate worker process. Runtime type safety exists only where input is validated.
- **What it costs to run:** moderate. A Node.js process uses noticeably more memory than a Go binary but far less than a typical JVM service. Images are larger because of `node_modules` unless the build bundles the code.

### Java + Spring Boot

- **When to choose it:** large, enterprise-style, important, long-lived projects: several teams, complex domain rules, heavy integration with other enterprise systems, strict security and audit requirements.
- **Signals:** the domain needs mature transaction management, Spring Security, batch processing or many standard integrations; the project will be maintained by changing teams for many years; the organization already runs and hires for the JVM.
- **Trade-offs:** the heaviest option: more memory, slower startup, more configuration and more "magic" through annotations and auto-configuration. In return it has the most complete ecosystem of the three. Long-lived does not mean upgrade-free: Java LTS releases are supported for years, but each Spring Boot minor version gets open source updates for only about 13 months, so plan a regular upgrade or pay for extended support. Using it for a small project adds cost without benefit.
- **What it costs to run:** the highest. JVM services need more RAM per instance and take longer to start; tuning heap size inside containers is part of the work. A GraalVM native image starts much faster and uses less memory, but builds are slower and reflection and dynamic features need extra configuration. Virtual threads solve a different problem: they let one instance handle more blocking I/O at once; they do not make startup or CPU work faster.

## Measured example

The same tiny API (`GET /orders/{id}` returns JSON) was written three ways and run on one laptop (Apple Silicon, macOS, January 2027). The values are the median of 5 runs.

| Stack | First answer after start | Memory when idle | Build output |
| --- | --- | --- | --- |
| Go 1.24 + chi | 8 ms | 10 MB | 5.7 MB binary, nothing else needed |
| Node.js 22 + Hono | 49 ms | 56 MB | 0.1 MB bundle, plus Node.js |
| Java 25 + Spring Boot 4.2 | 0.9 s | 267 MB | 20 MB jar, plus a JVM |

Read this as an order, not as a promise. A real service adds a database pool, libraries and caches, and the JVM ran with its default heap settings, which depend on the machine. It says nothing about requests per second. Measure your own service before you decide on numbers.

## Outside the three options

- **Python:** choose it when the core of the product is machine learning or data libraries. Keep it as a separate service next to the main backend.
- **C# and ASP.NET Core:** a good match for the same place as Spring Boot when the organization already works with .NET.
- **NestJS:** an option when a TypeScript team wants a full framework with modules and dependency injection instead of choosing each part.

Each extra stack needs its own build, updates and knowledge, so add one only for a clear reason.

## Example scenarios

These are example scenarios that show how the decisions apply. They are not real projects.

| Scenario | Scale | Constraints | Choice | Why |
| --- | --- | --- | --- | --- |
| Home sensor gateway on a single-board computer | Small | Little RAM, ARM device, must run unattended | **Go + chi** | One binary, cross-compiled for ARM, small memory footprint |
| B2B SaaS for appointment scheduling | Medium | One team, moderate traffic, React frontend | **TypeScript + Hono** | Default for medium; shared types speed up feature work |
| Multi-tenant monitoring agent ingestion on low-cost hosts | Medium | High request rate, cost per instance matters | **Go + chi** | Resources and performance matter more than shared types |
| Insurance policy and claims platform | Large | Several teams, long lifespan, many enterprise integrations, audits | **Java + Spring Boot** | The enterprise nature justifies the heavier stack |

## When to move to the next tier

Changing the language of a running product is expensive. Move only on clear signals, and move module by module, never as a rewrite of everything at once.

- **Hono → Go (same scale):** memory or CPU per instance is the main cost driver on the bill; p95 latency is dominated by CPU work in the Node.js process; the service must run on a smaller host than it does today. First try the cheap fixes: fix slow queries, move CPU work to worker threads, run more than one process. Path: split the hot module behind the same OpenAPI contract, rewrite it in Go + chi, route traffic to it, keep the rest in TypeScript.
- **Hono or Go → Spring Boot:** the project has grown into several teams, the domain needs enterprise features (complex transactions, batch jobs, standard enterprise integrations), and the project is expected to live for many years. Path: new bounded modules are written in Spring Boot; existing modules move only when they need substantial change anyway.
- **Not a reason to move:** a framework's popularity, a single slow query (fix the query; see [database.md](database.md)), or a wish to "be ready for scale" before any measurement shows the need.

## Anti-patterns

- Choosing a stack nobody on the team has run in production because a benchmark looks good.
- Choosing Spring Boot for a small or medium project because it is "the enterprise default".
- Mixing two backend languages inside one modular monolith.
- Rewriting a working service in another language without a measured reason.
- Running CPU-heavy work (image processing, large report generation) on the Node.js event loop.
- Leaving library choices (ORM, validation, logging) open per developer instead of fixing them per project.
- Treating chi or Hono as a full framework and then building an ad-hoc framework on top of them in every project.
- Skipping input validation in TypeScript because "the types already say so".
