# Dataflow, integrity and responsibility (Ch. 12)

Read this for caches, search indexes, denormalized copies, multi-system designs, idempotency, constraints across systems, auditing, and anything that stores data about people.

## System of record and derived data
Every dataset is one or the other:
- **System of record**: where a fact is written first. One per fact.
- **Derived**: can be rebuilt from it (caches, indexes, materialized views, aggregates, recommendations, trained models, embeddings).

Draw it: `source → function → derived`. Any copy with no arrow into it, or with two writers, is a future inconsistency. For each derived dataset write down:
1. its source, 2. what updates it, 3. how stale it may be, 4. **how to rebuild it from scratch**, 5. how you would notice that it is wrong.

A cache you cannot drop without losing data is not a cache.

### Read path and write path
Indexes, caches and materialized views all move work from read time to write time. Choose the boundary from the read:write ratio and the cost of staleness, and let it differ for outliers.

### Prefer one tool while it suffices
Each additional system brings learning, operations and quirks. If one product does everything needed, use it. A relational database's own full-text search, JSON columns, queue table and materialized views go a long way. Compose several systems only when no single one satisfies the requirements.

### Evolve by running old and new side by side
Build the new view next to the old from the same source, compare, move a few users, then the rest, then remove the old. Every stage is reversible.

Avoid keeping the same logic in both a batch and a streaming system. Prefer one engine that can replay history.

## Integrity before timeliness
- **Timeliness** violated = stale for now; waiting fixes it.
- **Integrity** violated = wrong for ever, until someone finds and repairs it.

Most applications can bend on the first and never on the second. A statement that misses today's purchase is normal; one whose sum is wrong is not. When trading off, name which one is being given up.

## End-to-end idempotency
Transactions, TCP and stream frameworks each remove duplicates only inside their own scope. A user whose connection drops will press the button again, and that looks like a new request everywhere downstream. So:

1. The **client** creates an operation ID once per *intent* (not per attempt).
2. It travels through every hop.
3. The system of record stores it under a **unique constraint in the same transaction** as the effect.
4. A repeat returns the original result. The same ID with different content is an error.

```sql
BEGIN;
INSERT INTO requests (request_id, ...) VALUES (:id, ...);  -- unique; a duplicate aborts everything
UPDATE accounts SET balance = balance - :amt WHERE id = :from AND balance >= :amt; -- must affect 1 row
UPDATE accounts SET balance = balance + :amt WHERE id = :to;                        -- must affect 1 row
COMMIT;
```
Pass an ID on to payment providers and mail services too, if they accept one.

### Across partitions or services without distributed transactions
Write the whole request as **one** message or row (a single write is atomic), derive the separate effects from it, and have each receiver deduplicate by request ID. Design a compensating action for a step that fails for good.

## Strict or loose constraints
Strict uniqueness or limits need coordination. Ask the business: *what does it cost to apologize?*
- Overselling a little stock, double-booking with compensation, an overdraft fee: often acceptable, and the apology process is needed anyway because goods get damaged and flights get cancelled.
- Irreversible or dangerous (money leaving, medication, access rights): validate strictly **before** the irreversible step.

Coordinate only for that small part. Integrity (nothing lost, nothing counted twice) stays mandatory in both cases. To scale strict checks, route everything that could conflict to the same partition and process it in order.

## Trust, but verify
Hardware, databases and above all application code corrupt data sometimes.
- **Restore backups on a schedule.** An untested backup is a hope.
- Run reconciliation: sums match, counts match between source and derived, no orphans, no negative balances. Alert on differences.
- Prefer append-only records for important facts, and corrections as new entries, as accountants do.
- Record *why* a change was made (the request or event), not only the resulting row.
- Check end to end, across the whole pipeline.

## Data about people
Ask of every personal field and every automated decision:
- **Need**: what is it for? If nothing yet, do not collect it. Stored data is also a liability: breach, sale, compulsion by a future government.
- **Understanding**: would the user be surprised to learn about it? Data often concerns people who never agreed.
- **Retention**: when is it deleted? By what job? Does deletion reach replicas, caches, search, logs, analytics, event history and backups?
- **Decisions about people**: can they see why, correct wrong input and appeal? Do seemingly neutral inputs (postcode) stand in for protected traits? Does the output feed back into the next input?
- Control over other users' view of the data is not control over the company's use of it. Say which one a setting provides.

Legal duties differ by place. Flag them for a qualified person rather than ruling on them.

## Check in code
- The same fact written by two code paths to two stores.
- Cache invalidation spread across many call sites; no expiry; no rebuild command.
- POST endpoints that create money, orders or messages with no idempotency key; keys generated per attempt.
- No scheduled reconciliation or restore test.
- Personal data in logs, analytics events or URLs; "soft delete" presented as deletion.
