<div align="center">

<img src="./hero.svg?v=4" width="100%" alt="Animated midnight-glass hero for Adhi Naik, systems and backend engineer"/>

**BACKEND & SYSTEMS ENGINEERING · DEVELOPER TOOLS · RELIABILITY · OPEN SOURCE**

Integrated M.Tech candidate in Mathematics & Computing at IIT (ISM) Dhanbad · Expected graduation: May 2027

[PROJECTS](#project-table) · [ENGINEERING PRINCIPLES](#engineering-principles) · [OPEN SOURCE](#open-source) · [PORTFOLIO](https://vankudothuadhinaik.github.io/vankudothuadhinaik/) · [CONTACT](#connect)

</div>

---

<img src="./about-life.svg?v=3" width="100%" alt="What I build and engineering interests"/>

<img src="./stack.svg?v=3" width="100%" alt="Animated orbiting technology stack and skills"/>

<img src="./id-dashboard.svg?v=3" width="100%" alt="Animated engineering ID badge and featured repository dashboard"/>

---

## PROJECT TABLE

<table>
<tr><th>Project</th><th>What it demonstrates</th><th>Stack</th></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/RepoPilot">RepoPilot</a></td><td>Local code indexing, evidence-grounded search, API and dashboard</td><td>Python · SQLite · React</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline">AWS Iceberg Lakehouse</a></td><td>Versioned event validation, quarantine, reproducible full rebuilds, and queryable Iceberg tables</td><td>Python · PySpark · AWS Glue · Iceberg · Terraform</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/event-window-engine">Event Window Engine</a></td><td>Event-time tumbling windows, watermarks, late data, and checkpoint recovery</td><td>Python · Standard Library</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/FluxQueue">FluxQueue</a></td><td>Durable jobs, cross-process metrics, leases, idempotency, retries and dead-letter handling</td><td>FastAPI · PostgreSQL</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/DataPulse-Analytics">DataPulse Analytics</a></td><td>Event ingestion, aggregation, migrations and dashboard</td><td>FastAPI · PostgreSQL · React</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/HealthStream-ETL">HealthStream ETL</a></td><td>Validated synthetic healthcare ETL with deterministic aggregation and quality reporting</td><td>Python · Standard Library · unittest · GitHub Actions</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/uptime-sentinel">Uptime Sentinel</a></td><td>Scheduled checks, incidents, worker coordination and status pages</td><td>FastAPI · PostgreSQL</td></tr>
<tr><td><a href="https://github.com/vankudothuadhinaik/Predicting-the-AQI-of-Indian-Cities-Using-Machine-Learning">Indian City AQI Forecasting</a></td><td>Chronological time-series evaluation against reproducible persistence and training-mean baselines</td><td>Python · pandas · scikit-learn</td></tr>
</table>

---

## ENGINEERING PRINCIPLES

<table>
<tr>
<td width="50%" valign="top">

### 01 · Invariants before implementation

Define state transitions, ownership rules, bounds, and idempotency guarantees first. Keep the matching core deterministic and make APIs reject invalid states at their boundaries.

</td>
<td width="50%" valign="top">

### 02 · Failure paths are part of the design

Test retries, timeouts, stale leases, partial failure, duplicate requests, recovery, and cleanup—not only successful requests. Fail closed when safe behavior cannot be established.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Evidence over confident guesses

Prefer source-linked evidence, reproducible tests, versioned data, migration checks, and explicit abstention over claims that cannot be verified. A passing metric must always state its scope.

</td>
<td width="50%" valign="top">

### 04 · Bound trust and resource use

Treat repository content and external inputs as untrusted. Validate paths and payloads, protect credentials, constrain response size and execution time, and keep security boundaries explicit.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 05 · Measure behavior, not headlines

Benchmark real workloads, record environment and compiler settings, inspect distributions and run-to-run variance, and distinguish a local demonstration from production guarantees.

</td>
</tr>
</table>

<div align="center">

**DESIGN → TEST → OBSERVE → IMPROVE**

</div>

---

## PROJECT DEEP DIVES

<sub>SYSTEMS · DEVELOPER TOOLS · JOB PROCESSING · RELIABILITY · CLOUD DATA · PAYMENTS</sub>

### 01 — LOW-LATENCY MATCHING ENGINE

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-matching-engine.svg" width="100%" alt="Matching engine dashboard illustration showing the bid/ask book, price-time matching, and event pipeline"/>

A C++20 limit-order-book prototype with price-time priority, full and partial fills, indexed cancellation, order-ID lookup, and a bounded single-producer/single-consumer event path. The matching core is deliberately single-threaded; concurrency is isolated at the event boundary.

**STACK** &nbsp; C++20 · CMake · SPSC queue · Sanitizers · Benchmarks

**VERIFICATION** &nbsp; The repository's CI includes Release tests, a Debug AddressSanitizer/UndefinedBehaviorSanitizer run, cancellation-heavy workloads, and multi-workload benchmark artifacts. Throughput and latency depend on the measured environment; the README documents the workload and interpretation limits.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/low-latency-matching-engine) · [CI &amp; artifacts ↗](https://github.com/vankudothuadhinaik/low-latency-matching-engine/actions) · [BENCHMARK METHODOLOGY ↗](https://github.com/vankudothuadhinaik/low-latency-matching-engine/blob/main/docs/BENCHMARKING.md)

---

### 02 — RepoPilot

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-repopilot.svg" width="100%" alt="RepoPilot dashboard showing repository indexing, code search, source-line evidence, and grounded answers"/>

RepoPilot indexes local codebases and combines incremental indexing, Python symbol extraction, conservative cross-language import/include edges, SQLite FTS5 retrieval, line-addressable evidence, an API, optional MCP tools, and a React dashboard.

**STACK** &nbsp; Python · SQLite/FTS5 · FastAPI · MCP · React · TypeScript

**VERIFICATION** &nbsp; CI exercises Python 3.11/3.12, the offline single- and multi-repository evaluation suites, repository performance benchmarks, Windows file-safety tests, frontend browser tests, Docker/authentication smoke tests, CodeQL, and the optional MCP import. The 41-case evaluation still needs independent second-person review (tracked in [RepoPilot issue #33](https://github.com/vankudothuadhinaik/RepoPilot/issues/33)); structural citation checks do not prove semantic entailment. Live-provider evaluation is optional and separate from ordinary CI.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/RepoPilot) · [CI &amp; EVALUATION ARTIFACTS ↗](https://github.com/vankudothuadhinaik/RepoPilot/actions) · [EVALUATION LIMITS ↗](https://github.com/vankudothuadhinaik/RepoPilot/blob/main/docs/evaluation.md)

---

### 03 — FLUXQUEUE

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-fluxqueue.svg" width="100%" alt="FluxQueue pipeline showing API submission, durable PostgreSQL state, leased workers, retries, and dead-letter outcomes"/>

A durable job-processing platform built around validated job submission, tenant-scoped API keys, idempotency, PostgreSQL persistence, leases and heartbeats, stale-token fencing, bounded retries, terminal dead-letter state, and payload-free worker logs.

**STACK** &nbsp; Python · FastAPI · SQLAlchemy · PostgreSQL · Alembic · Docker

**VERIFICATION** &nbsp; Main CI and the documented manual smoke workflow cover database migrations, worker execution, lease/concurrency behavior, API authentication, and container startup. Merged PR [#20](https://github.com/vankudothuadhinaik/FluxQueue/pull/20) bounds handler waiting to 30 seconds by default and limits unresolved handler threads to eight per worker process; a timed-out thread may continue running until it exits, so side-effecting handlers must be idempotent. The PR's lint, formatting, unit/API, PostgreSQL concurrency, dependency-audit, CodeQL, and container checks passed. The free-tier hosted endpoint may sleep and has no production availability guarantee. Treat the demo as a portfolio demonstration, not an uptime commitment.

Merged PR [#32](https://github.com/vankudothuadhinaik/FluxQueue/pull/32) persists queue counters and processing-time summaries in PostgreSQL, so API metrics include work completed by separate worker processes and survive restarts. Counter updates share the job-state transaction; 64 stable shards reduce write contention. CI, PostgreSQL integration, security, CodeQL, and CodeScene checks passed.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/FluxQueue) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/FluxQueue/actions) · [API DEMO ↗](https://fluxqueue-api.onrender.com/docs)

---

### 04 — UPTIME SENTINEL

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/uptime-sentinel/main/docs/images/architecture.svg" width="100%" alt="Uptime Sentinel monitoring architecture with API, worker, PostgreSQL, and controlled egress"/>

A FastAPI service for scheduled HTTP/HTTPS checks, latency and failure history, incident open/update/recovery, a read-only public status page, and a PostgreSQL-backed worker using shared leases and fencing.

**STACK** &nbsp; Python · FastAPI · PostgreSQL · SQLAlchemy · Docker Compose

**VERIFICATION** &nbsp; PRs [#16](https://github.com/vankudothuadhinaik/uptime-sentinel/pull/16), [#18](https://github.com/vankudothuadhinaik/uptime-sentinel/pull/18), and [#19](https://github.com/vankudothuadhinaik/uptime-sentinel/pull/19) are merged. PR #16 fences expired worker leases before result persistence or rescheduling. PR #18 moves blocking DNS validation off the event loop, bounds it by the monitor-check deadline and a five-second ceiling, and limits concurrent resolver threads. PR #19 applies bounded DNS validation to monitor creation and URL updates, returning 503 on resolver-capacity exhaustion and 504 on timeout. The recorded CI for #18 and #19 passed lint, formatting, typing, tests, PostgreSQL concurrency, migrations, local proxy security integration, production Compose validation, and Compose smoke checks. The optional external controlled-proxy suite remains skipped; production egress security is not certified. Paid hosting and production readiness are out of scope.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/uptime-sentinel) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/uptime-sentinel/actions) · [VERIFICATION REPORT ↗](https://github.com/vankudothuadhinaik/uptime-sentinel/blob/main/VERIFICATION_REPORT.md) · [RELEASE CHECKLIST ↗](https://github.com/vankudothuadhinaik/uptime-sentinel/blob/main/RELEASE_CHECKLIST.md)

---

### 05 — UPI OFFLINE MESH

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-upi-mesh.svg" width="100%" alt="UPI Offline Mesh prototype showing encrypted QR payloads, verification, and simulated reconciliation"/>

An offline-payment prototype exploring encrypted QR payloads, AES-GCM authenticated encryption, RSA-PSS signatures, duplicate/replay protection, and idempotent settlement once a message reaches the simulated gateway.

**STACK** &nbsp; Java 17 · Spring Boot · Cryptography · PostgreSQL · Flyway

**SCOPE &amp; VERIFICATION** &nbsp; The repository implements a backend settlement gateway, QR payment simulation, and server-side store-and-forward/mesh simulation. Operator routes use a configured demo key; bridge ingestion uses per-node HMAC credentials, timestamps, and Redis-backed replay checks. These controls do not provide end-user identity, per-account authorization, secure device enrollment, or independent security assurance. Native Bluetooth LE/Wi-Fi Direct transport, a native Android client, and real payment rails are not implemented. Keep the prototype isolated to local/test use; do not expose it publicly or use it for real payments. Remaining release gates are tracked in [security issue #15](https://github.com/vankudothuadhinaik/UPI_Without_Internet/issues/15). Java CI covers persistence and production-profile behavior, not production payment security.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/UPI_Without_Internet) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/UPI_Without_Internet/actions) · [DEMO VIDEO ↗](https://youtu.be/_jcLwtK2IOU)

---

### 06 — DATAPULSE ANALYTICS

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-datapulse.svg" width="100%" alt="DataPulse Analytics ingestion and aggregation dashboard"/>

A portfolio-scale event analytics demo: validated event ingestion, SQLAlchemy persistence, metrics/top-event aggregation, PostgreSQL migrations, and a React + TypeScript dashboard.

**STACK** &nbsp; Python · FastAPI · Pydantic · SQLAlchemy · PostgreSQL · React · TypeScript

**VERIFICATION** &nbsp; CI runs backend endpoint and payload-validation tests, applies the initial Alembic schema to PostgreSQL, checks migration/model parity, and verifies that production startup does not silently create the schema. Full user authorization, ingestion rate limiting, and broader frontend/API workflows remain future work.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/DataPulse-Analytics) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/DataPulse-Analytics/actions)

### 07 — AWS ICEBERG LAKEHOUSE

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/aws-lakehouse-pipeline/main/docs/architecture.svg" width="100%" alt="AWS Glue batch pipeline from raw JSONL to Iceberg tables, quarantine, Glue Catalog, and Athena"/>

A Python-first cloud data engineering demo that validates synthetic versioned order events, quarantines invalid records and conflicting event IDs, deduplicates exact repeats, and rebuilds Iceberg v2 event-history, current-order, and quality-report tables in AWS Glue.

**STACK** &nbsp; Python · PySpark · AWS Glue 6 · S3 · Apache Iceberg v2 · Glue Catalog · Athena · Terraform

**SCOPE &amp; VERIFICATION** &nbsp; This is a full-snapshot replay demo, not an incremental CDC or production lakehouse. CI [passes](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline/actions/runs/48396774069) Python lint, Terraform validation, and a local PySpark runtime check (5 unique events, 3 current orders, 2 quarantined rows). The check stubs Iceberg catalog writes; the project has not been deployed to AWS.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline/actions) · [DEPLOYMENT &amp; COST NOTES ↗](https://github.com/vankudothuadhinaik/aws-lakehouse-pipeline#deploy-the-aws-demo)

---

### 08 — EVENT WINDOW ENGINE

A dependency-free Python stream-processing prototype for keyed event-time windows, watermark advancement, bounded lateness, duplicate handling, and atomic checkpoint/resume from a local JSONL file.

**STACK** &nbsp; Python 3.11+ · Standard Library · unittest · GitHub Actions

**VERIFICATION** &nbsp; CI [passes](https://github.com/vankudothuadhinaik/event-window-engine/actions/runs/48407609763) Ruff lint/format checks and seven tests, including an end-to-end stop-and-resume CLI run. The checkpoint and outputs are local-file only; the project makes no distributed or production-durability claim.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/event-window-engine) · [CI &amp; TESTS ↗](https://github.com/vankudothuadhinaik/event-window-engine/actions)

---

<details>
<summary><strong>MORE BUILDS — ETL · TIME SERIES · FRONTEND</strong></summary>

### 09 — HEALTHSTREAM ETL

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-healthstream.svg" width="100%" alt="HealthStream ETL pipeline for validating, normalizing, deduplicating, and reporting synthetic encounter data"/>

A standard-library Python ETL pipeline for synthetic healthcare encounter events: input validation, normalization, duplicate handling, deterministic aggregation, and quality reports with row-level rejection reasons.

**VERIFICATION** &nbsp; CI checks the unit suite and sample end-to-end pipeline. Regression tests cover Decimal rounding, malformed CSV, duplicate headers, surplus fields, invalid dates, and clear input-row diagnostics. All data is fabricated; this is not a clinical or billing system.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/HealthStream-ETL) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/HealthStream-ETL/actions)

### 10 — AQI PREDICTION

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-aqi.svg" width="100%" alt="AQI forecasting evaluation chart showing chronological test window and persistence baseline"/>

A time-series forecasting exploration for Indian-city AQI with strict CSV validation, chronological persistence and training-mean baselines, and aggregate/per-series evaluation metrics. The combined evaluation and README update is merged in [PR #8](https://github.com/vankudothuadhinaik/Predicting-the-AQI-of-Indian-Cities-Using-Machine-Learning/pull/8); its tests, baseline runs, notebook checks, dataset checks, and metrics-artifact upload passed CI. Historical ARIMA/SARIMAX/Prophet metrics remain unverified because their original evaluation protocol was not fully documented.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/Predicting-the-AQI-of-Indian-Cities-Using-Machine-Learning) · [BASELINE CI ↗](https://github.com/vankudothuadhinaik/Predicting-the-AQI-of-Indian-Cities-Using-Machine-Learning/actions)

### 11 — TODO LIST MANAGEMENT APPLICATION

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/dashboard-todo-list.svg" width="100%" alt="Todo List Manager interface showing task entry, filters, completion states, and browser-local persistence"/>

A responsive React task manager with accessible controls, active/completed filters, input validation, empty states, and browser-local persistence. It is intentionally a frontend learning project, without a backend or cross-device sync.

[VIEW SOURCE ↗](https://github.com/vankudothuadhinaik/TodoList-Management-Application) · [CI RUNS ↗](https://github.com/vankudothuadhinaik/TodoList-Management-Application/actions)

[SEE ALL PUBLIC REPOSITORIES ↗](https://github.com/vankudothuadhinaik?tab=repositories)

</details>

---

## 3D CONTRIBUTION CITY

<div align="center">

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/profile-3d-contrib/profile-night-rainbow.svg?v=3" width="100%" alt="Three-dimensional GitHub contribution city, refreshed daily by GitHub Actions"/>

<sub>A separate 3D activity visualization, refreshed by GitHub Actions. GitHub’s native contribution graph below the README remains the authoritative yearly total.</sub>

</div>

---

## OPEN SOURCE

**CPython #160707 — MERGED**  
Free-threaded garbage-collector traversal fix and regression coverage. · [Review the contribution ↗](https://github.com/python/cpython/pull/160707)

**CPython #160703 — CLOSED · NOT MERGED**  
Monitoring callback error propagation from `for` loops, with a regression test. Tier-2 runtime coverage was not demonstrated in the available build; the proposal was closed without merge. · [View contribution ↗](https://github.com/python/cpython/pull/160703)

**CPython #163082 — CLOSED · NOT MERGED**

Clamp correlation coefficients to the valid range, with regression coverage. · [View contribution ↗](https://github.com/python/cpython/pull/163082)

**chunklet-py #107 — MERGED**  
Windows multiprocessing pickling fix and regression tests. · [Review the contribution ↗](https://github.com/speedyk-005/chunklet-py/pull/107)

**jvm-mcp #236 — MERGED**  
Reject invalid JSON control characters, escapes, leading-zero numbers, and duplicate object keys, with regression and property-based tests. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/236)

**jvm-mcp #238 — MERGED**  
Spring bean discovery failures are reported as errors instead of misleading empty results, with safer diagnostics and regression coverage. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/238)

**jvm-mcp #239 — MERGED**  
Detect Java versions from target JVM executable paths, with implementation and regression coverage merged upstream. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/239)

**jvm-mcp #240 — MERGED**  
Preserve original JMX connection failure causes and close partially initialized connectors safely, including cleanup-failure tests. Timeout support remains explicitly out of scope. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/240)

**jvm-mcp #241 — MERGED**  
Make virtual-thread inspection opt-in, bound temporary thread-dump size, and test cleanup and Java 21 behavior. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/241)

**jvm-mcp #242 — MERGED**  
Reduce false-positive framework detection and resolve relative JAR paths against the target JVM working directory on Linux when available. Windows/macOS resolution remains limited. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/242)

### OPEN UPSTREAM PROPOSALS

**speedate #115 — OPEN**

Preserve timezone offset seconds in parsing and formatting, with boundary and round-trip coverage. CI checks pass; Codecov reports one partially covered changed line. · [View proposal ↗](https://github.com/pydantic/speedate/pull/115)

**pytest #15536 — OPEN · CI FOLLOW-UP NEEDED**

Size assertion comparison summaries to the terminal width. The current checks fail in two Ubuntu/Python 3.10 plugin jobs when the PDB postmortem session times out. · [View proposal ↗](https://github.com/pytest-dev/pytest/pull/15536)

**mio #2064 — OPEN**

Preserve the caller’s timeout when registry changes wake the poll-based selector, with a regression test. · [View proposal ↗](https://github.com/tokio-rs/mio/pull/2064)

**CPython #160714 — OPEN · MAINTAINER ACKNOWLEDGMENT**

Propagate `InterruptedError` from `kqueue` waits, with a regression test. A maintainer reported a passing local test run; the PR remains open. · [View proposal ↗](https://github.com/python/cpython/pull/160714)

**OPEN-SOURCE STATUS CHECKED — 2026-12-09**
Merged JVM-MCP contributions: [#401](https://github.com/oscarbol09/jvm-mcp/pull/401), [#402](https://github.com/oscarbol09/jvm-mcp/pull/402), and [#403](https://github.com/oscarbol09/jvm-mcp/pull/403). These PRs are listed as merged based on upstream GitHub state. The four open proposals are CPython #160714, speedate #115, pytest #15536, and mio #2064.

**ATTRIBUTION NOTE**  
jvm-mcp #230 belongs to another contributor (Chandu0501) and is merged upstream; it is not listed as your contribution. Your own jvm-mcp PRs #236, #238–#242, and #401–#403 are merged. The four open upstream proposals listed above are CPython #160714, speedate #115, pytest #15536, and mio #2064. The separate #230 PR is not your contribution.

### PROJECT MAINTENANCE

Selected reliability and security fixes merged into projects I maintain:

- [RepoPilot #50](https://github.com/vankudothuadhinaik/RepoPilot/pull/50): update the optional MCP server for SDK 2.x and add compatibility coverage.
- [RepoPilot #60](https://github.com/vankudothuadhinaik/RepoPilot/pull/60): reject evaluation citations that escape pinned source roots through symlinks, and constrain an incompatible OpenTelemetry API release; CI passed on Python 3.11 and 3.12.
- [RepoPilot #62](https://github.com/vankudothuadhinaik/RepoPilot/pull/62): separate system policy from untrusted repository evidence in provider prompts and fail closed on a narrow set of explicit instruction-override patterns; tests cover the guard, and docs describe its limits.
- [RepoPilot #64](https://github.com/vankudothuadhinaik/RepoPilot/pull/64): correct the README's lexical and multi-repository evaluation counts against the checked-in datasets.
- [UPI Offline Mesh #16](https://github.com/vankudothuadhinaik/UPI_Without_Internet/pull/16): correct threat-model claims and document authentication gaps and release gates.
- [UPI Offline Mesh #17](https://github.com/vankudothuadhinaik/UPI_Without_Internet/pull/17): add operator-key protection for demo operations and per-node HMAC authentication with replay checks for bridge ingestion; end-user identity and account authorization remain out of scope.
- [FluxQueue #20](https://github.com/vankudothuadhinaik/FluxQueue/pull/20): bound handler waits and recover jobs from hung handlers.
- [FluxQueue #31](https://github.com/vankudothuadhinaik/FluxQueue/pull/31): constrain an OpenTelemetry API version incompatible with FastAPI telemetry and refresh httpx/pytest-cov; CI, PostgreSQL integration, security, and CodeQL checks passed.
- [FluxQueue #32](https://github.com/vankudothuadhinaik/FluxQueue/pull/32): persist queue metrics across API and worker processes with transactionally updated, sharded PostgreSQL counters and duration summaries.
- [FluxQueue #34](https://github.com/vankudothuadhinaik/FluxQueue/pull/34): configure a bounded SQLite busy timeout for local concurrent writes, preserve PostgreSQL TLS options, and document a reproducible local enqueue comparison. CI, PostgreSQL integration, security, CodeQL, and changed-line coverage passed.
- [FluxQueue #35](https://github.com/vankudothuadhinaik/FluxQueue/pull/35): return a safe 503 when the readiness database check cannot connect; the change passed CI, PostgreSQL integration, security, and CodeQL checks. The hosted service still needs its database/deployment issue resolved.
- [AQI Forecasting #10](https://github.com/vankudothuadhinaik/Predicting-the-AQI-of-Indian-Cities-Using-Machine-Learning/pull/10): document dataset provenance and redistribution uncertainty, make notebook paths portable, and correct evaluation protocol numbering; notebook validation passed.
- [StoreForge #24](https://github.com/vankudothuadhinaik/StoreForge/pull/24): fence stale repair-worker lease outcomes.
- [Uptime Sentinel #19](https://github.com/vankudothuadhinaik/uptime-sentinel/pull/19): bound DNS validation on monitor creation and URL updates.

**jvm-mcp #401 — MERGED (Dec 3, 2026)**  
Report Metaspace utilization in JVM memory-pressure output, with CLI and regression-test coverage. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/401)

**jvm-mcp #403 — MERGED (Dec 3, 2026)**  
Warn when a JVM runs under Rosetta 2, with regression coverage. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/403)

**jvm-mcp #402 — MERGED (Dec 4, 2026)**
Normalize Windows installer PATH entries and cover arguments, architecture checks, and cleanup. · [Review merged contribution ↗](https://github.com/oscarbol09/jvm-mcp/pull/402)

<sub>Merged contributions and open proposals are intentionally distinguished.</sub>

## GITHUB ACTIVITY

<div align="center">

<a href="https://github.com/vankudothuadhinaik?tab=repositories"><strong>EXPLORE ALL REPOSITORIES ↗</strong></a> &nbsp; · &nbsp; <a href="https://github.com/vankudothuadhinaik?tab=overview">PROFILE OVERVIEW ↗</a>
<a href="https://github.com/vankudothuadhinaik?tab=repositories"><img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vankudothuadhinaik&layout=compact&hide_border=true&bg_color=101923&title_color=EF8557&text_color=F6F0E6&langs_count=6&hide=Jupyter%20Notebook" alt="GitHub language distribution panel"/></a>

<a href="https://github.com/vankudothuadhinaik?tab=repositories"><img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vankudothuadhinaik&theme=github_dark" alt="GitHub profile contribution summary"/></a>

<sub>Live panels use external services and may occasionally be delayed or unavailable. The project illustrations above are design visuals, not live application metrics.</sub>

</div>

## TOOLKIT

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,java,python,spring,fastapi,react,ts,postgres,redis,sqlite,docker,git,github,githubactions,cmake,linux,pytest,nodejs,vite&perline=7" alt="C++, Java, Python, Spring, FastAPI, React, TypeScript, PostgreSQL, Git, GitHub, CMake and Linux technology icons"/>

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/vankudothuadhinaik/vankudothuadhinaik/main/assets/animated-connect.svg?v=3" width="100%" alt="Animated connect footer with GitHub and email links"/>

### BUILD WITH INTENT. VERIFY THE EDGE CASES.

**Backend engineering · Systems programming · Developer tools · Open source**

[PORTFOLIO ↗](https://vankudothuadhinaik.github.io/vankudothuadhinaik/) &nbsp; · &nbsp; [EMAIL ME ↗](mailto:22je1052@iitism.ac.in) &nbsp; · &nbsp; [GITHUB ↗](https://github.com/vankudothuadhinaik)

</div>


---

<img src="./connect.svg?v=3" width="100%" alt="Animated contact panel for Adhi Naik"/>
