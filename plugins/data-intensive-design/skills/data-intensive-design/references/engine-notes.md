# Engine notes and what has changed since the book

The source is the **2017 first edition**. Its principles hold, but many product details have moved. This file holds facts from **outside the book**, from general knowledge. Before a decision rests on one, check the documentation of the version in use.

## Default isolation: what you get if you do nothing
| Database | Default | Watch |
|---|---|---|
| PostgreSQL | Read committed | `REPEATABLE READ` = snapshot, aborts on lost update. `SERIALIZABLE` = SSI; retry on SQLSTATE `40001` (and `40P01` for deadlock) |
| MySQL InnoDB | Repeatable read | Plain reads use a snapshot; does **not** detect lost updates. Use atomic updates or `FOR UPDATE` |
| SQL Server | Read committed | Lock-based unless `READ_COMMITTED_SNAPSHOT` is on. `SNAPSHOT` is a separate level |
| Oracle | Read committed | "Serializable" is snapshot isolation, so write skew is possible |
| SQLite | Serializable | One writer at a time. Use WAL mode, a busy timeout, and `BEGIN IMMEDIATE` for read-then-write |
| MongoDB | Single document atomic | Multi-document transactions exist. Set read and write concern explicitly |
| Cassandra | Last write wins by timestamp | Lightweight transactions provide compare-and-set at higher cost |
| DynamoDB | Eventually consistent reads | Strong reads optional on tables, not on global secondary indexes. Conditional writes and transactions available |
| Redis | Single-threaded commands | Lua/`MULTI` for grouped steps. Default persistence can lose recent writes; replication is asynchronous |

## Book statements that have aged
| Book (2017) | Since then |
|---|---|
| Document databases have weak joins and no multi-document transactions | MongoDB has `$lookup` and multi-document transactions. The modelling advice still applies |
| MySQL copies the table for `ALTER TABLE` | Many changes are now in-place or instant. Check the specific operation and version |
| Adding a column with a default is costly in some engines | PostgreSQL 11+ stores a constant default without rewriting. Volatile defaults still rewrite |
| Kafka depends on ZooKeeper; atomic commit is planned | Kafka has transactions and idempotent producers, and runs on its own Raft quorum (ZooKeeper removed in 4.0) |
| Object stores may return stale data | Amazon S3 has been strongly consistent for reads after writes since late 2020. Others vary |
| Protobuf `required` / `optional` | proto3 dropped `required`. The rule "never add a required field" stands |
| Distributed SQL mostly inside Google | Spanner, CockroachDB, YugabyteDB, TiDB and others are available. Cross-region latency is still physics |
| Hadoop MapReduce as the batch example | Mostly replaced by Spark, Flink, cloud warehouses and open table formats. The principles carry over |
| European privacy law "being developed" | GDPR has applied since 2018, and many other places have their own laws |

## Practical guards for PostgreSQL
- `SET lock_timeout` before DDL, so a waiting `ALTER` does not queue all traffic behind it.
- `CREATE INDEX CONCURRENTLY` on live tables (it cannot run inside a transaction).
- Add foreign keys and checks as `NOT VALID`, then `VALIDATE CONSTRAINT`.
- No overlapping ranges: `EXCLUDE USING gist (room_id WITH =, during WITH &&)`, with the `btree_gist` extension for the equality part.
- Claim jobs from a queue table with `FOR UPDATE SKIP LOCKED`.
- Set `statement_timeout` and `idle_in_transaction_session_timeout`.

## Vector search and AI features
Embeddings are derived data: record the source, the model version and the rebuild command. Changing the model means re-embedding everything side by side. Approximate indexes trade recall for speed, so measure recall. A start inside the existing database is often enough. Model calls are slow remote calls with unknown outcomes: timeouts, retries, idempotency and queues apply.
