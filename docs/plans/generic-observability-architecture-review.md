# Generic observability architecture review

Date: 2026-11-12. Scope: architecture review and implementation planning only. No application code or migrations were changed for this review.

## 1. Recommendation and evidence boundary

Evolve this service incrementally into a **shared core with explicit calculator, feed, and batch behavior**. Retain the existing calculator APIs, storage, and projections during adoption. Add an honest delivery observation for arrival-only feeds and a small durable expected-occurrence record when a workload must be monitored before anything arrives. A batch with its own start/completion lifecycle can share execution handling; deriving its outcome from children requires a separate, confirmed contract.

Do not rename `CalculatorRun` and make every existing field optional. The service currently combines a physical execution with calculator reporting conventions, while missing-feed monitoring needs a subject that exists without an execution. These are behavioral differences, not naming differences.

**First phase: validate one feed contract and one batch contract before committing to schema or API changes.** No concrete feed-delivery or parent-batch contract was found in the inspected repository. The examples below are proposed contracts for discussion, not claims about producers. The smallest subsequent useful implementation is one arrival-only feed, including independently registered expectations, on-time/late/invalid/missing evaluation, a consumer query, and durable alert intent, while calculator behavior remains covered by characterization tests.

### Evidence and review method

- Read `CLAUDE.md`, `.claude/rules/core-behaviors.md`, `README.md`, the existing task list, architecture/consumer documentation, attribute plan, relevant hardening/cache/dimension/aggregation plans, upstream orchestration discovery, EMS design, Java implementation, migrations V1–V12, configuration, tests, and sample event-context files. No `AGENTS.md` was found in the repository or checked ancestor locations. The core-rules reference to `verification-and-reporting.md` points to a file absent from this checkout.
- Reviewed the **working tree**, including pre-existing modified/untracked documentation, configuration, and samples. This is not a statement about what is deployed. Existing unrelated task-list items were inspected, not resumed. This review is delivered as the single requested document.
- **Current** means supported by source/migrations. **Existing plan** means documented but not necessarily implemented. **Proposed** means a recommendation in this review. Test source establishes intended coverage, not a passing test run.
- The service repository contains the REST boundary, not the Airflow mapping implementation. Upstream discovery is contextual documentation about other repositories, not executable evidence here. No deployment, database contents, traffic measurements, or upstream guarantees were available.

Links below resolve from this document to repository files; `#Lnn` identifies the supporting source line. References are to the reviewed working-tree snapshot.

## 2. Current architecture and complete data flow

### 2.1 Runtime boundary

The application is one Java 17 / Spring Boot 3.5.9 service with JDBC, PostgreSQL/Flyway, Redis, Spring application events, scheduled jobs, and Micrometer. There is no JPA domain layer, incoming broker consumer, or Airflow client implementing producer mapping in this service. See [build configuration](../../pom.xml#L8), [JDBC persistence](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L44), and [application configuration](../../src/main/resources/application.yml#L9).

```mermaid
flowchart LR
    P["Producer / MEG events"] -. "documented upstream path" .-> A["Airflow mapping outside this repo"]
    A --> I["REST start / complete"]
    I --> V["Validation, calculator classification, frozen SLA"]
    V --> DB[("PostgreSQL calculator_runs")]
    V --> R[("Redis running / optional SLA deadlines")]
    V --> E["Spring lifecycle events in transaction"]
    E --> L["Async AFTER_COMMIT listeners"]
    L --> C["State, history and analytics invalidation"]
    L --> B["Breach record and log alert"]
    DB --> J["Nightly aggregate and profile warming"]
    J --> PR[("Redis calculator profiles")]
    DB --> Q["Calculator state / history / executions"]
    PR --> V
    PR --> Q
    C --> Q
    R --> S["Optional live SLA scan, DB fallback"]
    S --> DB
    S --> E
    Q --> U["Consumer REST APIs"]
```

The solid arrows describe implemented service behavior. Events are published before transaction completion; listener work runs only after commit. Redis writes during ingestion are not all commit-coupled, as described below.

### 2.2 Producer and ingestion boundary

Airflow is expected to turn upstream `event`/`context` envelopes into this service's DTOs. It does **not** POST those envelopes directly. `POST /api/v1/runs/start` requires run ID, calculator ID, calculator name, frequency, reporting date, and start instant. Optional values include SLA spec, estimates, run number/type, region, split correlation, and two maps. Completion requires reporting date and end instant; optional terminal status defaults to `SUCCESS`. It accepts no results or event metadata fields in the current DTO. See [start DTO](../../src/main/java/com/company/observability/dto/request/StartRunRequest.java#L22), [completion DTO](../../src/main/java/com/company/observability/dto/request/CompleteRunRequest.java#L20), and [controller responses](../../src/main/java/com/company/observability/controller/RunIngestionController.java#L38).

The upstream discovery describes MEG → EDF/Kafka → event-orchestration → Airflow sensors and DAGs ([discovery](../orch_system_discovery.md#L54)). That transport belongs outside this service. The [EMS redesign](../ems-design.md#L1) is a plan for another component; its event-store/reconciliation guarantees must not be attributed to Observability Service.

### 2.3 Validation, identity, and replay

1. `startRun` first looks up `(runId, reportingDate)` and returns the existing scalar run on a match, without comparing calculator, tenant, parameters, or timestamps. Only then does it validate a new run. JSON frequency binding is strict (`D`/`DAILY`, `M`/`MONTHLY`); MONTHLY requires an end-of-month reporting date. The DB mapper's lenient `Frequency.from` is a different path. See [duplicate check](../../src/main/java/com/company/observability/service/RunIngestionService.java#L67), [monthly validation](../../src/main/java/com/company/observability/service/RunIngestionService.java#L334), and [frequency parsing](../../src/main/java/com/company/observability/domain/enums/Frequency.java#L33).
2. Promoted fields use top-level request values, then `runParameters[run_number|run_type|region]`. Raw producer keys such as `runType` are not automatically mapped. Numeric run numbers are normalized. Calculator configuration allows one dimension archetype (`REGION`, `RUN_TYPE`, or `NONE`) and declares run-number awareness. Stray labels are nulled in relational columns and preserved at the root of `additional_attributes`; missing expected dimension labels generate a warning/counter but are accepted. See [guards](../../src/main/java/com/company/observability/service/RunIngestionService.java#L83) and [resolver](../../src/main/java/com/company/observability/service/CalculatorNameResolver.java#L74).
3. The start check followed by `upsert` is **not atomic create-if-absent**. Two starts can both pass the check and execute `ON CONFLICT DO UPDATE`; both may publish start events/report creation, and a delayed competing start can overwrite mutable terminal fields. This is a race inferred from [service check/write](../../src/main/java/com/company/observability/service/RunIngestionService.java#L67) and [upsert conflict clause](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L106), not a demonstrated production incident.
4. Completion locks the row with `FOR UPDATE`. A completion before start returns 404. End before start is rejected; equal instants produce zero duration. Terminal replay with the same outcome returns the original row, ignoring a different end time; a different terminal outcome returns 409. There is no event-ID receipt/deduplication model, pending out-of-order event store, or automatic retry/rerun identity. See [locked lookup and tenant check](../../src/main/java/com/company/observability/service/RunIngestionService.java#L193) and [terminal replay](../../src/main/java/com/company/observability/service/RunIngestionService.java#L224).

### 2.4 Persistence and lifecycle publication

`calculator_runs` stores one physical execution. Its PK is `(run_id, reporting_date)`, **without tenant or calculator identity**, and it is partitioned by reporting date. Calculator identity/name, frequency, reporting date, and start time are non-null. There is no workload-definition table, occurrence table, observed-event table, or parent-execution relation. `correlation_id` is a split-group hint added by V6, not a foreign key. See [V2 schema](../../src/main/resources/db/migration/V2__calculator_runs.sql#L1) and [V6](../../src/main/resources/db/migration/V6__add_correlation_id.sql#L1).

Upsert preserves first-insert calculator identity/name, tenant, frequency, start, SLA deadline, estimates, expected duration, and correlation ID by omitting them from its conflict clause. It rewrites terminal fields, promoted dimensions, and **both JSONB maps**. Serialization/deserialization failures degrade a map to null; completion loads JSONB and writes it back through that same upsert, so a conversion failure can erase start-owned payload. See [upsert](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L86), [JSONB degradation](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L179), and [completion write](../../src/main/java/com/company/observability/service/RunIngestionService.java#L286).

New starts publish `RunStartedEvent`; completion publishes either `SlaBreachedEvent` for a newly detected breach or `RunCompletedEvent`. A run already breached live still emits completion to invalidate caches. Completion regrades using actual end time and can clear a live false positive, but previous breach/alert audit remains. See [start publication](../../src/main/java/com/company/observability/service/RunIngestionService.java#L169) and [completion grading/publication](../../src/main/java/com/company/observability/service/RunIngestionService.java#L257).

These events are in-process notifications, not a durable event log. A process failure after commit can lose listener work. Cache TTLs mitigate missed invalidation; they do not recover an alert that was never durably recorded. [Listener annotations](../../src/main/java/com/company/observability/cache/CalculatorRunHistoryCacheService.java#L98) and [async exception handling](../../src/main/java/com/company/observability/config/AsyncConfig.java#L19) show the boundary.

### 2.5 SLA evaluation and alerts

At start, `SlaBaselineResolver` resolves one absolute `sla_time`, persisted immutably. Its current semantics are calculator conventions:

| Input | Current interpretation |
|---|---|
| DAILY `T+N@HH:mm` | Reporting date plus N weekdays, at configured timezone cutoff; weekends skipped, no holiday calendar |
| DAILY bare clock | Offset from the request's run number; null/invalid/nonpositive defaults to T+2 |
| MONTHLY bare clock | Clock on actual start date; roll forward by 24 hours if at/before start |
| Positive ISO duration | Actual start + duration × (1 + threshold percent) + late-band allowance |
| Blank | Request expected duration → sufficiently sampled profile average → no grade |

See [resolver](../../src/main/java/com/company/observability/service/SlaBaselineResolver.java#L66), [weekday calculation](../../src/main/java/com/company/observability/util/TimeUtils.java#L26), and [24-hour overnight roll](../../src/main/java/com/company/observability/util/TimeUtils.java#L89). A duration SLA follows a late start; it cannot detect a missed arrival or upstream start delay. MONTHLY's start-based roll can also grant a late starter another day. These semantics must remain explicit calculator compatibility behavior.

Completion grades actual duration relative to `start → frozen deadline`: at/before deadline is ON_TIME, through the band gap is LATE, beyond is VERY_LATE. Failure/TIMEOUT is a separate breach condition; a fast failure can have ON_TIME timing. `CANCELLED` is terminal, but is not automatically a failure breach. Ungraded timing is null internally. See [evaluation](../../src/main/java/com/company/observability/service/SlaEvaluationService.java#L49) and [failure flag](../../src/main/java/com/company/observability/service/RunIngestionService.java#L273).

Live detection is **off in supplied base configuration**. When enabled, Redis tracks deadlines for running DAILY and MONTHLY executions; a DB sweep backstops lost Redis entries. However, its SQL only examines reporting dates within seven days. A monthly run executing on day 12 after EOM, or a historical backfill, is outside that safety net even though still active. Per-run conditional updates and transactions prevent duplicate live breach writes against completion. See [flag/intervals](../../src/main/resources/application.yml#L112), [scan transaction](../../src/main/java/com/company/observability/scheduled/LiveSlaBreachDetectionJob.java#L220), and [sweep date restriction](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L315).

The alert listener persists `sla_breach_events` and invokes the configured `AlertSender`. The implemented sender emits a structured log, not email/chat/webhook delivery. The breach table requires calculator fields and a run ID with **global run-ID uniqueness**; it cannot represent an expected occurrence with no run or independent rules for one run. Sender failures mark FAILED and then throw inside `REQUIRES_NEW`, which can roll back the newly inserted breach and its failed status. A pending/failed query exists, but no scheduled retry consumer was found; RETRYING is excluded from that query. See [breach schema](../../src/main/resources/db/migration/V4__sla_breach_events.sql#L1), [listener transaction and send](../../src/main/java/com/company/observability/service/AlertHandlerService.java#L42), [failure rethrow](../../src/main/java/com/company/observability/service/AlertHandlerService.java#L118), [retry query](../../src/main/java/com/company/observability/repository/SlaBreachEventRepository.java#L102), and [logging sender](../../src/main/java/com/company/observability/alert/StructuredLogAlertSender.java#L20).

### 2.6 Caches and invalidation ownership

All read caches are best-effort. Most keys omit tenant because the SQL/projections also omit tenant; adding a header to a key alone would not fix data isolation.

| Owner / keys | Current contents, freshness, and limitations |
|---|---|
| `RedisCalculatorCache`: `obs:running` | Members are `calculatorId:frequency`, with a two-hour TTL on the whole set refreshed on starts. Concurrent splits collapse to one member; completing one removes the member even if another runs. The gauge counts these members if nonempty, otherwise DB running rows in a seven-day reporting-date window. It is neither a precise execution count nor a definition registry. |
| `SlaMonitoringCache`: `obs:sla:deadlines`, `obs:sla:run_info` | ZSET deadline scores plus hash payload keyed by `tenant:runId:reportingDate`; only RUNNING with a deadline and enabled live detection. No structure TTL. Registration and running-set tracking happen before DB commit; completion deadline deregistration is after commit. ZSET/hash writes are separate, with DB fallback as a backstop subject to the seven-day limit. |
| `CalculatorStateCacheService`: `obs:state:{name}:{date}:{frequency}:{runNumber-or-all}` | Real-name state before alias merge/padding. 30 s for any RUNNING; 60 s empty/all NOT_STARTED; 5 min for other unstable/problematic snapshots; 1 h only for clean SUCCESS snapshots with old dates (DAILY older than seven days; MONTHLY earlier than previous month). AFTER_COMMIT async listener evicts `all` and the specific run number. Delete-then-refill can race a reader and refill stale state until TTL. |
| `CalculatorRunHistoryCacheService`: `obs:calculator-runs:v2:g:*`, `...:r:*` | Captures a random generation before DB loading; lifecycle listener replaces it after commit. Stale refill lands under an old generation after invalidation. Default TTL: 10 s empty/RUNNING; 5 min terminal; generation 15 min. In-flight reads and async invalidation delay still permit eventual staleness. History uses real names, not alias expansion. |
| `AnalyticsCacheService`: `obs:analytics:executions:*`, `obs:analytics:index:{name}` | Five-minute response snapshots; one-hour key index. Listeners evict real name and reverse alias. Delete/refill has the older race; no generation. |
| `CalculatorProfileService`: `obs:profile:{name}:{frequency}[:runNumber][:dimension]` | Exact blended/cycle/dimension profile slices, nightly warming plus cache-aside fallback. Aggregate TTL 26 h, recent-raw fallback 4 h, empty sentinel 60 min. No per-completion invalidation. Sparse exact samples are preserved; the current code does not fall back to a coarser populated slice. |

Evidence: [running set](../../src/main/java/com/company/observability/cache/RedisCalculatorCache.java#L33), [count fallback](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L334), [SLA registration](../../src/main/java/com/company/observability/cache/SlaMonitoringCache.java#L61), [after-commit deregistration](../../src/main/java/com/company/observability/service/RunIngestionService.java#L316), [state TTL implementation](../../src/main/java/com/company/observability/cache/CalculatorStateCacheService.java#L149), [state eviction](../../src/main/java/com/company/observability/cache/CalculatorStateCacheInvalidationListener.java#L31), [history generation](../../src/main/java/com/company/observability/cache/CalculatorRunHistoryCacheService.java#L66), [analytics eviction](../../src/main/java/com/company/observability/cache/AnalyticsCacheService.java#L96), and [profile selection/TTL](../../src/main/java/com/company/observability/service/CalculatorProfileService.java#L96).

### 2.7 Aggregation and historical profiles

Nightly recomputation deletes/rebuilds a frequency-specific reporting-date range in a transaction, then warms profiles. Base windows are seven days DAILY and 20 days MONTHLY; `dev` overrides both to 400 days. The aggregate PK ultimately includes `(calculator_name, frequency, reporting_date, run_number, dimension_value)`, with `ALL` sentinels for missing run number/dimension. Each physical completed row contributes once, including splits and reruns; it is not a count of logical expected occurrences. Tenant is absent. See [job](../../src/main/java/com/company/observability/scheduled/DailyAggregationJob.java#L59), [recompute/grouping](../../src/main/java/com/company/observability/repository/DailyAggregateRepository.java#L43), [V9 PK](../../src/main/resources/db/migration/V9__calculator_sli_daily_dimension.sql#L1), and [dev overrides](../../src/main/resources/application-dev.yml#L7).

The current nightly SQL includes **all rows with an end time**, including failures/cancellations, in duration and clock sums. Its recent-raw fallback selects up to five SUCCESS rows. That baseline-quality mismatch is still present. Circular clock sums **are implemented** through V11 and `CalculatorProfile`; broad outlier filtering is not present in the recompute SQL. Profiles fall back to recent exact raw data only when the aggregate slice has zero samples. This supersedes older documentation describing cross-slice fallback. See [aggregate filter](../../src/main/java/com/company/observability/repository/DailyAggregateRepository.java#L112), [raw fallback](../../src/main/java/com/company/observability/repository/DailyAggregateRepository.java#L502), [V11](../../src/main/resources/db/migration/V11__sli_daily_circular_minutes.sql#L1), and [profile tiers](../../src/main/java/com/company/observability/service/CalculatorProfileService.java#L53).

The live executions endpoint reads raw runs, not the nightly table. Late changes outside a recompute window need the existing admin range recompute; retention/expectation denominators cannot be inferred from completed rows. See [raw query](../../src/main/java/com/company/observability/service/AnalyticsService.java#L62) and [admin endpoint](../../src/main/java/com/company/observability/controller/AdminAggregationController.java#L26).

### 2.8 Consumer APIs and projections

| Current route | Actual behavior and compatibility obligation |
|---|---|
| `GET /api/v1/calculators/batch/runs` | Bulk calculator lookup for a required reporting date and DAILY/MONTHLY frequency; `batch` means a bulk query, not a monitored parent batch. Aliases expand to real names. State processing collapses observed split groups, chooses latest standalone reruns by dimension/cycle, merges alias members, then pads configured dimensions. HTTP private max-age 5 s while live/empty, 30 s terminal. |
| `GET /api/v1/calculators/{name}/runs` | Newest first by reporting date then creation time, optional AND filters reportingDate/frequency/odRunId, limit 1–100 (20 default). Real-name lookup without alias expansion. Reads JSONB but exposes only three curated top-level orchestration values: odRunId, consRunVersion, calculatorRunVersion. |
| `GET /api/v1/analytics/calculators/{name}/executions` | Raw physical runs, alias expansion, days 1–365, as-of reporting-date bound, optional cycle filter; no split collapse. Includes expected duration and frozen deadline, private HTTP max-age 60 s. |

Evidence: [bulk query and padding](../../src/main/java/com/company/observability/controller/RunQueryController.java#L62), [state grouping](../../src/main/java/com/company/observability/service/CalculatorStateService.java#L106), [alias merge](../../src/main/java/com/company/observability/controller/RunQueryController.java#L183), [history service](../../src/main/java/com/company/observability/service/RunQueryService.java#L29), [history DTO](../../src/main/java/com/company/observability/dto/response/RunHistoryResponse.java#L24), and [executions](../../src/main/java/com/company/observability/controller/AnalyticsController.java#L36).

`NOT_STARTED` is **synthetic query state**, absent from the persisted `RunStatus` enum. Historical estimates/deadlines or configured regions/run types can create placeholders, but there is no persisted schedule and no scheduled evaluator for those placeholders. A cold unconfigured calculator can return an empty list. Ungraded state is rendered ON_TIME in existing state/executions projections. Split collapse knows only observed members, not the expected number of splits; its representative also does not copy `slaBreached`, although it carries the worst timing band. These are compatibility/correctness concerns to characterize, not conventions to propagate into feed queries. See [synthetic state](../../src/main/java/com/company/observability/service/CalculatorStateService.java#L152), [padding](../../src/main/java/com/company/observability/service/ExpectedRunsService.java#L72), [split representative](../../src/main/java/com/company/observability/service/CalculatorStateService.java#L309), and [executions grade mapping](../../src/main/java/com/company/observability/service/AnalyticsService.java#L206).

### 2.9 Partitioning, retention, authorization, and operations

- **Partition lifecycle gap:** V2 creates yesterday through +60 days when migrated and defines create/drop functions; no default partition or arbitrary historical partition creation exists there. `PartitionManagementJob` currently only monitors statistics: it does not invoke create/drop. Thus automatic daily creation and 395-day retention are not implemented by this application, despite documentation. An external scheduler could exist, but is unverified. A clean installation cannot ingest an arbitrary old reporting date without provisioning that partition. See [V2 creation window](../../src/main/resources/db/migration/V2__calculator_runs.sql#L50), [drop function](../../src/main/resources/db/migration/V2__calculator_runs.sql#L86), and [complete job](../../src/main/java/com/company/observability/scheduled/PartitionManagementJob.java#L46).
- **Retention is not uniform:** the 395-day drop rule is a dormant raw-run function; no retention job was found for aggregates or breach rows. Dropping a raw partition would not remove those rows. Payload/audit lifetime is therefore not an enforced service-wide contract.
- **Indexes and scans:** V5/V10 serve calculator/date/frequency/estimate paths; V12 adds history and odRunId indexes. History without a reporting date probes partitions; indexes do not create pruning. Arrival-time queries, active historical executions, and tenant-scoped lookups need their own measured access paths. Existing indexes are parent-table builds without `CONCURRENTLY`; future migration rollout needs a lock/build strategy. See [V5](../../src/main/resources/db/migration/V5__indexes.sql#L4), [V10](../../src/main/resources/db/migration/V10__latest_estimate_index.sql#L1), [V12](../../src/main/resources/db/migration/V12__run_history_indexes.sql#L1), and [history SQL](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L509).
- **Tenant is advisory:** controllers accept an optional `X-Tenant-Id`. Query methods do not pass it into SQL or keys. Start replay can return another tenant's row under the global composite PK; completion rejects only when both supplied/stored tenants are non-null and differ. Basic auth uses an in-memory app user and admin user; it does not bind credentials to tenants. The request filter merely logs the raw header. This service is not currently an isolated multi-tenant platform. See [security](../../src/main/java/com/company/observability/config/BasicSecurityConfig.java#L20), [query header/call](../../src/main/java/com/company/observability/controller/RunQueryController.java#L135), [completion check](../../src/main/java/com/company/observability/service/RunIngestionService.java#L205), and [logging filter](../../src/main/java/com/company/observability/security/RequestLoggingFilter.java#L42).
- **Operations:** structured lifecycle/MDC logging, ingestion/query/DB timers, cache counters, SLA/aggregate/partition gauges are reusable. Running-set counts undercount parallel work; partition monitoring inspects only 30 statistics rows and labels that count as partitions. The statistics function counts DAILY/MONTHLY through `ONLY` the partitioned parent, so those counts do not measure child-partition rows. See [metrics binder](../../src/main/java/com/company/observability/config/MetricsConfiguration.java#L23), [partition monitor](../../src/main/java/com/company/observability/scheduled/PartitionManagementJob.java#L53), and [statistics SQL](../../src/main/resources/db/migration/V2__calculator_runs.sql#L122).
- **Execution and configuration:** the explicit async executor is 5 core / 10 max / queue 100; errors are logged with no durable replay. No scheduled-job cross-replica lock was found in source/build dependencies. The custom Redis connection factory reads environment variables directly rather than all `spring.data.redis` properties. Base profile defaults to `dev`, whose historical windows differ materially from base settings; README's local-profile instructions do not establish deployed behavior. See [executor](../../src/main/java/com/company/observability/config/AsyncConfig.java#L19), [Redis factory](../../src/main/java/com/company/observability/config/RedisCacheConfig.java#L19), [base profile](../../src/main/resources/application.yml#L6), and [dev windows](../../src/main/resources/application-dev.yml#L7).
- **Health versus readiness:** `/api/v1/health` returns a static UP envelope with a timestamp; it does not check PostgreSQL, Redis, partition availability, or evaluator progress. Actuator is separately configured, but deployment probe wiring is not supplied here. Validate actual readiness and scheduler-lag signals before rollout. See [health controller](../../src/main/java/com/company/observability/controller/HealthController.java#L22).

### 2.10 Documentation and existing-plan reconciliation

| Item | Verified status at review |
|---|---|
| `docs/architecture.md` | Stale: describes absent projection/dashboard/regional-batch/cache-warming services, per-completion aggregates, and scheduled partition create/drop methods. These are not current extension points. Compare [document](../architecture.md#L32) with actual controllers/services/jobs cited above. |
| `docs/consumer-api.md` / `CLAUDE.md` | Useful contract context, but tenant-authorization claims, some TTLs, and some removed-route references are stale. Code uses 1 h old-clean state TTL, two Basic users, optional tenant headers, and no tenant query filter. See [consumer errors](../consumer-api.md#L432) and code above. |
| [Attribute enhancement plan](2026-11-12-attribute-enhancement-plan.md#L1) | **Not implemented:** migration inventory stops at V12; `CompleteRunRequest` has no maps; `CalculatorRun` has no `runResults`; calculator properties have no exposure mapping; controllers have no include handling. Its proposed V13, targeted completion UPDATE, strict completion serialization/64 KB limit, JSON Pointer exposure, and split-attribute intersection are future work. Existing JSONB storage and the three history attributes already work. |
| [Run-history cache plan](2026-10-21-run-history-cache-plan.md#L13) | Generation invalidation is implemented in source and tests. Its pending Docker/manual checks remain historical task notes; this review did not rerun them. |
| [Production hardening plan](2026-07-13-production-hardening-plan.md#L24) | Mixed status. Runtime partition create/drop, atomic start, durable alert handling, and SUCCESS-only nightly baseline gaps are still visible. Circular means (V11), scalar batch reads, strict frequency binding, query type-mismatch handling, and the live-detection warning are present. Do not replay proposed migration numbers or treat all unchecked tasks as absent code. |

## 3. Calculator assumptions: classification and practical impact

Classification: **Reusable** = valid common behavior; **Explicit calculator** = retain for calculators; **Blocking** = another workload cannot work correctly through the current path without a change. A feature can contain both reusable mechanics and a blocking default.

| Assumption / evidence | Classification | Impact / proposed treatment |
|---|---|---|
| UUID-like calculator ID plus readable name; definitions inferred from rows/aliases ([start DTO](../../src/main/java/com/company/observability/dto/request/StartRunRequest.java#L23), [aliases](../../src/main/java/com/company/observability/service/CalculatorNameResolver.java#L24)) | Explicit calculator + Blocking | IDs are accepted strings, not validated UUIDs or stable definition FKs. Introduce stable definition IDs for new workloads; preserve calculator producer IDs and aliases as adapter data. An alias spanning multiple calculators is a query grouping, not execution identity. |
| Required start, completion, frequency, reporting date ([V2](../../src/main/resources/db/migration/V2__calculator_runs.sql#L5)) | Blocking | Cannot honestly store arrival-only deliveries, weekly/intraday/unscheduled work, or expectations without physical activity. New observations need explicit execution/delivery shapes; no fabricated start/date/cycle. |
| Status plus independent timing band ([enums](../../src/main/java/com/company/observability/domain/enums/SlaBand.java#L3)) | Reusable | Keep outcome separate from timeliness and validation. Do not force delivery validation into execution FAILED/TIMEOUT or add missing occurrences to `RunStatus`. |
| One-shot terminal outcome, guarded completion ([completion](../../src/main/java/com/company/observability/service/RunIngestionService.java#L224)) | Reusable with explicit limits | Useful immutable observation snapshots; first terminal outcome wins for calculators. New event conflict and out-of-order rules need explicit contracts; current replay is not full payload equality. |
| `(runId, reportingDate)` uniqueness; check then upsert ([PK](../../src/main/resources/db/migration/V2__calculator_runs.sql#L45)) | Blocking | Cross-tenant collisions and concurrent-start regression risks. New identity includes trusted tenant and stable definition; create atomically. Never use event ID or context ID indiscriminately as an execution ID. |
| DAILY/MONTHLY, EOM, T+N/run-number offsets ([resolver](../../src/main/java/com/company/observability/service/SlaBaselineResolver.java#L90)) | Explicit calculator | Preserve meaning and current defaults for v1. Feed/batch calendars and windows are independent; do not expand the frequency enum into a general scheduler. |
| Region XOR run type, run-number awareness, guard strays ([guard](../../src/main/java/com/company/observability/service/RunIngestionService.java#L93)) | Explicit calculator | Keep calculator projection dimensions; a feed can require dataset/vendor/file identity and multiple deliveries without region/run number. Do not make a universal dimensions framework for one feed. |
| Split correlation and latest rerun collapse ([state](../../src/main/java/com/company/observability/service/CalculatorStateService.java#L112)) | Explicit calculator | Shared correlation is not parentage or proof that all children arrived. A replacement feed delivery must not erase earlier receipt/validation or deadline history. |
| Frozen absolute deadline plus estimates ([ingestion](../../src/main/java/com/company/observability/service/RunIngestionService.java#L140)) | Reusable mechanism | Retain frozen decisions and independent expected duration. Deadline derivation and what fulfills it remain type-specific; persist policy provenance for new workloads. |
| Only running rows registered and swept ([SLA cache](../../src/main/java/com/company/observability/cache/SlaMonitoringCache.java#L61)) | Blocking | Never-arriving feeds have no row to register. Persist an occurrence independently and evaluate overdue expectations even with no observation or dashboard request. |
| Historical NOT_STARTED projection ([state](../../src/main/java/com/company/observability/service/CalculatorStateService.java#L152)) | Explicit calculator + Blocking | Useful calculator display heuristic, not an authoritative feed schedule, alert record, or completeness denominator. |
| One run-ID-unique alert record, calculator-required subject ([V4](../../src/main/resources/db/migration/V4__sla_breach_events.sql#L1)) | Blocking | Cannot identify a missing occurrence or separate arrival/duration/freshness incidents. Add typed new-workload breach subjects; preserve old calculator audit. |
| Reporting-date partitions and seven-day active scans ([sweep](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L315)) | Explicit calculator + Blocking | Partitioning can serve calculators if maintained, but execution age and business date are not interchangeable. New monitoring queries follow due/active time, not a recent business-date assumption. |
| Completed-physical-run averages and exact profile slices ([aggregate](../../src/main/java/com/company/observability/repository/DailyAggregateRepository.java#L65)) | Explicit calculator; sums/circular means reusable | Reuse query techniques only when metric meaning matches. Feed success must include expected-but-missing occurrences; arrival rows cannot contribute zero-duration execution samples. |
| Best-effort cache ownership and generation invalidation ([history](../../src/main/java/com/company/observability/cache/CalculatorRunHistoryCacheService.java#L66)) | Reusable | Reuse the demonstrated generation pattern for cached observation history if necessary; include tenant, definition, filters, projection revision. Feed temporal state must also expire at deadline boundaries. |
| Optional tenant field, global names/keys ([history SQL](../../src/main/java/com/company/observability/repository/CalculatorRunRepository.java#L509)) | Blocking for shared tenants | Resolve trusted tenant before identity, persistence, queries, profiles, caches, and parent validation. Preserve legacy behavior only within its explicitly trusted deployment scope. |
| JSONB maps plus explicit projections ([history DTO](../../src/main/java/com/company/observability/dto/response/RunHistoryResponse.java#L44)) | Reusable; current completion write Blocking | Retain dynamic payloads with immutable phase ownership and allowlisted exposure. Add the missing completion path via the attribute plan; no arbitrary attribute indexing/configurable rule language. |
| Operational meters/logs/schedulers ([metrics](../../src/main/java/com/company/observability/config/MetricsConfiguration.java#L23)) | Reusable with corrections | Add bounded workload-kind/outcome tags, active-observation counts, overdue/missing/evaluator-lag/expectation-coverage signals; use IDs in logs, not metric labels. Confirm singleton or coordinated execution before rollout. |

## 4. Workload requirements, concepts, and working assumptions

### 4.1 What the repository actually demonstrates

The MEG pair shares context ID `1d37e528-...` and calculator inputs. Start is a trigger event; completion is identified by `additionalData.taskEventType=COMPLETED`, even though its name contains `TECH_START`. Start metadata contains `overrides["databricks.num_workers"]="4"`; completion metadata contains a different runtime run ID, task version, job link, and success string. See [MEG start](../../src/test/resources/sample_meg_event_start.json#L49) and [MEG completion](../../src/test/resources/sample_meg_event_complete.json#L49). This demonstrates multiple identity/timestamp sources and phase provenance, not a universal identity mapping.

`sample_calc_event_start.json` is actually a capital calculator FINISH with volumes, and `sample_calc_event_complete.json` is a portfolio FINISH. They are not a lifecycle pair. The version-control completion nests original inputs under `inputAttributes` and includes outcomes alongside them. `runType: "BATCH"` in these samples is a calculator parameter, **not evidence of a monitored parent batch**, a child manifest, or feed-delivery semantics. `context.parentIds` establishes upstream context links only. See [capital sample](../../src/test/resources/sample_calc_event_start.json#L92), [portfolio sample](../../src/test/resources/sample_calc_event_complete.json#L65), and [version-control sample](../../src/test/resources/sample_version_control_event_complete.json#L20).

No inspected fixture/document defines a feed arrival identity, expected schedule, validation lifecycle, or batch membership/completion contract. Design must therefore start with the questions in section 11.

### 4.2 Distinct concepts without five mandatory new entities

| Concept | Calculator | Feed | Batch | Minimal representation |
|---|---|---|---|---|
| Monitored definition | Stable calculator identity/config, possibly alias grouping | Named dataset/vendor delivery contract | Named batch/job contract | Small server-owned configuration entry for new workloads; existing calculator config stays. No definition CRUD/table initially. |
| Physical observation | One execution/split/attempt | One physical delivery or ingestion attempt | One physical batch execution | Existing `CalculatorRun` for v1; one new typed observation record for feed/batch. IDs survive retransmission. |
| Logical window / expected occurrence | Reporting date + frequency + optional cycle/dimension, currently implicit | A delivery expected by an independently known deadline | Optional scheduled batch occurrence | Persist a small occurrence only when pre-observation monitoring/completeness is required. Ad hoc work has none. A window can contain several observations. |
| Observed event | Start or completion message | Arrival, possibly later validation | Start/completion, optionally membership evidence | Immutable phase snapshot with producer provenance; not automatically an event table. |
| Parent/child | Split correlation is different | Delivery may be attached to a batch | Execution containing activities | Optional explicit physical parent reference only after membership is confirmed. No dependency engine or inferred graph. |

### 4.3 Representative behavior to support

| Scenario | Required behavior | Working assumption pending contract validation |
|---|---|---|
| Calculator execution | Preserve start/completion, status defaults, clock/duration SLAs, split display, reruns, all v1 routes/JSON/filter semantics | No producer change is required to retain calculator support. Existing defects are separately reviewable fixes, not silent contract changes. |
| Feed delivery | Accept a delivery without a start; distinguish actual arrival, validation outcome, business/data timestamp, and HTTP receipt time. Evaluate expected but never observed. Late delivery updates current fulfillment without erasing the missed-deadline record. | First feed publishes one arrival observation with a final or explicitly UNKNOWN validation outcome; PASSED fulfills a valid-delivery requirement. If validation is asynchronous, the first-feed scope must add that transition before rollout. |
| Batch execution | Record its own start/completion without calculator frequency/reporting date/run number. Optional logical occurrence. Display linked children without assuming their outcome controls the batch | First batch has an authoritative producer completion. Child-derived completion, mandatory child manifests, and fan-in are deferred unless first-batch discovery proves them necessary. |

Additional working assumptions: moderate volume until measured otherwise; independent expectation registration by an agreed owner; no general schedule interpreter; one optional parent per new observation if needed; trusted producer timestamps only after confirming their meaning and clock bounds. These assumptions are design inputs to validate, not assertions about current systems.

## 5. Realistic alternatives

| Criterion | A. Extend current calculator row/paths | B. Shared core, explicit workload behavior (recommended) | C. Separate complete workload models/stacks |
|---|---|---|---|
| Concrete form | Add workload type and nullable start/frequency/date to `calculator_runs`; branch existing queries | Keep calculator adapter/storage; add typed execution/delivery observations and optional occurrences for new workloads; share only proven mechanics | Independent calculator/feed/batch DTOs, tables, SLA evaluators, query/cache paths, potentially within the same service |
| Scenario correctness | Batch execution can fit partly. Arrival-only and missing require many exceptions; existing projections may synthesize misleading execution state | Handles execution, arrival-only, and no-observation cases explicitly; parent rollups remain a separate contract | Can fit each lifecycle accurately, but cross-type behavior is duplicated and cross-workload queries need composition |
| Implementation complexity | Small initial diff, large downstream audit: start assumptions occur in DB, mappers, SLA, estimates, caches, and consumer projections | Moderate additive work; temporary two-store read boundary, but calculator invariants stay isolated | Higher initial work and repeated handling of identity, attributes, tenancy, alert durability, and cache correctness |
| Operations | One existing table, but modified partition semantics and shared job blast radius | Existing infrastructure; new due-time sweep and retention; no broker/service split required | More tables/jobs/query tuning, duplicated operational checks; new infrastructure still unnecessary |
| Compatibility | Highest regression risk from nullable calculator fields/new statuses/frequency changes | Strongest incremental compatibility: old API and data remain authoritative | Strong calculator isolation, but common consumer API becomes a separate aggregation layer |
| Migration | Broad schema/code change on the partitioned table, existing data stays | Additive tables/config/API; migrate calculators only if demonstrated benefit | No initial calculator migration, but later convergence is costly |
| Ingestion/query cost | Single table for history, but filters/predicates widen; arrival workloads inherit business-date scan costs | Direct typed queries; separate bounded calculator/new-observation reads if a cross-type view is requested. New writes add small provenance snapshots and durable breach intent | Per-type queries efficient, combined views fan out across more repositories; duplicate caches and profile implementations |
| Adding a fourth workload | Another collection of flags/defaults in calculator logic | Reuse execution/delivery only if behavior fits; add a distinct shape only for an actual lifecycle difference | Add another full path and another consumer composition branch |

Choose B because the demonstrated commonality is **observing identifiable activity and evaluating explicit expectations**, not calculator scheduling. Accept a temporary coexistence cost and a small additive schema in exchange for protecting v1. Use ordinary services and explicit branches for the two physical shapes. Do not build an abstract base hierarchy, strategy registry, plugin SPI, generic rule engine, or generic event store to implement this recommendation.

If contract discovery shows only an execution-style batch and no delivery/missing requirement for the first release, ship that narrower execution slice first. Do not fabricate an occurrence table without the missing-monitoring requirement; do not claim feed support from batch execution alone.

## 6. Proposed minimal model and data flow

Everything in sections 6–9 is **proposed**, subject to phase 0. Names illustrate boundaries rather than final DDL or an approved API specification.

### 6.1 Definition, observation, and optional occurrence

**Definition:** a stable `(tenantId, workloadId)` server-owned configuration entry with `type=CALCULATOR|FEED|BATCH`, a supported observation shape, display name, explicit SLA policy, and exposure mappings. Workload type is fixed for an ID; an API caller cannot change it by supplying a type field. Existing calculator alias configuration remains a compatibility adapter. A physical calculator name and a UI alias must not accidentally become the same definition.

**Observation:** one physical execution or delivery. Logical shared fields are trusted tenant, stable definition ID/type, observation ID, optional occurrence key, optional parent reference, producer provenance, received timestamps, and phase-owned JSONB. New `workload_observations` can store the two bounded shapes in one table, with checks that reject impossible combinations:

- `EXECUTION` (batch initially): actual start, optional end, derived duration, execution outcome RUNNING/SUCCESS/FAILED/TIMEOUT/CANCELLED, expected duration and frozen completion/duration policy. Completion requires start in the initial contract. No reporting date/frequency/cycle is required.
- `DELIVERY` (feed initially): actual `arrivedAt`, independent validation PASSED/FAILED/UNKNOWN, optional `dataAsOf`, no fabricated start/end/duration. The first slice stores one terminal arrival snapshot. Async validation needs a distinct immutable validation snapshot and explicit pending-to-final transition if confirmed in phase 0; do not shoehorn it into execution completion.

For legacy calculators, these shared concepts are a projection of `CalculatorRun`; **do not dual-write** old and new observation tables. The first release need not expose calculators through v2 at all. Introduce reusable code only when two paths actually use it, for example strict snapshot serialization or absolute-deadline comparison.

**Expected occurrence:** a durable record with `(tenantId, workloadId, occurrenceKey)` uniqueness, optional window start/end and business label, frozen `expectedBy`, policy/config revision, and fulfillment pointers/timestamps. It exists before arrival, independently of observations. It can have zero, one, or many physical attempts/deliveries. Store current fulfillment SATISFIED/UNSATISFIED/CANCELLED and the qualifying observation reference; derive temporal display WAITING/OVERDUE against the clock, with durable missed-deadline incidents. Absence of an expectation means **unscheduled/unknown**, not MISSING.

```mermaid
erDiagram
    DEFINITION_CONFIG ||--o{ OBSERVATION : identifies
    DEFINITION_CONFIG ||--o{ EXPECTED_OCCURRENCE : optionally_expects
    EXPECTED_OCCURRENCE o|--o{ OBSERVATION : groups_attempts
    OBSERVATION o|--o{ OBSERVATION : optional_batch_parent
```

`DEFINITION_CONFIG` is a configuration concept, not a proposed DB table. The observation diagram describes both legacy calculator projections and new physical records; no cross-store FK is implied.

**Individual event:** retain producer event ID/source, event time, publication time, context ID/parent IDs, and server receipt time with its phase snapshot. Event identity deduplicates delivery of a message; observation identity identifies physical work; occurrence identity identifies an expectation. There is no demonstrated need to query every intermediate event, rebuild all state from a log, or add event sourcing.

### 6.2 Identity, retries, duplicate and out-of-order handling

| Concern | Proposed rule for new endpoints | Calculator compatibility |
|---|---|---|
| Tenant | Resolve a trusted tenant from credential/approved service-account mapping, then compare any header. Missing/unauthorized scope fails before lookup | Optional-header v1 behavior remains only within its documented trusted scope until an explicit tenancy migration |
| Workload | Resolve a registered stable ID; unknown → 404. Type/shape controlled by definition | Keep readable names, upstream IDs, alias semantics, and current routes |
| Physical ID | Unique `(tenant, workloadId, observationId)`, created atomically. A retry of HTTP delivery keeps this ID; a new execution/delivery attempt gets a new one | Preserve `(runId, reportingDate)` lookup; separately fix atomic start with tests and review |
| Event ID | Stable producer source + event ID retained per observation/phase; identical replay returns 200 and original state. Changed phase payload or invariant fields under the same observation identity → 409. Cross-observation event-ID uniqueness requires a confirmed contract and receipt/index design | Do not silently strengthen v1 replay comparisons; its same-status completion continues to ignore changed payload/time |
| Retries/reruns | New physical ID, same occurrence key when replacing/retrying the same logical expectation. Preserve all attempts; first qualifying delivery/explicit selection policy determines fulfillment | Calculator run number remains a cycle; correlation remains split grouping; v1 isRerun rules unchanged |
| Completion before start | Initial batch API returns 409 with a retryable missing-start reason; producer must retry after start. Enable this contract only if producer can do so. A producer that cannot retry requires a bounded pending-completion design before onboarding | v1 remains 404 for no matching start |
| Delayed start after completion | Exact replay returns persisted state; never transitions a terminal observation back to RUNNING. Conflicting snapshot rejected | Atomic v1 start fix must also avoid terminal regression |
| Delivery before expectation registration | Store the valid observation with its stable occurrence key. Registration later locks/reconciles existing observations before evaluating overdue; no false MISSING when fulfillment evidence already exists | No v1 change |
| Arrival after deadline | Keep the arrival and mark current fulfillment satisfied if qualifying; preserve lateness/missed-deadline history | No v1 change |
| Clock/order | Use agreed event time for business timeliness; keep received/published time for transport lag. Never order solely by publication/HTTP arrival time or infer lifecycle from event name | Airflow mapping remains responsible for calculator start/end values |

Phase snapshots and observation identity provide bounded idempotency without a universal receipt table. Phase 0 must verify event IDs are stable and how long replay protection is needed. If cross-observation uniqueness or arbitrarily many same-phase events is required, add a small receipt table with a matching retention contract **only then**. Identical means semantic JSON equality plus invariant scalar equality; key order is irrelevant, missing and explicit empty maps remain distinct. Whole-request hashes are optional implementation aids, not new business identity.

The first feed's occurrence key must identify a window unambiguously (including any required vendor/region/slot), not merely a calendar date. A registration policy owns the expected deadline; arrival messages cannot extend it. Row locking/conditional writes serialize expectation fulfillment, late registration, and overdue evaluation.

### 6.3 Proposed processing flow

```mermaid
flowchart TD
    X["Authorized producer / Airflow adapter"] --> API["Resolve tenant and registered workload"]
    API --> K{"Execution or delivery?"}
    K --> EX["Validate start / completion and immutable phase"]
    K --> DE["Validate arrival and quality evidence"]
    EX --> TX["One DB transaction: observation + occurrence reconciliation + breach intent"]
    DE --> TX
    EP["Independent expectation registration"] --> O[("Expected occurrences")]
    O --> TX
    O --> SW["DB due-time sweep"]
    SW --> TX
    TX --> POST["After commit: cache invalidation / notification wakeup"]
    TX --> BR[("Durable breach intents")]
    BR --> SEND["Retryable log / confirmed alert channel"]
    TX --> Q["Typed observation and occurrence queries"]
```

Expectation registration must not be a task that runs only after a feed arrives. Use an independently running Airflow scheduling task or another confirmed catalogue owner to register a finite upcoming set. After scheduler downtime, backfill the agreed detection interval and reconcile arrivals. Monitor registration coverage/heartbeat: an empty expectation table cannot prove that every feed arrived. Defer a service-owned recurrence/calendar engine unless no reliable external expectation owner exists.

### 6.4 Parent batches and children

A parent reference identifies **one physical batch execution**, not a batch name, reporting window, shared correlation ID, or upstream context parent. Validate same trusted tenant, parent type BATCH, and non-self/cycle relationships. For the initial new-observation path, use a same-store optional parent observation reference when required; register parent first or return an explicit retryable unresolved-parent error. Cross-store links to legacy calculator children require an explicit reference including calculator run ID and reporting date and can be deferred until a concrete use case requires them.

Distinguish activity containment from input consumption: a batch may consume a delivery that arrived before the batch existed, and several batches may consume the same dataset. That is not automatically physical parentage. If the first batch needs those links, validate and design explicit input references or audited later attachment rather than assigning a false parent or requiring the original delivery to be resent. A general dependency graph remains deferred.

In the first batch slice, parent outcome comes from its producer; child status is informational. A successful parent with a rejected feed child must remain visibly inconsistent rather than silently recomputed. To claim child-derived completion or completeness, the producer must supply a stable expected-child set/cardinality, attempt inclusion rules, and a membership-close condition. Then expected child occurrences can represent absent children, and a small explicit rollup can define required/optional children and failure precedence. Do not infer completeness from whatever rows happen to exist. No scheduling, triggering, dependency resolution, or graph traversal engine is proposed.

## 7. Representative API contracts

### 7.1 Existing calculator integration stays valid

These are **current v1** requests, with illustrative IDs and times. Under the configured capital alias, region and cycle are preserved. A new start returns 201; exact identity replay returns 200. A successful completion returns 200, same-status replay returns 200, changed terminal outcome returns 409.

```http
POST /api/v1/runs/start
Authorization: Basic <service credentials>
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "runId": "capital-attempt-1-split-a",
  "calculatorId": "producer-calculator-42",
  "calculatorName": "capitalcalcmedium",
  "frequency": "DAILY",
  "reportingDate": "2026-11-11",
  "startTime": "2026-11-12T08:00:00Z",
  "slaTime": "T+1@09:30",
  "runNumber": "1",
  "region": "AMER",
  "correlationId": "capital-logical-attempt-1",
  "runParameters": { "calcType": "B3F", "run-category": "CORE" },
  "additionalAttributes": { "odRunId": "od-42" }
}
```

```http
POST /api/v1/runs/capital-attempt-1-split-a/complete
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "reportingDate": "2026-11-11",
  "endTime": "2026-11-12T08:20:00Z",
  "status": "SUCCESS"
}
```

Existing consumer requests remain:

```http
GET /api/v1/calculators/batch/runs?reporting_date=2026-11-11&frequency=DAILY&run_number=1&keys=capital
GET /api/v1/calculators/capitalcalcmedium/runs?reportingDate=2026-11-11&limit=20
GET /api/v1/analytics/calculators/capital/executions?frequency=DAILY&days=30
```

The first returns the existing calculator map with dimension/cycle entries, the second physical runs with its existing curated top-level attributes, and the third physical executions. Do not insert feed deliveries or parent batches into any of those v1 results. `runResults`, completion metadata, and `include=attributes` become valid **only after the attribute plan is implemented**; they are not part of the current examples.

### 7.2 Proposed arrival-only feed

All v2 routes and payloads below are **design examples**, gated by phase 0. Definitions are configured server-side; authenticated tenant is used for every request. Register an expectation independently, before its deadline:

```http
PUT /api/v2/workloads/vendor-prices/occurrences/2026-11-12-close
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "windowStart": "2026-11-12T00:00:00Z",
  "windowEnd": "2026-11-13T00:00:00Z",
  "expectedBy": "2026-11-12T18:00:00Z"
}
```

Only the authorized expectation owner can register this workload's deadline. First PUT creates; identical PUT replays; conflicting frozen deadline/window returns 409. Schedule corrections/cancellations require an explicit audited operation, not an arrival override. A workload may omit windows for a one-off occurrence, but must still have an unambiguous key and deadline for missing detection.

The delivery has no start/completion pair or calculator fields:

```http
POST /api/v2/workloads/vendor-prices/observations
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "observationId": "delivery-761",
  "eventType": "ARRIVED",
  "occurrenceKey": "2026-11-12-close",
  "arrivedAt": "2026-11-12T18:07:00Z",
  "validationStatus": "PASSED",
  "dataAsOf": "2026-11-12T17:55:00Z",
  "producerEvent": {
    "source": "feed-ingestor",
    "id": "receipt-evt-761",
    "eventTimestamp": "2026-11-12T18:07:00Z",
    "publicationTimestamp": "2026-11-12T18:07:01Z",
    "contextId": "feed-context-761"
  },
  "results": { "dataset": "prices", "rowCount": 12000 },
  "metadata": { "validationCode": "OK" }
}
```

New observation returns 201; replay returns 200 with original server receipt time. A PASSED delivery fulfills this example's valid-delivery expectation at 18:07, while recording seven minutes of lateness. FAILED means physically arrived but invalid; UNKNOWN does not prove valid fulfillment. A replacement file uses a new observation ID and the same occurrence key.

```http
GET /api/v2/workloads/vendor-prices/observations?occurrenceKey=2026-11-12-close&limit=20&include=attributes
GET /api/v2/workloads/vendor-prices/occurrences?from=2026-11-12T00:00:00Z&to=2026-11-13T00:00:00Z
```

Proposed occurrence response excerpt after delivery (projection fields are illustrative):

```json
{
  "workloadId": "vendor-prices",
  "workloadType": "FEED",
  "occurrenceKey": "2026-11-12-close",
  "expectedBy": "2026-11-12T18:00:00Z",
  "fulfillment": "SATISFIED",
  "timeliness": "LATE",
  "firstArrivedAt": "2026-11-12T18:07:00Z",
  "firstAcceptedAt": "2026-11-12T18:07:00Z",
  "qualifyingObservationId": "delivery-761",
  "latenessMs": 420000,
  "missedDeadline": true
}
```

At 18:05 with **no observation**, the occurrence query instead returns `fulfillment=UNSATISFIED`, `temporalState=OVERDUE`, `reason=MISSING`, and no observation ID. A failed-validation arrival has `reason=INVALID` rather than pretending nothing arrived. A query must return registered occurrences, not only a join of observations. A feed with no registered occurrence can still have a valid observed delivery; its arrival-deadline evaluation is UNGRADED, not ON_TIME or MISSING.

### 7.3 Proposed batch execution

```http
POST /api/v2/workloads/end-of-day/observations
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "observationId": "batch-31",
  "eventType": "STARTED",
  "startTime": "2026-11-12T18:10:00Z",
  "producerEvent": { "source": "airflow", "id": "batch-31-start" },
  "parameters": { "scope": "close" },
  "metadata": { "dagId": "end_of_day" }
}
```

```http
POST /api/v2/workloads/end-of-day/observations
X-Tenant-Id: FINRCA
Content-Type: application/json

{
  "observationId": "batch-31",
  "eventType": "COMPLETED",
  "endTime": "2026-11-12T18:35:00Z",
  "status": "SUCCESS",
  "producerEvent": { "source": "airflow", "id": "batch-31-complete" },
  "results": { "tasksProcessed": 8 }
}
```

For a server-configured duration budget PT30M with no added grace, this example's duration is 1,500,000 ms and frozen duration deadline is 18:40. Calculator percentage/band defaults are not implicitly applied. Both requests omit reporting date, frequency, dimensions, and run number. No occurrence is required for this ad hoc batch. A scheduled batch can reference a separately registered occurrence with an absolute completion deadline.

```http
GET /api/v2/workloads/end-of-day/observations?limit=20
GET /api/v2/workloads/end-of-day/observations/batch-31
```

Proposed response excerpt:

```json
{
  "workloadId": "end-of-day",
  "workloadType": "BATCH",
  "observationId": "batch-31",
  "observationKind": "EXECUTION",
  "status": "SUCCESS",
  "startTime": "2026-11-12T18:10:00Z",
  "endTime": "2026-11-12T18:35:00Z",
  "durationMs": 1500000,
  "sla": { "rule": "DURATION", "deadline": "2026-11-12T18:40:00Z", "state": "ON_TIME" }
}
```

If physical child linkage is confirmed, child ingestion may carry `parent: {"workloadId":"end-of-day","observationId":"batch-31"}` and queries may filter by that exact parent. A minimal first batch needs neither a child endpoint nor a rollup engine.

### 7.4 Consumer contract principles

Use a common envelope with `workloadId`, `workloadType`, `observationKind`, and stable IDs; keep useful typed payloads (execution timing/outcome, delivery arrival/validation/data age). Omit non-applicable fields rather than inventing zero duration/frequency. New SLA responses explicitly distinguish PENDING/UNGRADED from ON_TIME; do not change v1 enum strings silently.

Start with per-workload observation history/detail and occurrence-range queries. Use server defaults and bounded ranges/limits, stable ordering `(receivedAt, observationId)`, and a cursor if the first consumer needs pagination. Filter on relational occurrence, parent, kind, and status fields actually used by that consumer; do not accept arbitrary JSON-path query expressions. A cross-type dashboard can compose these views; add a bounded multi-workload query only when required. Legacy calculators continue to use v1 until a separately reviewed v2 projection is useful. Then dispatch explicitly to the calculator repository or new observation repository; do not promise a cross-store global cursor without designing its ordering.

## 8. Persistence, attributes, SLA, aggregation, and caching changes

### 8.1 Persistence boundaries and cost

After contract validation, use the existing PostgreSQL and service:

| Proposed addition | Why it is needed / initial access path |
|---|---|
| `workload_observations` for new feed/batch observations | Identity, immutable phase snapshots, execution/delivery fields. PK/unique identity `(tenant, workloadId, observationId)`; history index `(tenant, workloadId, receivedAt DESC, observationId)`; occurrence and optional parent indexes only when queried. Conditional transitions enforce terminal immutability. |
| `workload_occurrences` when missing detection is in scope | Identity exists before events. Unique `(tenant, workloadId, occurrenceKey)`; indexed outstanding `expectedBy` for due sweep and workload/time-range consumer lookup. Persist frozen policy facts, current fulfillment and accepted-observation reference. |
| `workload_breaches` for new subjects | Existing run-required calculator breach table cannot represent missing work. Typed nullable observation/occurrence subject with exactly-one-subject constraint; stable unique `(tenant, subject, rule, frozen deadline)` incident identity; durable notification status/attempts. Avoid inventing a fake calculator run ID. |

These are three small responsibilities, not a new event platform. Keep new tables unpartitioned initially **if measured volume/retention fits**: global scoped identity, indexes, and batched retention are simpler than importing calculator daily partitions. Phase 0 must size deliveries/day, payload bytes, replay horizon, and retention; if those measurements justify partitioning, select a time key and matching uniqueness design before DDL approval. Received-time partitioning and stable physical identity need reconciliation; merely adding the partition date to the PK weakens global deduplication.

Do not rename/repartition/copy `calculator_runs` in the first release. Fix and verify its runtime partition provisioning, historical-range provisioning, and retention separately before relying on long-lived operation. New workloads should not depend on a synthetic calculator reporting date. Raw calculator retention remains business-date-based; a new delivery retention policy should follow the agreed event/receipt/audit lifetime. Do not prune an unresolved expected occurrence or active observation merely because its logical business window is old.

Keep enough identity/incident information to cover the producer's maximum retry horizon, even if large payloads expire earlier. Define ordered cleanup for observations, occurrences, parent references, and breach audit; prevent dangling references and do not cascade-delete audit accidentally. Replays beyond retention must have a documented reject/reprocess policy. Aggregate and incident retention must be explicit rather than assumed to follow raw rows.

Relational columns belong to identity, tenant authorization, lifecycle transitions, due-time scans, ordering, foreign references, and demonstrated filters. JSONB belongs to original inputs, outcomes, metadata, and variable diagnostics. Promote another attribute only for a real query/constraint, with a corresponding query/index and measured plan. Do not add catch-all GIN indexes or an entity-attribute-value schema. Budget JSON serialization and storage using actual samples, p95 sizes, and TOAST/query measurements; this review does not claim a latency or scale target from source alone.

### 8.2 Preserve the attribute-storage plan's useful decisions

Retain its `run_parameters` + proposed `run_results` + `additional_attributes` calculator contract. Implement it as an independent additive change if selected; do not claim genericization supplies the missing code. Preserve these semantics for new observations as well:

| Source | Calculator existing plan | New-observation equivalent |
|---|---|---|
| Original start `context.data` | `run_parameters` | Immutable `parameters` snapshot for EXECUTION |
| Completion `context.data`, including nested `inputAttributes` | Proposed `run_results` | Immutable `results` at completion |
| Arrival `context.data` / delivery payload | No current calculator equivalent | `results` at ARRIVED, with provenance explicitly labeling it as delivery evidence |
| Start / completion `event.additionalData` | `additional_attributes.start` / `.completion` | `metadata.start` / `.completion`; delivery uses `.arrival` |
| Root orchestration metadata / guard strays | Keep existing `additional_attributes` root | Explicitly owned root metadata; no overwriting reserved phase/provenance keys |
| Event envelope and context identity | Not comprehensively covered by the attribute plan | Immutable provenance per phase: original event envelope/context headers plus source timestamps; server receipt time separate |

For calculators, any additional envelope-provenance field is a **follow-up contract extension**, not something already in the attribute plan. Keep `additional_attributes.start` directly equal to start additionalData so existing proposed JSON Pointer paths remain valid; place envelope provenance in a separate reserved namespace if added. Store phase snapshots atomically with the accepted lifecycle change, use targeted UPDATEs, and never reserialize/rewrite start-owned columns on completion. A failed read conversion must not become permission to overwrite originals with null.

Preserve nested structures, arrays, numbers, strings, case, null versus explicitly empty objects, and literal dotted keys. Do not flatten, merge echoed completion inputs back into start, or infer that requested workers equal observed executors. Strict write serialization must fail before commit; size limits are defined on actual serialized UTF-8 bytes. The attribute plan proposes 64 KB per completion map; that limit is **planned**, not current. Validate start/arrival limits and total-request limits during first-producer sizing rather than silently dropping oversized data.

Consumer exposure remains explicitly configured and opt-in, using the plan's groups `parameters`, `results`, `metadata` with public names mapped to JSON Pointers. `/start/overrides/databricks.num_workers` addresses the literal dotted key; `~0` and `~1` handle tilde/slash keys. No wildcards, fallback expressions, normalization, or automatic exposure of full raw metadata. Validate mappings on startup. Selecting a whole object exposes all its descendants, so prefer specific leaf mappings for evolving/noisy metadata. Test the allowlist against job links, users, tenant environment values, and runtime overrides.

Snapshot provenance is immutable; the **public projection** may change when configuration changes. A pointer spelling change does not make old snapshots contain the new key. Preserve established historical mappings or version the projection deliberately; do not silently backfill input provenance. Include mapping revision in new cache namespaces or invalidate/warm affected entries on deployment. The calculator attribute plan's unchanged cache keys can temporarily retain old projections until TTL/eviction; a mapping-removal requirement with immediate effect needs an explicit invalidation/restart procedure. For collapsed calculator splits, retain only attributes identical across all observed splits as the existing plan specifies; physical history remains available for differences.

### 8.3 Separate SLA types and expected-but-missing evaluation

| Rule | Subject and timing anchor | Fulfillment / failure semantics |
|---|---|---|
| Execution duration | Physical execution; frozen budget from actual start | End within budget versus still-running overdue. Does not measure whether work started late. Calculator buffering remains in its adapter. |
| Arrival deadline | Expected occurrence; absolute expectedBy fixed independently of actual arrival | Distinguish physical first arrival from first acceptable delivery. Missing if no arrival, invalid/unfulfilled if only failed validation, late if qualifying delivery is after cutoff. |
| Scheduled completion | Optional expected batch/calculator occurrence; absolute deadline independent of actual start | Detect not-started and running-past-cutoff separately. Do not substitute duration SLA. Only add for a confirmed scheduled workload. |
| Freshness | Data timestamp of latest accepted usable delivery, evaluated against now or an explicit consumer reference time | `now - dataAsOf` versus a stated limit; recent transport arrival can still contain stale data. Scope dataset/window and timestamp trust explicitly. Defer active freshness alerts unless required by first feed. |

Initial new policies should be explicit server-owned values: duration budget or absolute occurrence deadline; no JSONPath/SpEL/general expressions, dynamic producer deadline extension, or historical inference of expected schedules. Freeze the policy revision, raw basis, resolved instant, and relevant timezone/window facts. A later config edit applies to future expectations, not previously frozen promises. Any grace is a named policy fact with defined boundaries, not copied calculator late-band arithmetic.

**Missing evaluation:** sweep outstanding occurrences by `expectedBy < now`, not recent reporting date and not Redis membership. An arrival exactly at the cutoff is on time under the proposed rule. Lock/reconcile with qualifying observed deliveries, record a unique breach intent in the same transaction, and commit. Repeated sweeps and multiple replicas must not create duplicate incidents. Start with a bounded indexed DB sweep; Redis deadline acceleration is optional after measured need, never the only inventory. Enable this evaluator specifically for new workloads without silently enabling calculator live detection, which is intentionally off in current configuration.

**Late / out-of-order evidence:** event-time timeliness and transport observability are distinct. If an on-time producer arrival reaches this service after a missing alert fired, correct current fulfillment/timeliness and mark that incident resolved/corrected; preserve original evaluated-at facts and notification audit. Do not send a second arrival breach for the same occurrence/rule. If producer timestamps cannot be trusted, use an agreed receipt-time policy and identify its limitation; discovery must settle this before alerting. Batch duration/completion and feed validation rules need separate incident identities where both apply.

**Durable alerts without a broker:** commit new-workload breach intent transactionally with the state change. Notify after commit; a bounded scheduled dispatcher retries pending/failed intents with row claims and recorded attempts. Reuse `AlertSender` only through an explicit typed alert payload/adapter rather than fabricating calculator IDs. Log delivery can remain the initial channel if agreed; external notifications need their own accepted integration. Sender failure must not roll back the incident. Delivery is at-least-once; use a stable incident ID for downstream deduplication, and define whether resolved/corrected incidents awaiting delivery are suppressed or sent with current state. No exactly-once notification claim.

Repair the analogous existing calculator alert transaction separately before promising calculator alert durability. Spring events may remain useful wakeups and invalidation notifications; the pending-row scan provides recovery after process death. A new broker/outbox framework is unnecessary for this bounded database-backed notification requirement.

### 8.4 Aggregation and historical profiles

Keep existing calculator profiles and their dimensions/frequency lookbacks. Resolve the failed-run baseline mismatch through a separately reviewed correction; do not mix new arrival observations into calculator duration statistics. Profile samples should reflect equivalent physical executions; feed window SLIs should reflect equivalent expectations.

For the first feed, compute a bounded raw occurrence summary: expected count excluding explicitly cancelled expectations, fulfilled count, on-time accepted count, late accepted count, invalid/unfulfilled count, and missing count. State each denominator; missing work must remain in it. Count qualifying occurrences once even with repeated deliveries. Retain per-delivery attempts and validation diagnostics separately. A feed with UNKNOWN validation cannot be treated as accepted; an observation with no registered expectation cannot inflate expected/on-time counts.

For the first batch, expose raw execution duration/outcome and authoritative parent state. Add a simple batch duration profile only if the consumer needs an estimate and the samples are comparable. Do not average child durations to predict parent wall-clock duration or reuse calculator UTC clock profiles as feed arrival commitments. If historical arrival estimates are later useful, preserve window-relative/DST/calendar meaning rather than averaging business timestamps blindly.

Build materialized daily tables only after query measurements justify them. When added, include tenant, workload ID/type, correct time/window basis and policy revision as needed; retain sum/count denominators and recompute a settling window matching real maximum lateness. Late corrections outside that window need targeted repair. Keep old `calculator_sli_daily` exclusively calculator-backed until an explicit migration; no forced aggregate unification in the first milestone.

### 8.5 Caching and operational behavior

- Begin new occurrence queries DB-backed if their indexed cost is acceptable. If caching is needed, cap expiry at the **next deadline/freshness transition** as well as a short live TTL. Time passing can change OVERDUE without an ingestion event; event invalidation alone is insufficient. A missed sweep must not make an overdue query look WAITING indefinitely.
- New history caches can reuse the generation algorithm under a new namespace, scoped by trusted tenant, workload ID, projection revision, and every response-affecting filter. Capture generation before the DB read. Invalidate after observation/occurrence/breach commits, including late-registration reconciliation and parent changes that affect a cached parent view. Keep authorization checks before cache access. No v1 cache-key mass rename is needed for new-only workloads.
- Cache owned typed projections rather than unfiltered raw snapshots. Apply allowlisting consistently on hit and miss. Use either one canonical allowlisted snapshot with final include stripping (as planned for calculators), or distinct keys if projections differ; never cache a permissive response and serve it under a restrictive contract accidentally.
- Treat Redis as an accelerator with explicit DB fallback. New active metrics should count physical observation IDs, not calculator/frequency set members; no TTL on a whole shared set should define authoritative liveness. Reconcile state after Redis loss and failed pre-commit effects. Cache invalidation is eventually consistent; expose measured refresh bounds instead of promising immediate reads after write.
- Monitor accepted/rejected/replayed/conflicting observations, transport lag, outstanding/overdue occurrences, expectation-registration coverage/heartbeat, oldest unevaluated deadline, sweep backlog, durable pending alerts and retry age. Use bounded type/rule/outcome labels; put run/event/context identifiers in structured logs. Preserve request correlation and add workload/occurrence provenance.
- Scheduled execution must be safe across actual deployment replicas. Conditional writes/uniqueness protect incident creation; claim notification rows transactionally. Serialize destructive/aggregate maintenance with a confirmed deployment singleton or a PostgreSQL coordination mechanism. No new scheduling infrastructure is required. Validate Redis environment/property behavior and partition maintenance in deployment readiness.

## 9. Backward-compatible phased migration

Each phase is independently reviewable and can stop without changing calculator consumer contracts. Proposed migration version numbers must be allocated from the actual repository at implementation time; do not reuse numbers from stale plans.

| Phase | Deliverable / exit evidence | Rollout and rollback boundary |
|---|---|---|
| **0 — Contract validation (first required step)** | One real feed lifecycle including never-arrived expectation, failed validation, correction/replacement, stable IDs, timestamp semantics, schedule owner and retry guarantees; one real batch lifecycle and explicit parent authority/membership decision. Quantify volume, payload size, retention and query requirements. Agree tenant authorization scope and alert delivery target/latency. Produce approved example fixtures/API/error contract before DDL/API commitment. | Documentation/fixtures only. If no producer can independently declare expectations, resolve that owner before promising missing-feed support. |
| **1 — Calculator characterization and focused readiness fixes** | Capture v1 request/response behavior, duplicate/conflict semantics, alias/dimension/cycle/split/rerun projections, timing grades and caches. Independently review atomic start and terminal safety, runtime/historical partition provisioning, actual retention, active-run sweep horizon, durable calculator breach recording, replica coordination. Implement the attribute plan as its own optional additive change if selected. | Do not bundle enum/tenant/query semantic changes under generalization. Fixes need explicit regression expectations. Use additive migrations and normal feature flags; preserve original data. No schema renames. |
| **2 — Arrival-only feed vertical slice** | Register one server-owned feed definition and trusted tenant. Add observation/occurrence/breach persistence only as validated; ingestion, expectation registration, DB due sweep, durable alert dispatcher, typed history/occurrence query and explicit exposure. Include missing-with-no-events and Redis/process-failure recovery. No calculator dual writes or new feed duration profiles. | Deploy schema first, compatible app next, then expectation owner and producer. Shadow-evaluate with notifications suppressed; reconcile stored arrivals and expectation coverage before enabling alerts. Feature flags scoped to new path; stop new ingestion/evaluator/notifications independently while retaining records for replay. |
| **3 — First batch execution** | Registered batch definition using execution shape, start/completion replay/conflict rules, configured duration policy, typed query. Add parent reference only if required; producer completion remains authoritative unless a reviewed manifest/rollup contract replaces it. | Onboard one producer, validate ordering/retry capability. Old calculators continue on v1; optional links never determine legacy calculator status. |
| **4 — Demonstrated extensions** | Freshness, async validation, expected-child rollups, materialized summaries, multi-workload queries, definition persistence/UI, or calculator v2 adapter only where phase-0/production evidence demands them | Separate contracts/migrations and measured benefit. No deadline to delete calculator tables/APIs. |

Phase 1 contains existing correctness work that affects production promises; it is not an instruction to implement the entire older hardening plan or to delay contract discovery until every unrelated cleanup is complete. A new feed slice may progress independently where it has isolated storage and verified operations. Existing calculator partition/alert gaps must be disclosed and corrected before claiming service-wide durability/retention.

**Attribute-plan rollout:** deploy additive nullable results schema before producers send new fields; complete service rollout before enabling producer completion payloads, since old pods cannot persist them. Existing rows remain null/unknown; never synthesize historical results from echoed inputs. Default v1 responses remain unchanged, with curated attributes opt-in. New-read cache namespaces or a controlled invalidation handle projection changes. Roll back producer field emission/feature exposure before rolling back app readers/writers; retain additive columns.

**Tenant migration:** new workloads use trusted tenant scope from day one. If legacy v1 must become tenant-isolated, inventory/backfill null tenants, resolve colliding names/run IDs, add tenant predicates/uniqueness and aggregate dimensions, version all affected cache keys, and update credential mappings/consumers in a separate coordinated migration. Adding a required header alone is insufficient and would break current clients. Do not aggregate v1 data into a supposedly isolated v2 cross-type API until that boundary is correct.

**Avoid dual authority:** one write path owns a calculator run; one owns each new observation. Do not route identical events to both tables and reconcile them indefinitely. A future calculator migration needs an explicit stable identity map, shadow read comparisons, cutover boundary, rollback ownership, historical projection checks, and preservation of reporting-date partition hints. It is not necessary for first feed/batch support.

## 10. Acceptance scenarios and verification strategy

### 10.1 Meaningful acceptance scenarios

| Scenario | Expected evidence |
|---|---|
| Legacy calculator start/complete | Same status codes/default SUCCESS, reporting-date validation, timing fields and v1 response shapes; no feed/batch rows leak into queries. |
| Concurrent calculator starts and delayed replay | Exactly one creator/event after the separate atomic-start fix; terminal run cannot regress. Replay compatibility remains specified. Use real concurrent transactions, not only mocks. |
| Calculator splits, reruns, cycles, aliases | Physical rows retained; existing dimensional/cycle suppression and rerun selection preserved. Different split attributes are visible in physical history and intersect only where identical in a collapsed projection. Characterize the current split breach-flag omission and review any correction explicitly. |
| Immutable calculator attributes | Real MEG pair round-trips start parameters and metadata; completion results/metadata commit atomically after attribute work. Nested inputAttributes and literal dotted overrides remain addressable. Serialization failure rolls back; absent versus empty maps differ. No raw job/user/environment metadata leaks. |
| Arrival-only feed | No start, frequency, reporting date, dimensions or run number; correct received timestamp and optional dataAsOf; duration absent. PASSED, FAILED and UNKNOWN validation stay distinct. |
| First-ever feed never arrives | Independently register an expectation with no prior feed history/events; after cutoff query is overdue and exactly one durable missing incident is created without dashboard traffic. |
| Arrival on boundary / late / invalid | Exact cutoff is on time under agreed rule; one tick beyond is late. Invalid delivery proves arrival but does not fulfill valid-delivery expectation. Later replacement fulfills it without rewriting earlier evidence. |
| Multiple deliveries / retry | Same observation/event replay produces no new row/alert; changed payload under same identity conflicts; a new physical attempt remains visible. One occurrence contributes once to fulfillment/compliance. |
| Delayed transport / out-of-order | On-time event received after missing detection corrects current state and resolves/corrects incident while retaining audit. Completion-before-start obeys validated retry/pending contract. Arrival before expectation reconciles on registration. |
| Definition/policy edit | Existing frozen cutoff and snapshot provenance do not move; future occurrences use revised policy. Unknown workload rejected. Arrival cannot override expectedBy. |
| Expectation owner absent | Registration heartbeat/coverage alert distinguishes no declared expectations from all feeds received; scheduler restart backfills the agreed interval. |
| Batch without calculator conventions | Start/completion accepted with no calculator fields; terminal conflict protected; duration SLA distinct from scheduled completion. Child-less ad hoc batch works. |
| Parent/child, if in scope | Exact physical parent link; cross-tenant/self/cyclic link rejected; missing required child stays absent unless independently declared. Child outcomes cannot silently replace producer parent completion. |
| Timestamp/DST/backfill | Explicit timezone/absolute cutoff correct at DST gap/overlap per approved contract; no imported 24-hour-roll assumption. Old business window and a long active batch remain monitored outside seven reporting days. |
| Redis loss and stale refill | Queries fall back to DB; missing evaluation still works. New generation cache never serves a refill under the current generation after it has been invalidated. Temporal cache expires at next due boundary even with no event. |
| Transaction rollback / process restart | No observation survives a rolled-back write; incident and state are atomic. Restart after commit but before async handling still finds pending alerts/overdue occurrences. No permanent dependence on a delivered Spring event. |
| Alert failure / two replicas | Failed sending preserves incident and retry state; concurrent scans create one incident and dispatch claims prevent concurrent sends. Possible repeat delivery after crash is deduplicable by incident ID. |
| Tenant collision | Same workload/physical/occurrence IDs under different authorized tenants remain isolated in DB, history, profiles, caches and parent checks; forged/missing scope fails on new routes. Legacy advisory behavior documented separately. |
| Retention/partition/large history | Required partitions are provisioned past +60 days and for valid historical calculator dates; retention preserves unresolved subjects and agreed audit/dedup horizon. Query plans measured at realistic volume/partition count. Oversized/malformed payload fails explicitly without partial writes. |

### 10.2 Existing coverage to retain and gaps to close

Existing tests cover many calculator semantics: [ingestion replay/validation](../../src/test/java/com/company/observability/service/RunIngestionServiceTest.java#L385), [split/rerun projections](../../src/test/java/com/company/observability/service/CalculatorStateServiceTest.java#L97), [missing-dimension padding](../../src/test/java/com/company/observability/service/ExpectedRunsServiceTest.java#L69), [SLA boundaries](../../src/test/java/com/company/observability/service/SlaEvaluationServiceTest.java#L38), [SLA spec forms](../../src/test/java/com/company/observability/service/SlaBaselineResolverTest.java#L54), [JDBC immutable columns](../../src/test/java/com/company/observability/repository/CalculatorRunRepositoryJdbcTest.java#L180), [history filters](../../src/test/java/com/company/observability/repository/CalculatorRunRepositoryJdbcTest.java#L261), and [Redis refill races](../../src/test/java/com/company/observability/cache/CalculatorRunHistoryCacheIntegrationTest.java#L60). Listener integration tests explicitly cover publication outside a transaction being ignored ([test](../../src/test/java/com/company/observability/cache/CalculatorRunHistoryCacheListenerIntegrationTest.java#L156)). They do not establish generic feed/batch support or concurrent-create correctness.

Verification for implementation phases:

1. Run focused unit/controller characterization tests for touched paths; preserve status codes, null/omitted JSON fields, filters, ordering, aliases, and default projections. Add genuine behavioral cases from the table rather than tests that repeat implementation.
2. Use real PostgreSQL concurrent transactions for identity, guarded transitions, occurrence-registration/arrival races, overdue evaluation, row claims, and rollback. Use Redis integration tests for generation/invalidation/temporal expiry. Add an end-to-end producer fixture → authenticated API → persistence → query → durable alert test for each onboarded workload.
3. Use deterministic clocks for business time and sweep boundaries. Test delayed publication/receipt separately from event time. Use the real MEG pair together; use synthetic matching starts for the unrelated CALC_EVENT/version-control completions. Do not pair files by their misleading names.
4. Verify Flyway on clean and populated schemas, additive rolling deployment, backfill partition creation and retention, namespace/mapping cache changes, and disable/rollback flags. Test process death after commit, Redis flush, missed async listeners, and multi-replica sweeps/dispatcher recovery.
5. Run `EXPLAIN (ANALYZE, BUFFERS)` with realistic workloads for history with/without date bounds, outstanding due-time scan, occurrence-range query and optional parent lookup. Measure p50/p95 ingestion/query latency, serialization/payload sizes, DB rows scanned, cache hit/miss and sweep backlog. Set rollout thresholds from baseline measurements and agreed alert SLO, not invented performance numbers.
6. Run the full Maven suite with required infrastructure and inspect skipped tests. JDBC base currently uses `postgres:16-alpine` ([base](../../src/test/java/com/company/observability/repository/PostgresJdbcIntegrationTestBase.java#L14)); verify migrations/query plans on the actual supported production PostgreSQL major as well. Some tests skip without Docker, while `CalculatorRunRepositoryDimensionalTest` uses a Spring context requiring configured infrastructure. Skipped/environment-failed suites are not passing verification.

**Verification performed for this review:** static source/migration/configuration/test inspection and document consistency/reference checks only. No application/database changes or runtime tests were needed or run for this documentation-only deliverable. Prior task-list test counts were not treated as current execution results. Future implementation must supply the runtime evidence above.

## 11. Material unresolved questions and deferred features

Ask these together during phase 0; answers may change the first feed/batch slice:

1. **Feed contract and fulfillment:** provide one real arrival/invalid/replacement lifecycle. Is arrival, validated availability, ingestion completion, or dataset publication the promise? Is validation atomic with arrival or a later event? Which stable IDs identify delivery, replacement, event and occurrence, and what retries/out-of-order events must be accepted?
2. **Expectation ownership and calendar:** who independently declares what should arrive when, including no-event cases? What timezone, holidays, intraday slots, cancellations, late-registration/backfill horizon and schedule-change rules apply? How is missing registration itself detected?
3. **Batch authority and membership:** does the parent have an authoritative start/completion or is it derived from children? Is the child set known and closed, can one delivery belong to multiple batches, are retries substitutes, and do missing/invalid optional versus required children affect outcome? Are legacy calculator children needed in the first release?
4. **Trust and operational contract:** which credential maps to tenant; what do the several event/context tenant values mean; which producer timestamp is authoritative and clock-bounded? What are event volume, payload size, maximum execution/late-delivery/retry horizons, retention, query volume, required alert latency/channel, and actual deployment replica/scheduler arrangement?

These are unresolved requirements, not reasons to invent producer guarantees. The current samples even use `FINRCA` in context data and `FRCA` in event metadata; automatic tenant normalization would be an unsupported policy decision.

Explicitly deferred unless the first confirmed use case requires them:

- General schedule/calendar or rules engines; recurrence configuration for arbitrary workloads.
- Event sourcing, universal event journals, new brokers, microservices, or new infrastructure.
- Plugin/handler registration frameworks and user-defined workload types.
- Arbitrary multidimensional querying, automatic attribute promotion/indexing, schema registries, or payload transformation DSLs.
- Batch orchestration/dependency engines, arbitrary DAGs/many-to-many parentage, automatic child-derived completion, and inferred expected splits/children.
- Freshness alerts, async validation, generic correction events, and pending out-of-order completion storage beyond the first validated contract.
- Cross-workload global history/pagination, new aggregate tables, percentile/ML estimates, definition CRUD/UI, wholesale renaming/repartitioning, and migration of every calculator to v2.

## 12. Final recommendation

**Retain** the single Spring/JDBC service, PostgreSQL/Flyway, Redis as best-effort acceleration, frozen deadlines, raw physical history, explicit DTOs, calculator profiles, and allowlisted JSONB exposure direction.

**Generalize** stable definition/physical-observation/optional-occurrence identity, trusted tenant scoping for new workloads, immutable phase provenance, absolute-deadline comparison, durable breach intent, and measured query/cache mechanics. Keep the shared core small and derive it from the first actual producers.

**Keep calculator-specific** reporting-date partitions, DAILY/MONTHLY/EOM and T+N rules, cycle normalization/awareness, region/run-type guards, split/rerun/alias projections, historical-profile semantics, existing replay behavior and v1 contracts. Treat the attribute plan as planned work with a sound snapshot/exposure design, not as an implemented generic event model.

**Smallest useful first milestone:** first approve real feed/batch contracts and operational ownership; then onboard one arrival-only feed with independently persisted expectations, invalid/late/missing handling, a bounded DB evaluator, durable notification intent and typed consumer query. Prove it works when no event ever arrives and when Redis or an async listener is lost. Add the first authoritative batch execution through the same bounded observation mechanics once its contract is validated. No calculator-table migration, broker, plugin system, or general rule framework is required for that outcome.
