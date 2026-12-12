<div align="center">

![Adhi Naik — Backend, Data and Systems Engineering](./assets/profile-header-v2.svg)

**Backend · Data Engineering · Systems**<br>
Integrated M.Tech, Mathematics & Computing · IIT (ISM) Dhanbad · **Expected 2027**

[Portfolio](https://vankudothuadhinaik.github.io/vankudothuadhinaik/) · [LinkedIn](https://www.linkedin.com/in/vankudothuadhinaik/) · [All repositories](https://github.com/vankudothuadhinaik?tab=repositories)

</div>

I build and study software where correctness and reliability matter: backend services, data pipelines, developer tools, and systems code. My work emphasizes explicit state, failure handling, reproducible tests, and evidence that can be inspected in the repository.

## Featured work

| Project | What it demonstrates | Try it |
| --- | --- | --- |
| [RepoPilot](https://github.com/vankudothuadhinaik/RepoPilot) · Python, FastAPI, SQLite, React, MCP | Local code indexing and evidence-linked search, including Python symbol extraction, APIs, MCP tools, and a dashboard. | [Live search demo](https://repopilot-demo.onrender.com) |
| [RaftFaultLab](https://github.com/vankudothuadhinaik/RaftFaultLab) · Python | Deterministic Raft elections, log replication, majority failover, fault injection, and replayable JSONL traces. | Reproducible local simulation |
| [FluxQueue](https://github.com/vankudothuadhinaik/FluxQueue) · Python, FastAPI, PostgreSQL | Durable multi-tenant job processing with leases, retries, idempotency, and dead-letter handling. | [Live API docs](https://fluxqueue-demo.onrender.com/docs) |
| [Low-Latency Matching Engine](https://github.com/vankudothuadhinaik/low-latency-matching-engine) · C++20, CMake | Price-time order matching, indexed cancellation, bounded event processing, concurrency checks, sanitizers, and workload-based benchmarks. | [Order book in the browser](https://vankudothuadhinaik.github.io/low-latency-matching-engine/) |
| [AWS Iceberg Lakehouse](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline) · Python, PySpark, Iceberg | Replayable synthetic events, schema checks, quarantine paths, table rebuilds, and Athena query examples. The repository distinguishes local validation from cloud deployment. | [Data-quality rules playground](https://vankudothuadhinaik.github.io/aws-lakehouse-pipeline/) |
| [Event Window Engine](https://github.com/vankudothuadhinaik/event-window-engine) · Python | Event-time windows, watermarks, late data, exact decimal sums, and local checkpoint recovery. | [Run it in the browser](https://vankudothuadhinaik.github.io/event-window-engine/) |

The demos are free-tier hosted: the two Render ones sleep when idle, so the first request can take about a minute. The matching-engine page is a JavaScript port and the lakehouse page is a simulation of the Glue rules; each repository says so and tests them against the real implementation.

### Architecture snapshots

The diagrams below explain system structure; they are not production screenshots, live dashboards, or deployment claims.

<p align="center">
  <img src="./assets/dashboard-repopilot.svg?v=2026-12-10" width="49%" alt="RepoPilot indexing and evidence-search architecture" />
  <img src="./assets/dashboard-fluxqueue.svg?v=2026-12-10" width="49%" alt="FluxQueue job processing and retry architecture" />
</p>
<p align="center">
  <img src="./assets/dashboard-matching-engine.svg?v=2026-12-10" width="70%" alt="Matching engine architecture and feature diagram" />
</p>

## Open-source work

These links are pull requests to repositories outside my account. Statuses were checked against GitHub on **13 December 2026**.

### Merged upstream · 11

- **[CPython](https://github.com/python/cpython):** [#160707](https://github.com/python/cpython/pull/160707) — track running function objects in free-threaded garbage collection.
- **[chunklet-py](https://github.com/speedyk-005/chunklet-py):** [#107](https://github.com/speedyk-005/chunklet-py/pull/107) — make the batch wrapper picklable on Windows.
- **[jvm-mcp](https://github.com/oscarbol09/jvm-mcp):** [#236](https://github.com/oscarbol09/jvm-mcp/pull/236), [#238](https://github.com/oscarbol09/jvm-mcp/pull/238), [#239](https://github.com/oscarbol09/jvm-mcp/pull/239), [#240](https://github.com/oscarbol09/jvm-mcp/pull/240), [#241](https://github.com/oscarbol09/jvm-mcp/pull/241), [#242](https://github.com/oscarbol09/jvm-mcp/pull/242), [#401](https://github.com/oscarbol09/jvm-mcp/pull/401), [#402](https://github.com/oscarbol09/jvm-mcp/pull/402), [#403](https://github.com/oscarbol09/jvm-mcp/pull/403) — JVM detection and diagnostics, JMX error handling, JSON parsing, installer behavior, and opt-in inspection.

### Awaiting maintainer review · 3

- [pytest-dev/pytest #15536](https://github.com/pytest-dev/pytest/pull/15536) — fix assertion summary width calculation.
- [tokio-rs/mio #2064](https://github.com/tokio-rs/mio/pull/2064) — preserve poll timeout across registry wakes.
- [python/cpython #160714](https://github.com/python/cpython/pull/160714) — propagate `InterruptedError` from kqueue wait. An LGTM comment reports macOS testing; the PR remains open.

### Closed without merge · 4

- [python/cpython #160703](https://github.com/python/cpython/pull/160703) — monitoring callback errors from `for` loops.
- [python/cpython #163082](https://github.com/python/cpython/pull/163082) — clamp correlation coefficients to their documented range.
- [rbspy/read-process-memory #26](https://github.com/rbspy/read-process-memory/pull/26) — FreeBSD short remote-read test coverage.
- [pydantic/speedate #115](https://github.com/pydantic/speedate/pull/115) — preserve timezone offset seconds; closed by maintainers after equivalent work landed in [#116](https://github.com/pydantic/speedate/pull/116).

## More projects

| Project | Focus |
| --- | --- |
| [DataPulse Analytics](https://github.com/vankudothuadhinaik/DataPulse-Analytics) | Retry-safe event ingestion, aggregation APIs, versioned migrations, and a TypeScript dashboard |
| [HealthStream ETL](https://github.com/vankudothuadhinaik/HealthStream-ETL) | Synthetic healthcare data normalization, deduplication, validation, and quality reporting |
| [Uptime Sentinel](https://github.com/vankudothuadhinaik/uptime-sentinel) | HTTP monitoring, coordinated workers, incident history, and status pages |
| [UPI Offline Mesh](https://github.com/vankudothuadhinaik/upi-offline-mesh) | Offline payment simulation; explicitly a demo, not a real payment system |
| [India AQI Forecasting](https://github.com/vankudothuadhinaik/india-aqi-forecasting) | Time-series forecasting with chronological evaluation and reproducible baselines |
| [React Task Manager](https://github.com/vankudothuadhinaik/react-task-manager) | Accessible task management, local persistence, filtering, and UI tests |

## Technical toolkit

**Languages:** Python, C++20, Java, TypeScript/JavaScript, Rust, SQL<br>
**Backend & data:** FastAPI, Spring Boot, PostgreSQL, SQLite, ETL, event processing, PySpark, Apache Iceberg<br>
**Systems:** concurrency, queues, state machines, profiling, sanitizers, benchmarking<br>
**Engineering:** GitHub Actions, Docker, CMake, pytest, unittest, Terraform, React

## Current focus

Building stronger Python data-engineering and backend-reliability work, and contributing focused, reviewable fixes to upstream projects.

---

Project descriptions link to their source repositories. Security, deployment, test, and benchmark claims should be read in the context and evidence provided by each project.
