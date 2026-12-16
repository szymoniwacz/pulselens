# PulseLens — product reference

This reference contains the detailed API contracts, implementation boundaries, operational procedures and original million-event verification. Start with the [README](../README.md) for the application overview, architecture, setup and runnable examples.

## Create a demo application

See [create a demo application](../README.md#create-a-demo-application) for the local operator command and key handling instructions.

API endpoints inherit `Api::BaseController`, which accepts the key only in the `Authorization: Bearer <key>` request header. Missing, malformed and unknown credentials receive the same 401 response; a PostgreSQL lookup failure returns a generic 503. Application identity comes from the authenticated database record, never a client-supplied application ID. The health endpoints remain unauthenticated. The ingestion and analytics routes are available. This remains a loopback-only demo, not a production authentication service.

## Ingest events

See the [HTTP ingestion example](../README.md#ingest-events) for the authenticated request.

| Input | Validation |
|---|---|
| Request body | Maximum 2 MiB (2,097,152 bytes), including JSON whitespace |
| `events` | Array of 1–1000 objects; count and body limits both apply |
| `event_id` | UUID string, normalized to lowercase |
| `name` / `user_id` | Required nonblank strings, at most 128 / 256 UTF-8 bytes respectively |
| `occurred_at` | Timezone-bearing ISO-8601 timestamp, UTC years 1900–2299, seconds and optional 1–9 fractional digits; normalized to UTC and truncated to milliseconds |
| `platform` / `country` | `web`, `ios`, `android`, `unknown` / uppercase ISO 3166-1 alpha-2 or `unknown`; missing values default to `unknown` |
| `properties` | JSON object, at most 16 KiB (16,384 bytes) after compact JSON serialization; missing defaults to `{}` |
| `application_id` / `received_at` | Server assigned; reject either supplied at envelope or event level, including null |

Explicit nulls and incorrect types are invalid, including for optional fields. Unrecognized fields are ignored and never forwarded. The first invalid event produces HTTP 422, e.g. `{"error":"Invalid event batch","field":"name","index":1}`; indexes are zero-based, with `null` for envelope errors. Malformed JSON returns 400, missing/invalid Bearer credentials 401, oversized body 413, and unavailable storage 503. The transport size limit takes precedence over authentication; for within-limit requests authentication precedes JSON parsing. A server-level Puma 413 need not have a JSON body.

Puma's `http_content_length_limit` bounds request buffering (including chunked transfers). Early Rack middleware also reads at most 2 MiB + 1 byte before Rails parsing, for direct Rack callers and unknown or inaccurate length. It captures the raw body for the current sole POST endpoint and keeps it out of Rails' implicit parameter parser/logs, including malformed JSON. Adding another POST endpoint requires revisiting this middleware. The app does not log the Bearer key or raw request body; do not put keys in URLs or enable client-side verbose tracing. Real transport and application-level tests cover these boundaries.

Rails validates every event before calling the existing synchronous ClickHouse client exactly once. HTTP 201 is returned only after confirmed insertion. Validation prevents invalid-batch writes, not transactional guarantees during storage failures. A timeout or lost response can leave the last write outcome unknown; the API returns 503 without retrying. Repeating requests can increase counts even with the same event UUID.

## Query analytics

See the [analytics example](../README.md#query-analytics) for response fields and an authenticated request.

`from` and `to` are required ISO-8601 timestamps with `Z` or an explicit numeric offset; UTC years 1900–2299, seconds and optional fractional seconds (up to nine digits). The range must be positive and no longer than 90 elapsed days. Both bounds are normalized to UTC and rounded up to the next stored millisecond when needed, preserving inclusive-from/exclusive-to semantics. Daily buckets use UTC dates intersecting the original range, including partial days but excluding an exact-midnight end date. Optional filters: nonblank `name` up to 128 UTF-8 bytes, `platform` (web/ios/android/unknown), and uppercase ISO 3166-1 alpha-2 `country` or `unknown`. Filters combine with AND. Empty or invalid filter values return 422; missing/invalid credentials return 401; unavailable storage returns 503. Unknown query parameters cannot override the authenticated application identity.

`EventAnalytics` is shared with the dashboard and accepts a trusted server-selected application UUID and validated `AnalyticsFilters`. It runs three parameterized ClickHouse queries for exact range counts (`uniqExact`), daily counts and top ten ordered by count DESC/name ASC. Rails only converts counts to integers and fills missing dates. Each query has the existing 15-second client deadline (up to 45 seconds across three sequential queries, plus authentication and Rails overhead). No common snapshot across the three queries is promised while writes are concurrent. This local demo does not impose a latency threshold or offer production rate limiting.

## Local dashboard

See the [local dashboard instructions and trust boundary](../README.md#local-dashboard) before starting the application.

The dashboard starts without a selected application; the default range covers the current UTC day and the preceding six days. Date inputs represent midnight UTC, with an inclusive start and exclusive end, at most 90 days. Blank optional controls mean no filter; invalid selections or filters display a 422 error. The API also supports sub-day timestamps; for equivalent midnight bounds both surfaces call the same `AnalyticsFilters` and `EventAnalytics` services. Application IDs are resolved against the server-side PostgreSQL list. The dashboard requests only application UUIDs and names, not key digests, and does not call its own HTTP API or put API keys in HTML, JavaScript, URLs or browser requests. The page has no JavaScript or external frontend dependency.

The counters show exact range totals and unique users; the grouped SVG chart shows daily events and active users on one scale, and the adjacent expandable table contains the exact values, including zero days. Top names retain the shared ordering and limit. No applications, no selection, no matching events, invalid filters and unavailable dependencies have explicit states; storage failures return 503 without presenting stale or partial results.

Manual verification after setup: open the page with no selection; navigate labels, date inputs, selects, Apply and Reset with Tab and keyboard; inspect the chart and exact table on a narrow and a wide viewport; switch applications, apply filters, choose an empty range and check invalid-date and dependency-error states. With browser developer tools, verify that the GET request includes only UUID/date/filter fields and that no key or digest is present in the response or subsequent requests. Real-service request specs compare dashboard counters, daily values and top events to the authenticated API for identical filters. Browser/manual checks are additional to those specs.

## Liveness and readiness

See [liveness and readiness](../README.md#liveness-and-readiness) for probe commands and response semantics.

Finite bootstrap limits: PostgreSQL application-pool wait/connect timeout is 2 seconds and server statement timeout is 1 second. Readiness uses a separate short-lived PostgreSQL connection with a 2-second client budget for name resolution, handshake and `SELECT 1`. It owns the connection before interruptible communication starts and always closes it, including on a stalled handshake or query; it never borrows or damages application-pool connections. ClickHouse has 2-second HTTP open/read/write limits and a 2-second deadline for the complete request, including continuously arriving partial responses, with automatic retries disabled and socket cleanup on interruption. The stores are checked sequentially, so these are not a 2-second deadline for the combined endpoint. The event client uses separate 2s connection, 15s whole-query and 30s whole-insert deadlines.

## Checks and build

See [checks and build](../README.md#checks-and-build) for the standard commands.

The [cross-system coverage matrix](integration-coverage.md) identifies which feature tests and full-journey checks cover each contract. The journey invokes the operator command, submits HTTP requests through Rails and compares actual ClickHouse rows and both analytics surfaces to independently specified expected values. To run only this journey after setup and exporting `.env`:

```bash
RAILS_ENV=test RUN_SERVICE_SPECS=1 bundle exec rspec spec/integration/cross_system_spec.rb
```

The normal suite uses small fixtures with fresh application UUIDs in the test databases; it does not delete existing data or run the million-event benchmark. Do not point test configuration at shared databases. The outage commands below temporarily stop the local Compose services, including any running demo, without deleting volumes.

GitHub Actions retains the workflow adapter checks and adds a product job using the same pinned Compose services. It prepares the test database, runs real-service specs/lint/autoload checks, builds assets, simulates stalled PostgreSQL handshakes and queries to check the client deadline, socket cleanup, an unchanged application pool and recovery, then stops each database in turn to prove `/up` stays healthy while `/ready` returns 503. No arbitrary query-latency threshold is enforced.

To reproduce the controlled outage checks in an exported `.env` shell, with Rails tests using the test environment:

```bash
docker compose stop clickhouse
EXPECT_UNAVAILABLE=clickhouse bundle exec rspec spec/integration/outage_spec.rb
docker compose up -d --wait clickhouse
docker compose stop postgres
EXPECT_UNAVAILABLE=postgresql bundle exec rspec spec/integration/outage_spec.rb
docker compose up -d --wait postgres
```

## Configuration and data lifecycle

`.env.example` lists the supported settings. Wrappers `bin/setup`, `bin/dev` and `bin/check` load `.env`; direct Rails/Bundler commands use exported environment variables. PostgreSQL uses `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`; database names are `pulselens_development` and `pulselens_test`. ClickHouse uses `CLICKHOUSE_URL`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`; URL credentials/query strings are rejected. Use a root HTTP(S) endpoint. `PORT` selects the loopback Rails port and `RAILS_MAX_THREADS` sets the Puma thread count/database pool size.

Use only local synthetic data. Ordinary restarts and `docker compose down` preserve named database volumes. Restart stopped dependencies with `docker compose up -d --wait`. Changing passwords in `.env` does not rewrite existing PostgreSQL volume credentials; retain the configured credentials or follow an intentional recovery procedure.

**Destructive reset, only when you explicitly intend to delete all local demo data:**

```bash
docker compose down --volumes
bin/setup
```

Do not run this against shared data. The setup command applies versioned ClickHouse SQL again; synthetic regeneration belongs to issue #9. No automatic TTL, reset, backup service or production deployment is included.

## ClickHouse event storage

See [ClickHouse event storage](../README.md#clickhouse-event-storage) for sorting-key rationale and the measured granule comparison.

Development and test use separate databases, `pulselens_development` and `pulselens_test`. Setup applies `db/clickhouse/001_create_events.sql`, an idempotent versioned statement, without dropping or truncating data. Later schema versions must also be safe to reapply. Run `RAILS_ENV=development bin/rails clickhouse:setup` (or test) in a shell with the documented environment exported to apply explicitly. A single local operator runs setup; it is not a concurrent migration service. Existing volumes keep their data; an explicitly authorized full local rebuild uses the destructive reset above.

The internal `ClickhouseClient#insert_events` takes normalized symbol-keyed event hashes (including UTC-convertible Time values and a properties object). It sends one synchronous JSONEachRow insert. `#query(sql, bindings: {})` accepts trusted developer-authored SQL with typed placeholders such as `{application:UUID}` and passes escaped values as HTTP parameters, never SQL interpolation. Both methods remain internal implementation boundaries behind the authenticated HTTP API. The client uses no ambient proxy or automatic retry, buffers the server response, rejects invalid or incomplete results and returns generic errors without raw server messages or causes. Whole-request deadlines are 15 seconds for queries/DDL and 30 seconds for inserts, connection deadline 2 seconds. Server execution limits are best-effort; a timed-out write may have committed. Repeating it can append duplicates.

Run `RUN_SERVICE_SPECS=1 bin/check` after setup. Storage integration tests use unique synthetic application IDs in the test database, and sorting experiments remove only their own unique test tables. Do not point test configuration at shared/production data.

## Generate synthetic data

See [generate synthetic data](../README.md#generate-synthetic-data) for the runnable example and required application IDs.

`EVENT_COUNT` is the **total** across exactly two existing applications, minimum two; the first receives about two-thirds and the second one-third. The ordered UUID pair is part of the dataset identity. The seed is an unsigned 64-bit integer. The range is half-open, timezone-bearing ISO-8601, within UTC years 1900–2299 and must contain at least one stored millisecond; unlike analytics, generation is not limited to 90 days. Use the saved key for either application with the [analytics curl example](../README.md#query-analytics) (adjust dates to query the generated range).

Generator version 1 uses Ruby's seeded `Random` on the pinned Ruby version, weighted time/user/name/platform/country selection and deterministic UUIDs from SHA-256 of the run identity and ordinal. Identical normalized count, seed, millisecond range, ordered application mapping and generator version reproduce the same logical rows, regardless of batch size. `received_at` records the time of the run and is excluded from logical equality. Only synthetic identifiers and properties are used.

The generator streams at most 10,000 rows per batch through the existing synchronous ClickHouse client; the entire dataset is never retained. It prints confirmed event count, batch limit and elapsed time. Repeated runs append duplicate logical events, so use fresh demo applications for isolated measurements. No implicit deletion, reset or retry occurs. A failed batch stops generation; the printed confirmed count is a lower bound because the last write may have committed. Never blindly retry an ambiguous write.

### Observed million-event verification

See [verify a million events](../README.md#verify-a-million-events) for the verification runner.

[GitHub Actions run 45628527347](https://github.com/szymoniwacz/pulselens/actions/runs/45628527347), 2026-11-25, commit `f2f8098`, generator v1. GitHub-hosted Ubuntu 26.04 x86_64 (image 20261116.88.1), Ruby 3.4.13, Rails 8.1.4.1, PostgreSQL 17.12 and ClickHouse 26.8.46.6; test database, seed 42, UTC range `[2026-11-01T00:00:00Z, 2026-12-01T00:00:00Z)`. The ordered application mapping for this run is recorded in the job log (first `c74b5045-3a09-41f0-8f23-68f1e4429ad5`, second `41907a71-eec0-4b4d-a8d0-d50eb1b180d6`).

| Metric | Observed value |
|---|---:|
| Confirmed events / distinct event UUIDs | 1,000,000 / 1,000,000 |
| Events per application (first / second) | 666,666 / 333,334 |
| Unique synthetic users per application | 256 |
| Event names / platforms / countries per application | 4 / 3 / 5 |
| Batches / maximum rows per batch | 100 / 10,000 |
| Generation and synchronous insertion elapsed | 11.019 s |
| Rails runner wall time, including verification | 12.38 s |
| Peak runner-process RSS | 144,120 KiB (140.74 MiB) |

The SQL verification confirmed all expected counts and UTC bounds. This is a single CI observation, not a local workstation run, a memory-scaling experiment, a server-memory measurement or an HTTP/analytics benchmark. A fresh application mapping changes event UUIDs; repeat an identical mapping and seed to reproduce logical events, but remember that inserts append duplicates. For the measured analytics queries, see the [local and CI query benchmark results](query-benchmark.md#query-measurement-evidence).
