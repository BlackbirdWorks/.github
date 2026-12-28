<p align="center">
  <img src="./logo.svg" alt="BlackbirdWorks logo" width="72" height="72" />
</p>

<h1 align="center">BlackbirdWorks</h1>

<p align="center">
  <strong>Fast, self-hosted Go &amp; Rust infrastructure and developer tools.</strong>
</p>

<p align="center">
  <a href="https://blackbirdworks.dev/"><img src="https://img.shields.io/badge/Portfolio-blackbirdworks.dev-4338ca?style=flat-square" alt="Portfolio: blackbirdworks.dev" /></a>
  <a href="https://www.linkedin.com/in/andrew-bishop-11721562/"><img src="https://img.shields.io/badge/LinkedIn-Andrew%20Bishop-0a66c2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>
  <a href="https://buymeacoffee.com/andrewbishr"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-d97706?style=flat-square&amp;logo=buymeacoffee&amp;logoColor=white" alt="Buy Me a Coffee" /></a>
  <img src="https://img.shields.io/badge/License-MIT-0e7490?style=flat-square" alt="License: MIT" />
</p>

---

## Flagship Projects

### [gopherstack](https://github.com/BlackbirdWorks/gopherstack) — `v1.10.10` · Go
**[Live Docs](https://gopherstack.blackbirdworks.dev/)** · **[Go Reference](https://pkg.go.dev/github.com/blackbirdworks/gopherstack)**

Lightweight, in-memory multi-cloud emulator in a single Go binary covering **266 cloud services** across AWS, Azure, GCP, and OCI (`10,400+` audited parity entries). Includes real cross-service event pipelines (DynamoDB Streams to Lambda, SNS to SQS fan-out, EventBridge Scheduler &amp; Pipes), a built-in web dashboard, named state snapshots, an optional desktop app, and a native MCP server for AI assistants.

### [semaphore](https://github.com/BlackbirdWorks/semaphore) — `v1.16.0` · Go
**[Live Docs](https://semaphore.blackbirdworks.dev/)**

Self-hosted, cloud-native feature flag relay proxy and embeddable Go evaluation engine built on [OpenFeature](https://openfeature.dev/) and the OFREP protocol. Supports S3 and local file flag stores, Valkey dynamic segments and usage export, wire compatibility with GO Feature Flag providers, and a vendored rules engine.

### [semaffore](https://github.com/BlackbirdWorks/semaffore) — `v0.4.0` · Rust
**[Live Docs](https://semaffore.blackbirdworks.dev/)**

Fast, self-hosted Rust feature flag relay proxy targeting parity with Semaphore (`v1.16.0` baseline). Reads YAML flag sets, flags, and segments from S3 or local files, resolves dynamic segments from Valkey, and serves OpenFeature OFREP with opt-in change streams, OpenTelemetry observability, and signed distroless container images.

---

## Libraries, CLIs &amp; Apps

| Project | Language | Latest | Links | Summary |
| --- | --- | --- | --- | --- |
| **[huma-middleware](https://github.com/BlackbirdWorks/huma-middleware)** | Go | `v0.7.0` | [Docs](https://blackbirdworks.dev/docs/huma-middleware/) · [pkg.go.dev](https://pkg.go.dev/github.com/blackbirdworks/huma-middleware) | Router-agnostic Huma v2 middleware across 10 focused packages: zero-`otelhttp` OpenTelemetry tracing, `log/slog` logging, access logs, recovery, compression, Prometheus metrics, CORS, `nosniff`, ETag, and `cleanpath`. |
| **[toolkit](https://github.com/BlackbirdWorks/toolkit)** | Go | `v0.2.5` | [Docs](https://blackbirdworks.dev/docs/toolkit/) · [pkg.go.dev](https://pkg.go.dev/github.com/blackbirdworks/toolkit) | Single Go Kong CLI and 14 composite GitHub Actions replacing duplicated CI scripts across BlackbirdWorks repos (sharding, coverage, fuzzing, Go/Rust PGO, SBOM checks, and verified releases). |
| **[gopowerwall](https://github.com/BlackbirdWorks/gopowerwall)** | Go | `v0.2.12` | [Docs](https://blackbirdworks.dev/docs/gopowerwall/) · [Releases](https://github.com/BlackbirdWorks/gopowerwall/releases) | Idiomatic Go port of `pypowerwall` (tracking `v0.27.0` / Proxy `t117`) for Tesla Energy Gateways with Local LAN, TEDAPI WiFi, RSA-signed `v1r`, Cloud, Fleet API, and `GET /event` storm-watch status. |
| **[loki-prune](https://github.com/BlackbirdWorks/loki-prune)** | Go | `v1.2.7` | [Docs](https://blackbirdworks.dev/docs/loki-prune/) · [Releases](https://github.com/BlackbirdWorks/loki-prune/releases) | Automated storage-quota rotator and streaming `zstd`/`gzip` compressor for Grafana Loki, coordinating `POST /flush` in stateless polling or real-time `fsnotify` mode. |
| **[gocover-cobertura](https://github.com/BlackbirdWorks/gocover-cobertura)** | Go | `v2.1.1` | [Docs](https://blackbirdworks.dev/docs/gocover-cobertura/) · [pkg.go.dev](https://pkg.go.dev/github.com/blackbirdworks/gocover-cobertura) | Maintained fork converting `go test -coverprofile` output to Cobertura XML for CI reports in GitHub Actions, GitLab CI, and Jenkins. |
| **[Black Screen White Noise](https://github.com/BlackbirdWorks/bswn-cast-receiver)** | JavaScript | `v1.0.1` | [Google Play](https://play.google.com/store/apps/details?id=com.blackbird7181.bswn) | Android &amp; Android TV white-noise sleep app paired with the open-source `bswn-cast-receiver` Google Cast Web Receiver (Web Audio `Gapless5` looping &amp; Screen Wake Lock). |

---

## Engineering Principles

1. **Single-Binary Efficiency** — Compact, self-contained binaries with minimal runtime overhead and fast startup.
2. **Open Protocols &amp; Wire Compatibility** — Built around AWS/Azure/GCP/OCI SDK protocols, OpenFeature OFREP, OpenTelemetry, Cobertura XML, and router-agnostic Huma interfaces.
3. **Self-Hosted Pragmatism** — Clear diagnostics, lean configuration, and predictable operation on local workstations, CI pipelines, and containers.

---

## Documentation &amp; Links

- **Portfolio:** [blackbirdworks.dev](https://blackbirdworks.dev/)
- **Flagship Docs:** [gopherstack.blackbirdworks.dev](https://gopherstack.blackbirdworks.dev/) · [semaphore.blackbirdworks.dev](https://semaphore.blackbirdworks.dev/) · [semaffore.blackbirdworks.dev](https://semaffore.blackbirdworks.dev/)
- **Connect:** [GitHub](https://github.com/BlackbirdWorks) · [LinkedIn](https://www.linkedin.com/in/andrew-bishop-11721562/) · [Buy Me a Coffee](https://buymeacoffee.com/andrewbishr)
