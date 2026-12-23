# Transactions and concurrency (Ch. 7)

Read this whenever two requests could touch the same data, or one operation writes to more than one row. That is most features involving money, stock, bookings, quotas, counters, usernames, or status changes.

Concurrency bugs almost never show up in tests, because they need unlucky timing. Find them by reading, using the shapes below.

## What transactions give you
- **Atomicity** = abortability: a failure part-way undoes everything, so retrying is safe.
- **Isolation**: concurrent transactions do not see each other half-done. *How much* depends on the level.
- **Durability**: committed data survives, within limits. Combine disk, replication and backups.
- **Consistency** is the application's job: the database cannot know your invariants unless you declare them as constraints.

"ACID" on a product page does not say which isolation level applies. Look up the default and what its name means there: "repeatable read" and "serializable" mean different things in different products.

## Race conditions and what stops them
| Anomaly | Shape | Stopped by |
|---|---|---|
| Dirty read / dirty write | Seeing or overwriting uncommitted data | Read committed |
| Read skew | A long read sees different parts at different times: totals do not add up | Snapshot isolation. Needed for backups, reports, integrity checks |
| **Lost update** | Two read-modify-write cycles; one vanishes | Atomic update, row lock, version check, or automatic detection where the database has it |
| **Write skew** | Read a condition, decide, write to a **different** row; the condition is no longer true | Serializable isolation; a constraint; or locking the rows the decision relied on |
| Phantom | The check looks for the **absence** of rows, so there is nothing to lock | Serializable; unique/exclusion constraint; materialized lock rows |

### Recognise these shapes in code
```
# LOST UPDATE
row = get(id); row.count += 1; save(row)
→ UPDATE t SET count = count + 1 WHERE id = :id

# WRITE SKEW / PHANTOM (check-then-act)
if count(bookings overlapping slot) == 0: insert(booking)
if on_call_count > 1: remove_me()
if balance >= amount: insert(spend)
if not exists(username): create(user)
```
The last group is unsafe even inside a transaction at the usual default isolation level. Wrapping code in `BEGIN/COMMIT` does not fix check-then-act.

## Pick the lightest tool that is sufficient
1. **Database constraint** (unique, foreign key, check, exclusion on ranges). Best: cannot be forgotten in a new code path.
2. **Atomic operation**: `SET stock = stock - 1 WHERE id = ? AND stock >= 1`, then check the number of affected rows.
3. **Version check (compare-and-set)**: `... WHERE id = ? AND version = ?`; zero rows affected means reload and retry. Good for user edits spread over several requests. Confirm the condition is evaluated against current data, not an old snapshot.
4. **Explicit lock**: `SELECT ... FOR UPDATE` on every row the decision depends on. Easy to forget in one place; take locks in a consistent order.
5. **Serializable isolation**: covers everything, including the race nobody noticed. The caller must retry aborted transactions. A sound default when invariants span rows and contention is moderate.
6. **Materialized conflict rows** (a table of slots only to lock): last resort.

Locks and compare-and-set assume a single up-to-date copy. They do not work on multi-leader or leaderless stores.

## How serializability is implemented, and its price
| Method | Suits | Price |
|---|---|---|
| Serial execution on one thread | Small, fast transactions; active data in memory; single partition | One slow transaction stalls all; throughput of one core per partition |
| Two-phase locking | High contention where waiting beats redoing | Readers and writers block each other; deadlocks; unstable tail latency |
| Serializable snapshot isolation | Low to moderate contention, spare capacity | Aborts and retries; keep read-write transactions short |

Two-phase *locking* (isolation) is unrelated to two-phase *commit* (atomicity across nodes).

## Transaction hygiene
- Keep them short. Never wait for a user, an HTTP call or an email inside one.
- Retry only **transient** errors (deadlock, serialization failure, failover), with a limit and exponential backoff with jitter. Never retry constraint violations.
- A commit whose acknowledgement was lost may have succeeded. Retrying then does it twice unless an idempotency key prevents that.
- Side effects outside the database are not rolled back. Record the intent in the same transaction and perform it afterwards (outbox; see `streams-and-batch.md`).
- Many ORMs do not retry aborted transactions, and make read-modify-write look innocent.

## Do you need multi-row transactions?
Probably yes if there are foreign keys, denormalized copies, counters beside rows, or secondary indexes kept by the application. If everything written together fits in one document or row, single-object atomicity is enough.

## Test it
Write a test that runs the operation from many threads at once against a real database, then checks the invariant (stock never negative, exactly one booking, sum unchanged). An in-memory substitute has different isolation and proves nothing.
