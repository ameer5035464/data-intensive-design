---
name: data-intensive-design
description: Design, build and review software using the principles of Designing Data-Intensive Applications - reliability, scalability, maintainability. Use this skill whenever starting a new project or backend, designing a system or schema, choosing a database, cache, queue or API style, adding a feature that stores or changes data, writing migrations, transactions, background jobs, webhooks, payments, bookings or inventory, adding replicas, sharding or events, splitting services, or reviewing an existing codebase for data loss, race conditions, duplicates or scaling problems, even if the user does not mention the book or system design.
---

# Data-Intensive Design

Apply the principles of Martin Kleppmann's *Designing Data-Intensive Applications* to real projects. The aim is software that stays correct when things go wrong, copes with the growth it will really see, and can be changed without fear.

The book does not prescribe an architecture. It teaches that each choice is a trade-off judged against **this** application's needs. So work from requirements and numbers to the simplest design that satisfies them, and be able to say what was given up.

## Fit the effort to the task

| Situation | Do |
|---|---|
| Small change that touches stored data | Apply the ground rules below silently. Mention only what affects the user |
| New feature with invariants, money, concurrency, jobs or events | Ground rules, plus the relevant reference. State key decisions in a few lines |
| New project or major redesign | Full workflow, and write `DATA_DESIGN.md` |
| Review or audit | Follow `references/review-checklist.md` |
| Pure UI, styling, or a script with no stored state | This skill adds little. Just do the work |

Do not turn a small request into an architecture exercise. Too much machinery is as much a failure of this skill as a lost update: accidental complexity is what makes systems unmaintainable.

## Ground rules

These hold at any size, because they are cheap now and very expensive to add after data has been damaged.

1. **Let the database enforce invariants.** Unique, foreign key, not-null and check constraints cannot be forgotten by a new code path.
2. **Never read, decide, then write without protection.** Use an atomic update, constraint, version check, row lock or serializable isolation. A plain transaction at the default level is not protection.
3. **One system of record per fact.** Everything else is derived from it and can be rebuilt.
4. **No dual writes.** Do not write to the database and then to a queue, cache or index and hope. Use an outbox or change capture. (Deleting a cache entry that also expires is fine where brief staleness is.)
5. **Make every retryable operation idempotent**, using an ID created by whoever starts it and stored under a unique constraint with the effect.
6. **A timeout means "unknown".** Give every remote call a timeout. Retry only idempotent work, with a limit, backoff and jitter.
7. **Keep transactions short.** No network calls or user waits inside.
8. **Old and new code will run together.** Migrate by expanding, then contracting. New fields are optional. Never drop or rename in the deploy that stops using something.
9. **Do not order events by wall clocks** from different machines. Measure durations with a monotonic clock.
10. **Make mistakes recoverable**: fast rollback, tested restore, important facts append-only.
11. **Measure percentiles, not averages.** Alert on lag, queue age and errors.
12. **Collect only the personal data that is needed,** with a planned deletion.

## Workflow for a new project or major redesign

### 1. Understand before proposing
Read existing code, schema and configuration first. Then establish:
- **Invariants**: what must never be wrong? (Money, uniqueness, stock, permissions.)
- **Access patterns**: the 3–5 commonest reads and writes.
- **Load**: a few parameters, now and in a year, including the largest user or tenant.
- **Tolerances**: how stale may reads be, how much data may be lost, how long may it be down?
- **Constraints**: team size, skills, budget, hosting, legal requirements.

Ask only what changes the design and cannot be found out, at most three or four questions in one go. If the user does not know, choose a modest assumption, label it as one, and continue.

### 2. Start from the simple baseline
For most products:

> One relational database with constraints and an indexed schema · a stateless application · a background worker fed from an outbox or jobs table in that database · managed backups with a tested restore · a standby if downtime matters

This gives transactions, one system of record and few moving parts. Then ask what breaks it.

### 3. Make every addition earn its place
Add a component only when a requirement or number defeats the baseline, and first try the cheaper step.

| Pressure | Try first | Then | Read |
|---|---|---|---|
| Slow reads | Fix queries and indexes | Cache or materialized view, then replicas | `data-models-and-storage.md`, `derived-data-and-integrity.md` |
| Too many writes, or data too big | Bigger machine, batching, archiving | Partition by a well-chosen key | `replication-and-partitioning.md` |
| Must survive machine loss | Managed standby | Multi-zone, rehearsed failover | `replication-and-partitioning.md` |
| Users far away | CDN, regional read replicas | Multi-region writes, knowing the conflicts | `replication-and-partitioning.md` |
| Search | Database full-text | Search engine as derived data | `derived-data-and-integrity.md` |
| Reports slow the app | Run on a replica | Warehouse fed by export or capture | `data-models-and-storage.md` |
| Slow or unreliable side effects | Jobs table and worker | Broker; a log if order, replay or many consumers | `streams-and-batch.md` |
| Teams block each other | Modules with clear boundaries | Services that own their data | `encoding-and-evolution.md`, `distributed-systems.md` |

### 4. Walk through failure
For each important operation, ask:
- Two of these arrive at the same moment?
- The process dies between step 2 and step 3?
- The request succeeds, but the reply is lost and the user retries?
- A dependency becomes slow instead of failing?
- A bad deploy writes wrong data for an hour?

Change the design until each answer is acceptable, or write the risk down.

### 5. Record it
Copy `assets/DATA_DESIGN.template.md` to `DATA_DESIGN.md` in the project and fill in what applies. Delete sections that do not. Each decision gets what it gives up and a **measurable trigger for revisiting**. That is what makes "simple for now" a plan instead of a gamble.

Then offer to add this to the project's `CLAUDE.md` (or equivalent), so that later sessions follow the same design:

```markdown
## Data design
Follow DATA_DESIGN.md. Update it in the same change when a decision, invariant or data flow changes.
Use the data-intensive-design skill for schema, concurrency, jobs, events and integrations.
```

### 6. Build and prove it
Implement in thin slices that work end to end. For each invariant, write a test that attacks it: concurrent requests against the **real** database engine, the same message delivered twice, a crash between steps. Run them. Concurrency bugs do not show up in ordinary tests.

## Reference files

Read only what the task needs.

| File | Read when |
|---|---|
| `references/foundations.md` | Setting targets, describing load, percentiles, "will it scale?" |
| `references/data-models-and-storage.md` | Choosing a database, schema design, indexes, analytics |
| `references/encoding-and-evolution.md` | Migrations, API or event changes, rolling deploys, service calls |
| `references/replication-and-partitioning.md` | Replicas, failover, stale reads, multi-region, offline, sharding |
| `references/transactions-and-concurrency.md` | Anything where two requests can collide |
| `references/distributed-systems.md` | Several services or instances, locks, clocks, leader election |
| `references/streams-and-batch.md` | Jobs, queues, events, ETL, time windows |
| `references/derived-data-and-integrity.md` | Caches, indexes, idempotency, auditing, personal data |
| `references/engine-notes.md` | Behaviour of a particular database; what has changed since 2017 |
| `references/review-checklist.md` | Reviewing a project or pull request |

The book dates from 2017. Rely on it for principles. For product behaviour use `engine-notes.md`, then the current documentation.

## How to communicate

- Lead with the recommendation, then the reason, then what it costs.
- Explain a risk as a story with consequences ("two people tap Book at once, both see it free, both get a ticket"), not as a term.
- Separate measured numbers from estimates. Never invent load figures.
- If the user prefers something else, state the consequence once, record it, and build theirs well.
- Mention the book's chapter if it helps someone learn more. Do not quote passages from it.
