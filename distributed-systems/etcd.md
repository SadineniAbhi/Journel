# etcd

> High-level overview. Deeper dives on Raft, bbolt, and MVCC to come later.

## What is it?

A **distributed, strongly consistent key-value store**. It's used to store
small, critical data such as config, service discovery info, and
coordination state.

- Kubernetes keeps all of its cluster state in etcd.
- It's designed for **consistency over availability**. In CAP terms it's
  a CP system.

## The two building blocks

```text
            ┌──────────────────────────────────────────┐
            │                   etcd                   │
 ┌────────┐ │  ┌─────────────┐  committed  ┌─────────┐ │
 │ Client │─┼─▶│    Raft     │────────────▶│  bbolt  │ │
 └────────┘ │  │ (consensus) │   entries   │(storage)│ │
            │  └─────────────┘             └─────────┘ │
            └──────────────────────────────────────────┘
```

| Part      | Job                                                   |
| --------- | ----------------------------------------------------- |
| **Raft**  | Consensus: leader election + log replication          |
| **bbolt** | Storage: embedded B+tree key-value store on disk      |

**Raft decides the order of writes. bbolt stores the result.**

## Raft (high level)

- One node is the **leader**. The others are **followers**.
- All writes go through the leader.
- The leader replicates each write to the followers. Once a **majority
  (quorum)** has it, the write is **committed**.
- If the leader dies, the followers elect a new one.
- A cluster of N nodes tolerates `(N-1)/2` failures, so use odd sizes:
  3, 5, or 7.

```text
                 ┌────────┐
                 │ Client │
                 └────┬───┘
                      │ write
                      ▼
                 ┌────────┐
         ┌──────▶│ Leader │◀──────┐
         │  ack  └────┬───┘  ack  │
         │            │           │
         │  replicate │ replicate │
         │      ┌─────┴─────┐     │
         │      ▼           ▼     │
     ┌───┴────────┐     ┌─────────┴──┐
     │ Follower 1 │     │ Follower 2 │
     └────────────┘     └────────────┘
```

## bbolt (high level)

- A fork of BoltDB: an embedded key-value store backed by a B+tree in one
  memory-mapped file.
- Writes are ACID transactions, with a single writer and many readers.
- Committed Raft entries get applied into bbolt.

## Write flow (simplified)

```text
 Client          Leader          Followers        bbolt
   │                │                │              │
   │ write request  │                │              │
   │───────────────▶│                │              │
   │                │ replicate entry│              │
   │                │───────────────▶│              │
   │                │ ack (quorum)   │              │
   │                │◀───────────────│              │
   │                │                │              │
   │          [ entry committed ]    │              │
   │                │                │              │
   │                │ apply entry                   │
   │                │──────────────────────────────▶│
   │    success     │                │              │
   │◀───────────────│                │              │
   │                │                │              │
```

## To dig into later

- [ ] Raft in depth: terms, elections, log matching, snapshots
- [ ] WAL: how etcd stores the Raft log, which is separate from bbolt
- [ ] MVCC: revisions, watches, compaction
- [ ] bbolt internals: pages, B+tree, freelist
- [ ] Linearizable reads (ReadIndex)
- [ ] etcd in Kubernetes
