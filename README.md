# Simplify Yours Shared Infrastructure

Shared Docker Compose infrastructure for local Simplify Yours development and integration testing.

## Services

- `simplify-yours-postgres`: PostgreSQL exposed on `localhost:54321`.
- `simplify-yours-kafka`: Kafka broker exposed on `localhost:9092`.
- `simplify-yours-kafka-init`: creates the `event.references` topic.
- `simplify-yours-kafka-ui`: Provectus Kafka UI exposed on `http://localhost:8080`.

PostgreSQL data is persisted in the `simplify-yours-postgres-data` Docker volume.

ZooKeeper is not included. The local Kafka broker runs in KRaft mode with the broker and controller in one container, so a ZooKeeper container would be redundant for this stack.

## Start

```bash
docker compose -f infrastructure/docker-compose.yml up -d --remove-orphans
```

## Stop

```bash
docker compose -f infrastructure/docker-compose.yml down
```

## Reset Volumes

```bash
docker compose -f infrastructure/docker-compose.yml down -v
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
