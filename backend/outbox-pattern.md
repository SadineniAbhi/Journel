# Outbox Pattern

> Solution to the [dual write problem](dual-write-problem.md).
> Alternative: [Temporal / durable execution](temporal.md).

## Core idea

**Only write to one system: the database.** Write the business change
*and* a record of "what still needs to happen" (the event) in the
**same DB transaction**. A separate process reads those events and
performs the second write (GitHub) later, retrying until it works.

## Architecture (polling relay)

```text
 ┌───────────────┐ one transaction  ┌────────────────────────────────┐
 │ Deploy Helper │─────────────────▶│            Postgres            │
 │ API handler   │                  │  ┌───────────┐  ┌───────────┐  │
 └───────────────┘                  │  │  deploys  │  │  outbox   │  │
                                    │  └───────────┘  └─────┬─────┘  │
                                    └───────────────────────┼────────┘
                                         poll: unsent rows  │
                                                            ▼
                                                 ┌──────────────────┐
                                                 │  Relay / worker  │
                                                 └────────┬─────────┘
                                         idempotent call  │
                                                          ▼
                                                 ┌──────────────────┐
                                                 │      GitHub      │
                                                 └──────────────────┘
```

```sql
BEGIN;
  INSERT INTO deploys (id, repo, status) VALUES (...);
  INSERT INTO outbox  (id, aggregate_id, type, payload, sent_at)
              VALUES  (..., 'deploy.created', '{...}', NULL);
COMMIT;
```

## Flow

```text
 Handler        Postgres           Relay             GitHub
   │               │                 │                  │
   │ BEGIN         │                 │                  │
   │ INSERT deploy │                 │                  │
   │ INSERT outbox │                 │                  │
   │ COMMIT        │                 │                  │
   │──────────────▶│                 │                  │
   │      ok       │                 │                  │
   │◀──────────────│                 │                  │
   │ (handler replies 202 Accepted to its client)        │
   │               │  SELECT unsent  │                  │
   │               │◀────────────────│                  │
   │               │  rows           │                  │
   │               │────────────────▶│                  │
   │               │                 │ push / open PR   │
   │               │                 │─────────────────▶│
   │               │                 │       ok         │
   │               │                 │◀─────────────────│
   │               │ mark sent       │                  │
   │               │◀────────────────│                  │
```

If the relay crashes **after** GitHub succeeded but **before** "mark
sent", it will send the same event again. So delivery is
**at-least-once**, and the GitHub step **must be idempotent**. How:
see [idempotency](dual-write-problem.md#idempotency). Use the outbox
row's event id as the idempotency key.

## Problem: polling puts load on the DB

A poller runs `SELECT ... WHERE sent_at IS NULL` over and over, even
when nothing is new.

Cheap fixes to try first (no new infra):

- Index the unsent rows: `CREATE INDEX ... WHERE sent_at IS NULL`.
- Several workers without double-processing:
  `SELECT ... FOR UPDATE SKIP LOCKED`.
- Wake up on `LISTEN/NOTIFY` instead of a tight poll loop.
- Delete or archive sent rows so the table stays small.

## Fix at scale: CDC with Debezium

**Debezium** is a change data capture (CDC) tool. Instead of querying
the table, it **reads Postgres's WAL** (write-ahead log) through a
logical replication slot (needs `wal_level = logical`), turns each
change into an event, and publishes it, usually to **Kafka** via Kafka
Connect. Consumers read from Kafka.

> Debezium could capture the business table directly, with no outbox.
> But then consumers depend on your internal schema. Capturing the
> **outbox table** (Debezium has an "Outbox Event Router" for this) keeps
> a clean, explicit event contract.

```text
 ┌───────────────┐  tx    ┌───────────────────────┐
 │ Deploy Helper │───────▶│       Postgres        │
 └───────────────┘        │  deploys  +  outbox   │
                          │           │           │
                          │        ┌──▼──┐        │
                          │        │ WAL │        │
                          │        └──┬──┘        │
                          └───────────┼───────────┘
                         logical      │ replication slot
                         replication  ▼
                          ┌───────────────────────┐
                          │ Debezium (Kafka Conn.)│
                          └───────────┬───────────┘
                                      ▼
                          ┌───────────────────────┐
                          │     Kafka topic       │
                          └───────────┬───────────┘
                                      ▼
                          ┌───────────────────────┐   idempotent   ┌────────┐
                          │   GitHub consumer     │───────────────▶│ GitHub │
                          └───────────────────────┘                └────────┘
```

Why this helps: no repeated queries. The WAL is written anyway; Debezium
just tails it.

What it costs (things I didn't note at first):

- **More moving parts**: Kafka, Kafka Connect, Debezium to run and
  monitor.
- **Replication slot risk**: if Debezium stops, Postgres keeps WAL for
  the slot and the **disk can fill up**. Alert on slot lag, and cap it
  with `max_slot_wal_keep_size` (Postgres 13+).
- **Still at-least-once**: Kafka consumers can see duplicates, so the
  GitHub consumer must still be
  [idempotent](dual-write-problem.md#idempotency).

Rule of thumb: at low or moderate volume, **polling with `SKIP LOCKED`
is usually enough**. CDC is worth it at high volume, when many consumers
need the events, or when Kafka is already part of the stack.

## Links

- Kafka: [kafka.md](../distributed-systems/kafka.md) *(stub, to fill)*
- WAL as a concept also shows up in
  [etcd's write flow](../distributed-systems/etcd.md#write-flow-simplified)
  (Raft log). A Postgres WAL note is still to come in the `postgres`
  folder.
