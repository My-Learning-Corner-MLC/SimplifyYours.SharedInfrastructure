# Simplify Yours Shared Infrastructure

Shared Docker Compose infrastructure for local Simplify Yours development and integration testing.

## Services

- `simplify-yours-postgres`: PostgreSQL exposed on `localhost:54321`.
- `simplify-yours-kafka`: Kafka broker exposed on `localhost:9092`.
- `simplify-yours-kafka-init`: creates the `event.references` topic.
- `simplify-yours-kafka-ui`: Provectus Kafka UI exposed on `http://localhost:8080`.
- `simplify-yours-aspire-dashboard`: standalone Aspire Dashboard exposed on `http://localhost:18888`.

PostgreSQL data is persisted in the `simplify-yours-postgres-data` Docker volume.

ZooKeeper is not included. The local Kafka broker runs in KRaft mode with the broker and controller in one container, so a ZooKeeper container would be redundant for this stack.

## Network

All services join a Docker network named `simplifyyours-shared-infra` (explicit,
stable name — not derived from the Compose project name). Other Compose stacks
that need to reach `postgres` / `kafka` by container DNS name — for example
`code/infra/local-dev`, which runs the application services as a separate
Compose project — attach to this network as `external: true` instead of
duplicating these services. Start this stack first; the network must already
exist before a dependent stack can attach to it.

## Start

```bash
docker compose --env-file infrastructure/.env -f infrastructure/docker-compose.yml up -d --remove-orphans
```

## Stop

```bash
docker compose --env-file infrastructure/.env -f infrastructure/docker-compose.yml down
```

## Reset Volumes

```bash
docker compose --env-file infrastructure/.env -f infrastructure/docker-compose.yml down -v
```

## PostgreSQL Settings

The Compose stack defaults to:

```text
SIMPLIFYYOURS_POSTGRES_USER=postgres
SIMPLIFYYOURS_POSTGRES_PASSWORD=postgres
SIMPLIFYYOURS_POSTGRES_DB=postgres
```

## Backend Development Settings

The Kafka stack is aligned with:

- `code/backend/event-service/src/EventService.Api/appsettings.Development.json`
- `code/backend/guest-management-service/src/GuestManagementService.Api/appsettings.Development.json`

Both services use the `event.references` Kafka topic and the shared local PostgreSQL instance on port `54321`.

## Kafka UI

Open `http://localhost:8080` after the stack starts.

Use it to inspect:

- Topic `event.references`.
- Published `EventCreated` / `EventUpdated` messages.
- Consumer group `guest-management-service`.
- Consumer lag and offsets.

## Aspire Dashboard

Open `http://localhost:18888` after the stack starts.

The standalone dashboard receives OpenTelemetry data on:

```text
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_EXPORTER_OTLP_HEADERS=x-otlp-api-key=<SIMPLIFYYOURS_ASPIRE_OTLP_API_KEY>
```

The dashboard keeps browser token authentication enabled and secures incoming
telemetry with an OTLP API key. Create `infrastructure/.env` from
`infrastructure/.env.example` and set:

```text
SIMPLIFYYOURS_ASPIRE_OTLP_API_KEY=<local-only-api-key>
```

Use the same value when running backend services:

```bash
export OTEL_EXPORTER_OTLP_HEADERS="x-otlp-api-key=$SIMPLIFYYOURS_ASPIRE_OTLP_API_KEY"
```

Get the browser login token from the container logs:

```bash
docker container logs simplify-yours-aspire-dashboard
```

Use the dashboard to inspect local backend structured logs, traces, spans, and
metrics. Standalone Aspire Dashboard is for local short-term diagnostics only;
telemetry is stored in memory and is lost when the container restarts.
