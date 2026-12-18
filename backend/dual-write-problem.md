# The Dual Write Problem

> Hub note. Solutions live in their own files:
> [outbox-pattern.md](outbox-pattern.md) · [temporal.md](temporal.md)

## What is it?

You have to write to **two independent systems** as part of one logical
operation, and there is **no transaction that spans both**.

Either write can fail on its own, so the two systems can end up
disagreeing.

## Where I hit it: Deploy Helper

One request needs to:

1. Commit a row in **Postgres** (our record of the deploy/change).
2. Push to **GitHub** (commit / branch / PR).

Postgres has transactions. GitHub has its own API. Nothing wraps both.

```text
                    ┌──────────────────┐
                    │  Deploy Helper   │
                    │   API handler    │
                    └───┬──────────┬───┘
               write #1 │          │ write #2
                        ▼          ▼
               ┌──────────┐      ┌──────────┐
               │ Postgres │      │  GitHub  │
               └──────────┘      └──────────┘

          no shared transaction between these two
```

## How it breaks

The order you pick doesn't save you. It just picks which failure you get.

| Order           | Fails in the middle     | Result                         |
| --------------- | ----------------------- | ------------------------------ |
| DB, then GitHub | GitHub fails / timeout  | DB "done", GitHub has nothing  |
| GitHub, then DB | DB commit fails / dies  | GitHub change DB never saw     |
| Either          | Crash between the two   | Same as above, nobody retries  |

```text
 Handler            Postgres           GitHub
   │                    │                 │
   │ BEGIN; INSERT;     │                 │
   │ COMMIT             │                 │
   │───────────────────▶│                 │
   │        ok          │                 │
   │◀───────────────────│                 │
   │                    │                 │
   │  push commit / open PR               │
   │─────────────────────────────────────▶│
   │                    │                 X  timeout / 5xx / crash
   │                    │                 │
   │   DB = "done"  ·  GitHub = nothing   │
   │   → inconsistent, and nothing will   │
   │     ever retry it                    │
```

A **timeout** is the nastiest case: you don't know whether GitHub applied
the write or not. A blind retry might apply it twice. This is why
[idempotency](#idempotency) shows up in every solution below.

## Idempotency

An operation is **idempotent** if doing it twice has the same effect as
doing it once. Every solution here retries, so it is **at-least-once**,
and the GitHub step must be idempotent.

Ways to make the GitHub write idempotent:

- Use deterministic names, e.g. branch `helper/deploy-<deploy_id>`.
- Before creating, check whether that branch / PR already exists.
- Carry an idempotency key (deploy id / event id) somewhere you can
  check, e.g. the PR body or a commit trailer, so a duplicate is
  recognisable.

## Why not just use a distributed transaction (2PC)?

Two-phase commit needs **both** sides to support "prepare, then commit".
GitHub's API doesn't. And even where 2PC is possible, it is slow and
blocks when the coordinator dies. So it's off the table here.

## Solutions

The shared idea: **make exactly one system the source of truth, and make
the second write happen reliably *later*, with retries.**

```text
                     ┌──────────────────────────┐
                     │   Dual write problem     │
                     └────────────┬─────────────┘
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
     ┌───────────────────────┐        ┌────────────────────────┐
     │    Outbox pattern     │        │   Durable execution    │
     │  (outbox-pattern.md)  │        │     (temporal.md)      │
     ├───────────────────────┤        ├────────────────────────┤
     │ write intent to DB in │        │ workflow engine keeps  │
     │ the same transaction; │        │ state + retries each   │
     │ a relay ships it out  │        │ step until it succeeds │
     └───────────┬───────────┘        └────────────┬───────────┘
                 │                                 │
                 └───────────────┬─────────────────┘
                                 ▼
              both are AT-LEAST-ONCE → the GitHub
              step must be IDEMPOTENT
```

| Approach | Source of truth | Who retries | Extra infra |
| --- | --- | --- | --- |
| [Outbox](outbox-pattern.md) (polling) | Postgres | Relay/poller service | None beyond a worker |
| [Outbox](outbox-pattern.md) + Debezium CDC | Postgres (WAL) | Kafka consumer | Debezium, Kafka |
| [Temporal](temporal.md) | Temporal's event history | Temporal | Temporal cluster |
