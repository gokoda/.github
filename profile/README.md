# gokoda

**High-velocity, modular Go packages for monoliths and microservices.**

`gokoda` provides lightweight, production-ready building blocks designed to eliminate backend boilerplate without locking you into a rigid framework. Pick only the packages you need—whether you are shipping a single-binary service or wiring distributed systems.

---

### Core Principles

* **Modular by default:** Every package lives in its own repository with minimal dependencies and independent semantic versioning.
* **Architecture-agnostic:** Built to fit cleanly into Hexagonal (Ports & Adapters), DDD, CQRS, or straightforward layered services.
* **Idiomatic Go:** Standard library compatible (`context.Context`-first, explicit interfaces, zero magic reflection).
* **Built for speed:** Low allocation overhead, predictable concurrency primitives, and fast developer onboarding.

---

### Packages

| Package | Description | Status |
| :--- | :--- | :--- |
| [`gokoda/ids`](https://github.com/gokoda/ids) | A stateless, time ordered and globally unique identifier generator | `Planned` |
| [`gokoda/plug/nats`](https://github.com/gokoda/plug/tree/main/nats) | NATS JetStream for Gokoda services: the `plug/pulsar` API, per-key ordering, deduplication, in about 50 MB of memory | `Unreleased` |

*(Update the rows above as you publish your initial repositories.)*

---

### Quick Start

Install only what your service needs:

```bash
go get [github.com/gokoda/](https://github.com/gokoda/)<package>@latest
