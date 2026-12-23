# Batch, queues and streams (Ch. 10–11)

Read this for background jobs, queues, event-driven designs, ETL, change capture, event sourcing, and time-windowed metrics.

## Three kinds of processing
| | Input | Measured by |
|---|---|---|
| Service | A request, someone waiting | Response time, availability |
| Batch | Bounded dataset | Throughput |
| Stream | Unbounded events | Lag behind the head |

## Batch jobs that are easy to live with
- **Inputs immutable, outputs replaced whole, no other side effects.** Then any job can be rerun, and a bug is fixed by fixing the code and running again. Buggy code that overwrote rows cannot be undone by rolling back the code.
- Write output to a new place, validate it, then switch atomically. Keep the previous version for quick rollback.
- Do not write row by row to the production database from a parallel job: slow, overloads it, and exposes half-finished output. Build files or a staging table and bulk load.
- Do not call a remote service per record. Bring a copy of the other dataset to the job and join locally.
- Make it deterministic: fixed seeds, no `now()` inside logic (pass the run date in), no reliance on hash-map order.
- Skew: one hot key can make one worker take all the time. Aggregate in two stages or treat hot keys separately.
- Separate logic from wiring: paths and schedules are parameters.
- Check scale first. Command-line tools or one database query handle surprisingly large data on one machine.

### Joins
Small × large: load the small side into memory (broadcast). Both large: partition and sort both by the key. Prefer declarative tools (SQL, dataframes) and let the optimizer decide.

## Choosing messaging
Ask two questions of any broker: what happens when producers outrun consumers (drop, buffer, or push back)? What happens to messages when a node dies?

| | Task queue (RabbitMQ, SQS style) | Log (Kafka, Kinesis style) |
|---|---|---|
| Unit of work | Individual message, acknowledged and deleted | Partition read in order; consumer tracks its offset |
| Best for | Slow or uneven jobs, parallel per message, order unimportant | High volume, order matters, many independent consumers, replay |
| Ordering | Lost on redelivery with several consumers | Kept within a partition only |
| New consumer sees history | No | Yes, within retention |
| Watch | Queue growth; poison messages | Consumer lag against retention; one slow message blocks its partition |

A table in the existing database polled by a worker is a legitimate queue at modest volume, and commits together with the data.

## Never write to two systems from application code
**Dual writes** (save to the database, then update search/cache/broker) fail in two ways: the second write may fail, and two concurrent requests may reach the two systems in opposite orders. Either way they stay different **permanently, with no error**. Instead make one system the leader and the others followers:

| Approach | How | Choose when |
|---|---|---|
| **Transactional outbox** | Insert the event into an outbox table in the same transaction as the data; a relay publishes it | You control the code; want meaningful events. The usual default |
| **Change data capture** | Read the database's replication log | Many tables, legacy writers, no code change |
| **Event sourcing** | The event log is the primary record; state is derived | History itself is the domain (ledgers, audit, workflows) |

(The outbox is a widely used pattern that applies the book's principle. The book itself describes log-based capture and event sourcing.)

All need an initial snapshot tied to a known log position. All are asynchronous, so users may not see their own write in the derived view at once: see "Replication lag" in `replication-and-partitioning.md`.

### Event sourcing with care
- A **command** may be rejected. An **event** is a fact and may not. Validate before writing the event.
- Name events for what happened (`EnrollmentCancelled`), not for table edits.
- Deriving state must be deterministic. Snapshots are only an optimization.
- Costs: eventual consistency of views, versioning of old events for ever, and real deletion for privacy (consider per-person encryption keys that can be destroyed).
- Do not adopt it across a whole system to get one audit log.

## Exactly-once is really "effectively once"
Delivery will repeat. Make the *effect* happen once:
1. **Idempotent by nature**: set a value, upsert by key.
2. **Idempotent by record**: store the message/event ID (or offset) in the same transaction as the effect, with a unique constraint, and skip if present.
3. A framework's exactly-once covers only what stays **inside** the framework. Emails, payments and calls to other databases still need an idempotency key.

Consumer order: do the work and commit, *then* acknowledge. Acknowledging first loses messages on a crash.

Poison messages: limit attempts, move to a dead-letter queue, alert. Decide whether skipping one is acceptable when order matters.

## Time in streams
- Use **event time** for results. Processing time invents spikes whenever a consumer restarts and catches up.
- Events arrive late. Choose: drop and count them, or publish corrections.
- Device clocks lie. Record the event time and send time by device clock, and receive time by server clock, then correct by the offset.
- Windows: tumbling (fixed), hopping (overlapping), sliding (within an interval), session (ends after inactivity).

## Stream joins
| Join | State to keep |
|---|---|
| Event with event (search and click) | Recent events within a window |
| Event with table (enrichment) | Local copy of the table, fed by its change stream |
| Table with table (materialized view) | Both sides |

If the joined value changes over time (tax rate, price, exchange rate), store the version or value used **at that moment**, or reprocessing gives different answers.

## Check in code
- `db.save(); queue.publish()` or `db.save(); search.index()` in sequence.
- Consumers without deduplication; acknowledgement before work.
- Counters incremented by consumers with no record of processed IDs.
- Jobs that cannot be run twice safely, or that use "yesterday" from the system clock.
- No alert on queue depth, lag or age of oldest message.
