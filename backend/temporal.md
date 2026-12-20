# Temporal (Durable Execution)

> Solution to the [dual write problem](dual-write-problem.md).
> Alternative: [outbox pattern](outbox-pattern.md).

## What is it?

A **durable execution framework**. You write ordinary-looking code, and
Temporal makes sure it **runs to completion even if processes crash,
machines restart, or calls fail**.

The feeling: *write code as if failures don't exist*. Temporal records
every step, and after a crash it resumes from where it left off.

## Two kinds of code

- **Workflow**: the orchestration ("do A, then B, then C").
  Must be **deterministic**: no direct I/O, no `random`, no `now()`.
  Use Temporal's APIs for those.
- **Activity**: one side effect (DB write, GitHub call).
  Retried automatically by default, so it must be
  [idempotent](dual-write-problem.md#idempotency).

> **Workflow ≠ idempotent block.** The workflow is not retried. After a
> crash it is **replayed**: the code re-runs, but completed activities
> return their recorded results instead of running again. That's why it
> must be **deterministic**. *Activities* are the retried, idempotent
> blocks.

## Architecture

```text
 ┌───────────────┐ start workflow   ┌──────────────────────────┐
 │ Deploy Helper │────────────────▶ │     Temporal server      │
 │ API handler   │ (id=deploy-123)  │  event history (durable) │
 └───────────────┘                  │  task queues · timers    │
                                    └─────────────┬────────────┘
                                   tasks  ▲       │
                                  results │       ▼
                                    ┌─────┴──────────────────┐
                                    │     Worker process     │
                                    │  ┌──────────────────┐  │
                                    │  │ DeployWorkflow   │  │
                                    │  │  1. saveToDB()   │  │
                                    │  │  2. pushGitHub() │  │
                                    │  └──────────────────┘  │
                                    └─────┬───────────┬──────┘
                                activity  │           │ activity
                                          ▼           ▼
                                   ┌──────────┐  ┌──────────┐
                                   │ Postgres │  │  GitHub  │
                                   └──────────┘  └──────────┘
```

## How it survives a crash

```text
 Temporal server          Worker              Postgres    GitHub
       │                     │                   │           │
       │ run saveToDB        │                   │           │
       │────────────────────▶│──────────────────▶│           │
       │ ✓ recorded          │       ok          │           │
       │◀────────────────────│◀──────────────────│           │
       │ run pushGitHub      │                   │           │
       │────────────────────▶│───────────────────────────────▶
       │                     X  worker crashes               │
       │                                                     │
       │  (timeout) ── reschedule on another worker ──┐      │
       │                     ┌────────────────────────┘      │
       │                     ▼                               │
       │              replay history: saveToDB already ✓     │
       │              → skip it, retry only pushGitHub       │
       │────────────────────▶│───────────────────────────────▶
       │ ✓ recorded          │       ok                      │
```

## Not a magic wand

Temporal gives **at-least-once execution of activities**, not
exactly-once. In the crash above, GitHub may have received the first
push before the worker died, and then receives it again.

**So idempotency is still the key.** See
[idempotency](dual-write-problem.md#idempotency): deterministic branch
names, check before create, carry the deploy id as an idempotency key.

## Outbox vs Temporal

| | [Outbox](outbox-pattern.md) | Temporal |
| --- | --- | --- |
| Good for | One write, then propagate | Multi-step flows, waits, sagas |
| Infra | Your DB (+ Kafka if CDC) | Temporal cluster or Cloud |
| Delivery | At-least-once | At-least-once per activity |
| Visibility | Build it yourself | UI with history per workflow |
