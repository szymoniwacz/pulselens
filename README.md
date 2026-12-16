# PulseLens

PulseLens is an event analytics application built with Ruby on Rails and ClickHouse. It collects application events through an authenticated HTTP API and provides filtered analytics, activity charts, unique user counts, and event breakdowns through a web dashboard. PostgreSQL manages application metadata and API authentication. The current version supports local operation with synthetic data.

**Status:** Implemented local MVP; no public deployment. The API, dashboard, synthetic generator and real-database tests are available. See [completion evidence](docs/mvp-completion.md).

## Key features

- One-time API key creation, digest-only storage and authenticated, application-scoped HTTP ingestion.
- Whole-batch validation and synchronous insertion into ClickHouse (up to 1,000 events per HTTP request).
- Exact event and unique-user counts, UTC daily activity charts and top-event breakdowns; filter by name, platform and country.
- A server-rendered dashboard sharing the same analytics service as the API.
- Reproducible synthetic data generation in batches of at most 10,000 rows, with real PostgreSQL/ClickHouse integration tests.

## Measured results

| Evidence | Observed result |
|---|---:|
| Verified synthetic events / distinct event UUIDs (CI) | 1,000,000 / 1,000,000 |
| Generation and synchronous insertion (CI) | 11.019 s |
| Generation and synchronous insertion (local Intel Mac) | 28.957 s |
| Local ClickHouse client HTTP time per query (median, six query workloads, repeats 2–5) | 27.09–41.91 ms |

The verification ran on synthetic data in two applications. Local and independent CI query runs produced identical exact aggregate results. Generator measurements use direct insertion, **not HTTP ingestion throughput**. Query times include the ClickHouse HTTP request and response but exclude Rails rendering, authentication and JSON parsing; they are not dashboard latency or production performance guarantees. Environments and workloads are not a controlled hardware comparison.

[Generator evidence](#observed-million-event-verification) · [Query benchmarks, methodology and raw reports](docs/query-benchmark.md#query-measurement-evidence)

## Architecture and versions

```mermaid
flowchart LR
    Client[HTTP client] -->|Bearer key / JSON batch| Rails[Ruby on Rails]
    Browser[Local dashboard] -->|UUID and filters| Rails
    Rails -->|Application metadata / key digest| PG[(PostgreSQL)]
    Rails -->|Validated synchronous inserts / typed queries| CH[(ClickHouse)]
    CH -->|Exact aggregates| Rails
```

| Component | Pinned version | Responsibility |
|---|---|---|
| Ruby / Rails | 3.4.13 / 8.1.4.1 | Synchronous API, validation and a server-rendered dashboard |
| PostgreSQL | 17.12 (Debian Bookworm image) | Application metadata and API key digests |
| ClickHouse | 26.8.46.6 | Event storage and exact analytical aggregations |
| Docker Compose | v2 with `up --wait` | Local dependencies and persistent database volumes |
| RSpec Rails | 8.1.0 | Request, service and real-database integration tests |

Rails owns authentication, validation and presentation. PostgreSQL handles transactional application metadata and API key digests; ClickHouse stores events and computes the exact aggregates. Readiness uses `SELECT 1` against both stores. There are no queues, workers or cross-database transactions.

Versions and dependency rationale are recorded in [project decisions](.ai/project/decisions.md). Gem dependencies are locked in `Gemfile.lock`; runtime and service versions are fixed in `.ruby-version` and `compose.yaml`. The ClickHouse storage boundary uses Ruby's existing Net::HTTP and JSON libraries, without adding a gem.

For an overview of the storage boundary and local setup, see [product architecture and walkthrough](docs/mvp-completion.md).

## Documentation

[Product architecture and walkthrough](docs/mvp-completion.md) · [Detailed API contracts and operations](docs/product-reference.md) · [Integration coverage](docs/integration-coverage.md) · [Reproducible query benchmarks](docs/query-benchmark.md)

## Clean local setup

Requirements: Linux or macOS, Ruby **3.4.13** with Bundler, and a running Docker engine with Compose v2. Ruby may be installed with your preferred version manager using `.ruby-version`. No Node.js or private AI workflow access is needed to run the product. Image CPU compatibility follows the [ClickHouse Docker requirements](https://clickhouse.com/docs/install/docker).

```bash
git clone https://github.com/szymoniwacz/pulselens.git
cd pulselens
cp .env.example .env
```

Edit `.env` and set **both** `POSTGRES_PASSWORD` and `CLICKHOUSE_PASSWORD` to local-only values. This file is ignored by Git and sourced by the shell wrappers, so quote values containing spaces or shell metacharacters. Keep the default usernames and ports unless you intentionally configure an alternative local setup.

```bash
bin/setup
bin/dev
```

`bin/setup` installs the locked gems into `vendor/bundle`, starts the Compose databases, prepares the development/test PostgreSQL databases and applies the versioned ClickHouse schemas. It does not reset an existing database or delete volumes. If `.env` is absent it creates the example and stops for configuration. `bin/dev` starts Rails on **127.0.0.1:3000**. Database ports are also published on loopback only (PostgreSQL 5432, ClickHouse HTTP 8123); no ClickHouse native port is published. If a port is occupied, stop the conflicting local service or adjust the documented configuration before starting.

## Create a demo application

After `bin/setup`, export your local configuration and run the operator command:

```bash
set -a
source .env
set +a
APPLICATION_NAME="Demo app" RAILS_ENV=development bin/rails applications:create
```

The command prints the application UUID and a cryptographically random 256-bit key (64 lowercase hexadecimal characters) once, only after a successful database insert. Save the key privately; PostgreSQL stores only its SHA-256 digest with a unique index. There is no command to recover, rotate or list plaintext keys. Do not paste the key into logs, screenshots, URLs or Git.

[Authentication contract](docs/product-reference.md#create-a-demo-application).

## Ingest events

After creating a demo application and starting `bin/dev`, set `API_KEY` privately to its saved key. Submit a JSON object with an `events` array (synthetic data only):

```bash
curl --fail-with-body http://127.0.0.1:3000/api/v1/events \
  --header "Authorization: Bearer $API_KEY" \
  --header 'Content-Type: application/json' \
  --data-binary @- <<'JSON'
{"events":[{"event_id":"00000000-0000-4000-8000-000000000001","name":"app_open","user_id":"synthetic-user-1","occurred_at":"2026-11-02T00:30:00+01:00","platform":"ios","country":"PL","properties":{"screen":"home"}}]}
JSON
```

A confirmed write returns HTTP 201 and `{"accepted":1}`. Use the same API key with the analytics example below to query the event (its UTC time is 2026-11-01 23:30). The example uses a fixed UUID; repeated submissions append duplicate events.

Requests are validated in full before insertion. A lost response can leave the write outcome unknown; the API does not retry automatically.

[Validation, limits, HTTP errors and write semantics](docs/product-reference.md#ingest-events).

## Query analytics

After creating an application, start `bin/dev` and supply the saved API key privately (do not include it in a URL or commit it). For example, in a shell with `API_KEY` already set:

```bash
curl --get --fail http://127.0.0.1:3000/api/v1/analytics \
  --header "Authorization: Bearer $API_KEY" \
  --data-urlencode 'from=2026-11-01T00:00:00Z' \
  --data-urlencode 'to=2026-11-04T00:00:00Z' \
  --data-urlencode 'platform=ios'
```

The response contains integer `total_events`, `unique_users`, `daily` (objects with `date`, `events`, `active_users`) and `top_events` (objects with `name`, `count`). For an application without events, the counters and daily buckets are zero and the top list is empty. Use the generator below to populate a demo dataset.

Use a positive half-open UTC range of at most 90 days. Optional filters combine with AND; exact uniques use `uniqExact`. The three queries do not promise a common snapshot during concurrent writes.

[Analytics contract and query semantics](docs/product-reference.md#query-analytics).

## Local dashboard

After `bin/setup` and `bin/dev`, open <http://127.0.0.1:3000/>. Create at least one demo application using the operator command above and populate it through HTTP ingestion or the generator. Select the application by name and UUID, choose the UTC date range, optionally filter by exact event name, platform and country, then select **Apply filters**. To inspect the documented ingestion example, use 2026-11-01 as From and 2026-11-04 as To; for the generator example use 2026-11-01 and 2026-12-01.

**Local trust boundary:** the dashboard is deliberately unauthenticated. It is restricted to development/test and local requests; run the supplied loopback-bound Puma configuration, and never expose it through a public bind, tunnel or reverse proxy. Local callers may select any demo application. Public access would require separate authentication and authorization and is outside the MVP.

[Dashboard behavior and manual verification](docs/product-reference.md#local-dashboard).

## Liveness and readiness

```bash
curl --fail http://127.0.0.1:3000/up
curl --fail http://127.0.0.1:3000/ready
```

`/up` returns 200 when Rails is running without contacting either database. `/ready` returns JSON and 200 only after successful PostgreSQL and authenticated ClickHouse queries; otherwise it returns 503 with per-dependency `ok`/`unavailable` states. Responses and probe logs omit credentials, connection URLs and exception messages. Readiness responses are not cached.

[Dependency deadlines and probe implementation](docs/product-reference.md#liveness-and-readiness).

## Checks and build

The default specs exercise endpoint behavior, deadlines, failures and redaction without requiring live dependencies:

```bash
bin/check
```

After `bin/setup`, include the real PostgreSQL/ClickHouse integration specs:

```bash
RUN_SERVICE_SPECS=1 bin/check
```

`bin/check` runs RuboCop (Rails Omakase rules), RSpec and `RAILS_ENV=test bin/rails zeitwerk:check`. Individual commands, after exporting `.env` into your shell, are:

```bash
bundle exec rubocop
bundle exec rspec
RAILS_ENV=test bin/rails zeitwerk:check
RAILS_ENV=production SECRET_KEY_BASE_DUMMY=1 bin/rails assets:precompile
```

The last command builds static CSS assets; `SECRET_KEY_BASE_DUMMY` is for asset compilation only, not deployment. There is no JavaScript build or static typechecker in this Ruby scaffold; Zeitwerk validates Rails autoloading, not types.

The [cross-system coverage matrix](docs/integration-coverage.md) documents real-service journeys and failure cases. Tests use isolated local test databases; do not point test configuration at shared or production data.

[Targeted test commands, CI coverage and outage verification](docs/product-reference.md#checks-and-build).

## Run the public tests

Existing adapter checks still run without private workflow access:

```bash
bash -n scripts/*.sh tests/test-adapter.sh
bash tests/test-adapter.sh
bash scripts/check-workflow-leak.sh
```

The adapter tests use a local fixture; the leak check detects selected tracked private-workflow paths and is not a general secrets scanner.

## Configuration and data lifecycle

Setup and normal restarts preserve data in named volumes. Use only synthetic local data.

[Environment variables, persistence and explicit destructive reset procedure](docs/product-reference.md#configuration-and-data-lifecycle).

## ClickHouse event storage

The events table uses MergeTree, monthly UTC partitions, UUID application/event IDs, DateTime64(3, 'UTC') timestamps, String names/users/properties and LowCardinality(String) platform/country. JSON properties are serialized once as JSON text in a String column. The selected sorting key is `(application_id, occurred_at, name, event_id)`: application and bounded date filters are mandatory, whereas name is optional. The [sorting-key integration spec](spec/integration/clickhouse_sort_key_spec.rb) compares both candidates with 131,072 synthetic rows per table, two applications, eight event names and 28 days. In the [CI run for commit 276d80e](https://github.com/szymoniwacz/pulselens/actions/runs/45596923233), ClickHouse 26.8.46.6 reported these primary-key granule selections:

| Query shape | Date-first | Name-first |
| --- | --- | --- |
| Application + one day | 1/16 | 8/16 |
| Application + one day + event name | 1/16 | 1/16 |

Both keys returned the same counts for each shape. The date-first key is preferable for this workload; other distributions and wider ranges may behave differently. Granule selection is not a latency measurement. See the [completed query benchmark](docs/query-benchmark.md) for measured query times.

[Schema setup, HTTP client, deadlines and integration tests](docs/product-reference.md#clickhouse-event-storage).

## Generate synthetic data

After setup, create two distinct demo applications with `applications:create` as documented above. Save both UUIDs and their API keys privately. Set `APP_ONE_ID` and `APP_TWO_ID` to those UUIDs (not the API keys). In a shell with the local `.env` exported:

```bash
RAILS_ENV=development EVENT_COUNT=1000000 SEED=42 \
  FROM=2026-11-01T00:00:00Z TO=2026-12-01T00:00:00Z \
  APPLICATION_IDS="$APP_ONE_ID,$APP_TWO_ID" bin/rails events:generate
```

The count is the total across two existing applications. Use fresh applications for independent runs: repeated generation appends duplicates. Never blindly retry an ambiguous write.

[Generator inputs, determinism and write behavior](docs/product-reference.md#generate-synthetic-data).

### Verify a million events

The verification runner creates two new isolated test applications, invokes the real generator command and checks exact stored counts, distinct event IDs, returning users, dimensions and date range using ClickHouse. It does not print API keys or delete data. With local test services prepared and the environment exported:

```bash
RAILS_ENV=test bin/rails runner scripts/verify-generator.rb
```

On Linux, prefix with `/usr/bin/time -v` to record wall time and peak generator-process RSS (not ClickHouse server memory); on macOS use `/usr/bin/time -l`. The separate Generator verification GitHub Actions workflow runs this against real services for relevant pull requests and supports manual dispatch after merge. No latency target is asserted. This verifies the direct insert path, **not HTTP ingestion throughput**. Use the separate [HTTP ingestion example](#ingest-events) to exercise the authenticated HTTP path; the direct insertion measurements below do not cover it.

### Observed million-event verification

The [full million-event verification record](docs/product-reference.md#observed-million-event-verification) retains the original CI result table, dataset identity, exact software versions, link to the workflow run and measurement limitations.

## MVP limitations

See the [completion evidence](docs/mvp-completion.md) for verification of the source requirements and remaining evidence gaps. See [requirements](.ai/docs/project-requirements.md) and the [roadmap](.ai/project/roadmap.md).

- Local demo only: no public hosting, user accounts, roles or dashboard login.
- No real personal data, provider integrations, Kafka, queues or separate frontend.
- No deduplication or exactly-once guarantee. Inserts do not retry automatically: lost responses can leave writes unknown and repeated submissions can increase counters.
- No funnels, cohorts, retention/revenue analytics or materialized views.
- Query benchmark results are environment-specific, not HTTP throughput or a comparison with PostgreSQL. See [query benchmark](docs/query-benchmark.md).

## Project context and contribution

[Vision](.ai/project/vision.md) · [Product context](.ai/project/product-context.md) · [Scope](.ai/project/scope.md) · [Decisions](.ai/project/decisions.md) · [Glossary](.ai/project/glossary.md)

Review and merge remain with the owner. There are no automatic MVP releases; code rollback uses `git revert` and does not delete database volumes.

For authorized assisted development, follow [AGENTS.md](AGENTS.md). [Workflow setup](docs/setup.md), [adapter architecture](docs/architecture.md) and [automation setup](docs/automation-setup.md) describe the private workflow integration. After setup, `.ai/README.md` is its local entry point. This access is not required for the application or public checks above.

## License and maintainer

[MIT](LICENSE). Copyright ©2026 Szymon Iwacz. Maintainer: [szymoniwacz](https://github.com/szymoniwacz).
