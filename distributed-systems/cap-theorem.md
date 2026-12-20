# CAP Theorem

> High-level overview. Related: [etcd](etcd.md) is a CP system.
>
> Reference: [Wikipedia](https://en.wikipedia.org/wiki/CAP_theorem)

## The three properties

- **C: Consistency.** Every read gets the **most recent write**, or an
  error.
- **A: Availability.** Every request gets a **non-error response**, but
  it might be stale.
- **P: Partition tolerance.** The system keeps working even when the
  **network between nodes breaks** and messages get lost.

A **partition** is a network failure: nodes are still running, but some
can't talk to others. That's different from a node crashing.

## What the theorem says

The popular version: *a distributed system can guarantee only 2 of the
3.*

The more precise version: **when a partition happens, you have to pick
C or A.**

- In a distributed system, partitions *will* happen, so **P isn't
  really optional**. The real choice is **CP or AP**.
- **With no partition, you can have both C and A.** The trade-off only
  kicks in while the network is split.

So every distributed system leans one way:

- **CP:** during a partition, refuse or error out rather than return
  stale data. Examples: [etcd](etcd.md), ZooKeeper.
- **AP:** during a partition, keep answering, even if the data might be
  stale. Examples: Cassandra, DynamoDB (default settings).

## Why you can't have all 3

I wrote this note not knowing why, so here's the answer.

```text
        ┌────────┐       ✗ partition ✗       ┌────────┐
        │ Node A │ ─ ─ ─ ─ ─ ─ ╳ ─ ─ ─ ─ ─ ─ │ Node B │
        │ x = 2  │                           │ x = 1  │
        └────────┘                           └────────┘
            ▲                                    ▲
     write x = 2                            read x ?
```

A client writes `x = 2` to node A. A partition means node A can't tell
node B. Then another client reads `x` from node B. Node B has two
options:

1. **Answer with `x = 1`.** It stays **available**, but the value is
   stale, so it's **not consistent**.
2. **Refuse or wait until the partition heals.** It stays
   **consistent**, but it's **not available**.

No third option exists: node B can't return data it never received.

## Spanner: does it beat CAP?

Not really. Google Spanner is technically **CP**: if a partition
happens, it chooses consistency. But it runs on Google's own private
network, where partitions are so rare that in practice it is **almost
always available**. So it looks like "CA".

Spanner's special hardware (**TrueTime**: GPS and atomic clocks) is
about something else. It gives tightly synchronised timestamps, which
helps Spanner order transactions globally. It doesn't get around CAP.
