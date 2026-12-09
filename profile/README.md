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

| Package | Description | Latest |
| :--- | :--- | :--- |
| [`gokoda/core`](https://github.com/gokoda/core) | Services from modules: app lifecycle, config, logs, errors, DDD building blocks, events, money, DI, service discovery | `v0.7.0` |
| [`gokoda/ids`](https://github.com/gokoda/ids) | Stateless, time-ordered, globally unique identifiers | `v0.1.0` |
| [`gokoda/porm`](https://github.com/gokoda/porm) | Light Postgres ORM: typed repositories, persistence records, tables from the models, transactional outbox | `v0.4.0` |
| [`gokoda/plug/pg`](https://github.com/gokoda/plug/tree/main/pg) | Postgres pool, transactions in the context, migrations, advisory locks | `v0.1.1` |
| [`gokoda/plug/redis`](https://github.com/gokoda/plug/tree/main/redis) | Redis behind a small interface, typed cache, idempotency keys, in-memory fake | `v0.1.1` |
| [`gokoda/plug/es`](https://github.com/gokoda/plug/tree/main/es) | Elasticsearch: typed indexes, keyset paging, bulk indexing | `v0.1.1` |
| [`gokoda/plug/pulsar`](https://github.com/gokoda/plug/tree/main/pulsar) | Apache Pulsar: typed producers and consumers, dead-lettering, outbox publisher, in-memory fake | `v0.3.0` |
| [`gokoda/plug/nats`](https://github.com/gokoda/plug/tree/main/nats) | NATS JetStream with the Pulsar API: per-key ordering, deduplication, broadcast consumers, in about 50 MB of memory | `v0.2.0` |
| [`gokoda/plug/etcd`](https://github.com/gokoda/plug/tree/main/etcd) | Optional service discovery: servers register by name, clients call `discovery:///payroll`, for where DNS doesn't reach | `v0.1.0` |
| [`gokoda/plug/events`](https://github.com/gokoda/plug/tree/main/events) | Which topic each domain event goes to and how it is encoded (JSON or a protobuf envelope) | `v0.1.0` |
| [`gokoda/plug/http-server`](https://github.com/gokoda/plug/tree/main/http-server) | HTTP APIs on net/http: route groups with middleware, error-returning handlers, generated OpenAPI 3.1, health endpoints, discovery registration | `v0.3.0` |
| [`gokoda/plug/http-client`](https://github.com/gokoda/plug/tree/main/http-client) | Typed JSON calls with safe retries, request ID propagation and `discovery://` URLs | `v0.2.0` |
| [`gokoda/plug/grpc-server`](https://github.com/gokoda/plug/tree/main/grpc-server) | gRPC services with request IDs, logging, recovery, error mapping and discovery registration | `v0.2.0` |
| [`gokoda/plug/grpc-client`](https://github.com/gokoda/plug/tree/main/grpc-client) | gRPC connections with deadlines, retries, error mapping and `discovery:///` targets | `v0.2.0` |
| [`gokoda/plug/telemetry`](https://github.com/gokoda/plug/tree/main/telemetry) | OpenTelemetry setup: OTLP traces and metrics, trace IDs in logs | `v0.2.0` |

[`gokoda/examples`](https://github.com/gokoda/examples) shows them together: payroll, search and bank services with Postgres, Redis, Elasticsearch, and Pulsar or NATS.

---

### Quick Start

Install only what your service needs:

```bash
go get github.com/gokoda/core@latest github.com/gokoda/porm@latest github.com/gokoda/plug/nats@latest
```

```go
gokoda.New("payroll").
	Modules(pg.Module(), porm.Module(porm.WithRepo[payrun.PayRun](), porm.WithRelay()), nats.Module(nats.WithPublisher(""))).
	Start()
```
