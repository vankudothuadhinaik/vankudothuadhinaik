# Adhi Naik

![Static engineering portfolio banner](./assets/profile-header.svg?v=1)

**Backend engineering · Data engineering · C++ systems**<br>
Integrated M.Tech student in Mathematics & Computing at IIT (ISM) Dhanbad · Expected graduation: **May 2027**

[Portfolio](https://vankudothuadhinaik.github.io/vankudothuadhinaik/) · [LinkedIn](https://www.linkedin.com/in/vankudothuadhinaik/) · [All repositories](https://github.com/vankudothuadhinaik?tab=repositories)

I build backend services, data pipelines, developer tools, and systems software. My work emphasizes clear state models, input validation, failure handling, reproducible tests, and evidence for performance or security claims.

## Featured work

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Low-Latency Matching Engine](https://github.com/vankudothuadhinaik/low-latency-matching-engine) | Price-time order matching, indexed cancellation, bounded event flow, sanitizers, and workload-based benchmarks | C++20 · CMake |
| [RepoPilot](https://github.com/vankudothuadhinaik/RepoPilot) | Local code indexing, evidence-linked search, Python symbol extraction, API, MCP tools, and dashboard | Python · SQLite · FastAPI · React |
| [AWS Iceberg Lakehouse](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline) | Replayable synthetic events, schema checks, quarantine, table rebuilds, and query examples | Python · PySpark · Iceberg · AWS |
| [FluxQueue](https://github.com/vankudothuadhinaik/FluxQueue) | Durable jobs, tenant isolation, leases, retries, idempotency, and dead-letter handling | Python · FastAPI · PostgreSQL |
| [Event Window Engine](https://github.com/vankudothuadhinaik/event-window-engine) | Event-time tumbling windows, watermarks, lateness, exact decimal sums, and local checkpoint recovery | Python · Standard Library |
| [UPI Offline Mesh](https://github.com/vankudothuadhinaik/upi-offline-mesh) | Offline payment simulation with encrypted QR payloads, authenticated bridge messages, and idempotent settlement; demo only | Java · Spring Boot · PostgreSQL |

### Project diagrams

These static diagrams explain project flows; they are not live application screenshots or performance dashboards.

<div align="center">
<img src="./assets/dashboard-matching-engine.svg?v=1" width="49%" alt="Static architecture and feature diagram for the C++ matching engine"/>
<img src="./assets/dashboard-repopilot.svg?v=1" width="49%" alt="Static architecture and feature diagram for RepoPilot code indexing and evidence search"/>
</div>
<div align="center">
<img src="./assets/dashboard-fluxqueue.svg?v=1" width="49%" alt="Static job processing and retry-flow diagram for FluxQueue"/>
<img src="https://raw.githubusercontent.com/vankudothuadhinaik/aws-lakehouse-pipeline/main/docs/architecture.svg" width="49%" alt="Static data-flow architecture diagram for the AWS Iceberg Lakehouse"/>
</div>

## More projects

| Project | Focus |
| --- | --- |
| [DataPulse Analytics](https://github.com/vankudothuadhinaik/DataPulse-Analytics) | Validated event ingestion, aggregations, database migrations, and a TypeScript dashboard |
| [HealthStream ETL](https://github.com/vankudothuadhinaik/HealthStream-ETL) | Synthetic healthcare ETL with normalization, deduplication, validation, and quality reporting |
| [Uptime Sentinel](https://github.com/vankudothuadhinaik/uptime-sentinel) | HTTP checks, worker coordination, incident history, and status pages |
| [India AQI Forecasting](https://github.com/vankudothuadhinaik/india-aqi-forecasting) | Time-series forecasting evaluated chronologically against reproducible baselines |
| [React Task Manager](https://github.com/vankudothuadhinaik/react-task-manager) | Accessible task management, client-side persistence, filtering, and UI tests |

## Open-source work

Merged contributions include a CPython free-threaded garbage collector fix, a Windows multiprocessing pickling fix in `chunklet-py`, and Java MCP server fixes for JSON validation, JMX cleanup, JVM detection, and installer behavior.

- [CPython #160707](https://github.com/python/cpython/pull/160707) — fix garbage-collector traversal in free-threaded builds.
- [chunklet-py #107](https://github.com/speedyk-005/chunklet-py/pull/107) — fix Windows multiprocessing pickling with regression tests.
- [jvm-mcp #236](https://github.com/oscarbol09/jvm-mcp/pull/236) — reject invalid JSON controls, escapes, and duplicate keys.
- [jvm-mcp #240](https://github.com/oscarbol09/jvm-mcp/pull/240) — preserve JMX failure causes and safely clean up partial connections.
- [jvm-mcp #401](https://github.com/oscarbol09/jvm-mcp/pull/401) · [#402](https://github.com/oscarbol09/jvm-mcp/pull/402) · [#403](https://github.com/oscarbol09/jvm-mcp/pull/403) — improve JVM diagnostics and Windows installer handling.

**Open upstream pull requests:** [speedate #115](https://github.com/pydantic/speedate/pull/115), [pytest #15536](https://github.com/pytest-dev/pytest/pull/15536), [mio #2064](https://github.com/tokio-rs/mio/pull/2064), and [CPython #160714](https://github.com/python/cpython/pull/160714). Maintainers have not merged these yet.

## Skills and tools

- **Languages:** Python, C++20, Java, TypeScript/JavaScript, Rust, SQL
- **Backend and data:** FastAPI, Spring Boot, PostgreSQL, SQLite, ETL, event processing, PySpark, Apache Iceberg
- **Systems:** concurrency, queues, state machines, profiling, sanitizers, benchmarking
- **Engineering tools:** GitHub Actions, Docker, CMake, pytest, unittest, Terraform, React

## Current focus

Improving Python data engineering and backend reliability projects, contributing targeted fixes upstream, and documenting each project with reproducible checks and clear limitations.

---

*Project descriptions reflect repository code and documentation. Demo and benchmark claims are limited to the evidence linked in each repository.*
