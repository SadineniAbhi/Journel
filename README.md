# Engineering Journal

My personal engineering journal: notes on the backend, distributed systems
and infrastructure concepts I'm learning, with diagrams and flashcards.

Notes link to each other, so `gd` (go to definition) on a link jumps to
the related note or section.

## Topics

| Folder | What's in it |
| --- | --- |
| [backend](backend/) | Backend patterns and reliability |
| [distributed-systems](distributed-systems/) | Consensus, storage, messaging |
| [kubernetes](kubernetes/) | *(empty for now)* |
| [linux](linux/) | How Linux works under the hood |
| [postgres](postgres/) | *(empty for now)* |

### Backend

- [Dual write problem](backend/dual-write-problem.md): writing to two
  systems with no shared transaction
- [Outbox pattern](backend/outbox-pattern.md): one transaction, ship
  events later; polling vs CDC (change data capture) with Debezium
- [Temporal](backend/temporal.md): durable execution with workflows and
  activities

### Distributed systems

- [CAP theorem](distributed-systems/cap-theorem.md): pick C or A when
  the network partitions
- [etcd](distributed-systems/etcd.md): Raft + bbolt, the write flow
- [Kafka](distributed-systems/kafka.md): *(stub)*

### Linux

- [How Linux boots](linux/boot-process.md): firmware → bootloader →
  kernel → initramfs → systemd
- [Package managers](linux/package-managers.md): how pacman stores
  repo metadata, installed packages and downloaded files
- [File permissions](linux/file_permissions.md): owners, groups, `rwx`,
  `chmod`, setuid and how `sudo` works

## Flashcards

Every note has flashcards in [flashcards/](flashcards/), one TSV file per
top-level folder (e.g. `backend/*.md` → `flashcards/backend.tsv`).

Format: one card per line, tab-separated, so it imports into Anki:

```text
question<TAB>answer<TAB>space separated tags
```

Use `<br>` for line breaks inside a field.
