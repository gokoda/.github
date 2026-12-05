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
| [`gokoda/bus`](https://github.com/gokoda/bus) | In-process & distributed command/query/event dispatcher | `Planned` |
| [`gokoda/http`](https://github.com/gokoda/http) | Fast HTTP server utilities, middleware, and response helpers | `Planned` |
| [`gokoda/config`](https://github.com/gokoda/config) | Type-safe environment and file configuration loader | `Planned` |
| [`gokoda/log`](https://github.com/gokoda/log) | Structured, zero-allocation logging wrappers | `Planned` |

*(Update the rows above as you publish your initial repositories.)*

---

### Quick Start

Install only what your service needs:

```bash
go get [github.com/gokoda/](https://github.com/gokoda/)<package>@latest
