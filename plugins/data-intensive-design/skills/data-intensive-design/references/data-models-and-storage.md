# Data models and storage engines (Ch. 2–3)

Read this when choosing a database, designing a schema, adding indexes, or mixing analytics with transactions.

## Choose the model from the relationships

| Shape of the data | Natural model | Warning sign that it is wrong |
|---|---|---|
| Self-contained trees, one-to-many, loaded whole | Document (or a JSON column) | Application code joining documents; copies of the same fact to keep in sync |
| Many-to-one and many-to-many, regular structure | Relational | Many tables only to rebuild one tree that is always loaded whole |
| Anything may relate to anything; variable-length paths | Graph | Recursive queries nobody can read; a fixed number of hops hard-coded |
| Events: who did what, when | Append-only log / fact table | Overwriting state and losing history that is later needed |

Data tends to become **more** interconnected as features are added: today's string (`company: "Acme"`) becomes tomorrow's entity with its own page. When unsure, relational with a JSON column for the irregular part is the low-regret start.

### Normalization
- If a human-meaningful value is stored in many places, every copy must be updated when it changes. Store an ID, which never needs to change because it means nothing to people.
- Denormalization is a read optimization. It is fine **when the copy is treated as derived data** with a named process that keeps it in sync (see `derived-data-and-integrity.md`).
- Exception: facts true at a point in time (price on an invoice, address on a shipped order) are not duplicates. Copy them deliberately.

### Schema-on-write or schema-on-read
"Schemaless" still has a schema: it is implicit in the reading code. Enforce on write when records share a structure, which is the usual case. Leave to read time when types are heterogeneous or controlled by an outside party. With schema-on-read, reading code must handle every historical format.

### Documents: practical limits
Locality helps only if most of the document is needed at once. The whole document is usually loaded and rewritten, so keep documents small and avoid ones that grow without bound (comments inside a post, events inside a user).

### Prefer declarative queries
Say what result is wanted and let the optimizer pick the path. Hand-written loops over rows in application code freeze an access path, usually add round trips (N+1), and are hard to parallelise.

## Indexes
- Every index speeds up some reads and slows **every** write. Add them from real query patterns, and remove unused ones.
- A concatenated index `(a, b)` serves `a` and `a + b`, not `b` alone. Order: equality columns first, then the range or sort column.
- A covering index answers a query without touching the row: faster reads, more storage and write cost.
- Two-dimensional ranges (map areas, date × value) need a spatial/multi-dimensional index; a normal B-tree narrows on one dimension only.
- Typos, synonyms and relevance need a full-text index, not `LIKE '%x%'`.

## B-tree or LSM-tree
| | B-tree (update in place) | LSM-tree (append, then compact) |
|---|---|---|
| Typical strength | Reads; predictable latency | Sustained write throughput; compression |
| Watch | Random writes; page fragmentation | Compaction competing with traffic, causing high-percentile spikes; compaction falling behind until disk fills |
| Transactions | Range locks attach naturally to the tree; each key lives in one place | Several copies of a key across segments |

This is a rule of thumb. Benchmark with your own workload. With an LSM store, **alert on the number of unmerged segments and free disk**, because the engine may not slow incoming writes for you.

In-memory databases are fast mainly because they avoid encoding data for disk, not because they avoid disk reads. Check what they guarantee on restart: asynchronous persistence can lose recent writes.

## Transactions (OLTP) or analytics (OLAP)
| | OLTP | OLAP |
|---|---|---|
| Reads | Few rows by key | Scan many rows, few columns, aggregate |
| Writes | Small, random, low latency | Bulk load or event stream |
| Represents | Current state | History of events |
| Bottleneck | Seek / index lookups | Bandwidth: scanning |
| Storage | Row-oriented | Column-oriented, compressed, sorted |

- Do not run heavy analytic scans on the database serving users. First step: a replica. Next: a separate analytic store fed by batch export or change capture. A small company with small data may need neither.
- Warehouse schema: a star, with a fact table of individual events surrounded by dimension tables (who, what, where, when). Keep raw events; aggregates are an optimization that loses detail.
- Sort columnar data by the most common filter first, often date.
- "Column family" stores in the Bigtable style are mostly row-oriented. Do not mistake them for columnar analytics.
- Materialized views and cubes make chosen queries fast and make writes dearer. They cannot answer a question about a dimension you left out.

## Check in code and schema
- Queries inside loops; `SELECT *` on wide rows; filters without a supporting index.
- Lists that grow without bound inside one row or document.
- The same human-readable value stored in several tables with no owner.
- Dashboards or exports reading the primary OLTP database.
- Foreign keys, uniqueness and NOT NULL enforced only in application code though the database could do it.
