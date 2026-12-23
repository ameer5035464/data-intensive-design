# Replication and partitioning (Ch. 5–6)

Read this before adding replicas, going multi-region, supporting offline clients, or sharding.

**First question: is either needed?** Replicate for availability, for nearness to users, or for read throughput. Partition only when data or *write* load exceeds one machine. A single node with a tested backup and a standby serves many products.

## Choosing a replication style
| | Single-leader | Multi-leader | Leaderless |
|---|---|---|---|
| Writes go to | One node | A leader per site/device | Several nodes at once |
| Conflicts | None | Yes, detected after both succeeded | Yes |
| Good for | Almost everything (**default**) | Multi-region writes, offline clients, collaborative editing | High availability and low latency where stale reads are fine |
| Cost | Failover; leader is the write limit | Conflict resolution; trouble with auto-increment keys, triggers, constraints | Weak guarantees; staleness is hard to monitor |

Multi-leader inside one datacenter rarely pays off. An app that works offline **is** a multi-leader system, with every device a leader: design its conflict handling explicitly.

## Synchronous or asynchronous
- Fully synchronous to every replica: one dead node stops all writes. Impractical.
- Semi-synchronous (one synchronous follower): two up-to-date copies.
- Asynchronous: fast, but **a write confirmed to the user can be lost on failover**. Decide this on purpose for money, orders and anything legally binding.

## Failover hazards
Lost un-replicated writes; reused auto-increment IDs that then clash with other systems (this has exposed private data to the wrong users); split brain with two leaders; timeouts so short that load spikes trigger failover and make things worse. Rehearse failover. Manual failover is a respectable choice.

## Replication lag: which guarantee does each screen need?
Ask of every read from a replica: *what does the user see if lag is several minutes?*

| Guarantee | Anomaly prevented | How |
|---|---|---|
| Read-your-writes | "I saved it and it vanished" | Read the user's own editable data from the leader; or read from the leader for a period after a write; or remember the write position and wait for a replica that has reached it. Across devices, that metadata must live centrally |
| Monotonic reads | Refresh makes a comment disappear | Pin each user to one replica (by hash of user ID) |
| Consistent prefix | Answer appears before the question | Keep causally related writes in the same partition |

Pretending asynchronous replication is synchronous causes trouble later. Monitor lag and alert on it.

## Write conflicts
1. **Avoid**: route all writes for a record to one home leader. The best strategy; breaks when the home moves.
2. **Merge** in a way that converges: CRDTs, operational transformation, or domain merge logic. Merging sets by union resurrects deleted items, so keep **tombstones**.
3. **Keep both** and let the application or user resolve.
4. **Last write wins**: converges by silently discarding acknowledged writes, and clock skew can drop writes that were not even concurrent. Acceptable for caches, or when every key is written once and never changed.

Two operations are *concurrent* when neither knew about the other; clock time is irrelevant. Version vectors detect that; timestamps do not. Some conflicts are not on the same record: two bookings for one room at the same time.

## Quorums
With `n` replicas, `w` write and `r` read acknowledgements, `w + r > n` makes reads *likely* to see the latest write. It is not a guarantee: sloppy quorums, concurrent writes, partially failed writes and restores from stale replicas all break it. Common choice: n=3, w=2, r=2. Values rarely read need background anti-entropy, not only read repair.

## Partitioning

### Choosing the key
| Scheme | Good | Bad |
|---|---|---|
| Key range | Efficient range scans | Hot spot if keys arrive in order (timestamps, sequences) |
| Hash of key | Even spread | Range scans hit every partition |
| **Compound**: hash the first part, sort by the rest, e.g. `(user_id, created_at)` | Even spread **and** ordered scans within one entity | No range over the first part |

Choose the key so that the commonest operations, and anything that must be transactional, stay in **one partition**. Multi-tenant systems: tenant ID is usually the first candidate, then check for a giant tenant.

**Hot keys** survive hashing (a celebrity, a viral item, one huge tenant). Split only the known hot keys by adding a small random suffix. Reads must then gather all pieces, and you must track which keys are split.

### Secondary indexes
- **Local** (stored with the document): cheap writes, but reads query every partition and suffer tail latency.
- **Global** (partitioned by term): one-partition reads, but slower writes that are usually asynchronous, so a read just after a write may miss it.

### Rebalancing
- Never `hash(key) mod N` for stored data: changing N moves almost everything.
- Fixed number of partitions, many more than nodes: simple; the number caps growth, so choose with care.
- Dynamic splitting: adapts to volume; pre-split an empty database.
- Keep a person in the loop. Automatic rebalancing plus automatic failure detection can turn one slow node into a cascading failure.

### Routing
Clients find the right partition through any node, a routing tier, or a partition-aware client. All must agree on the assignment, which is a consensus problem: use the database's mechanism or a coordination service, not a home-made one.

## Check in code
- Reads from a replica immediately after writes in the same user flow.
- `updated_at` comparisons used to resolve conflicts.
- Partition or shard keys that are dates, sequences, or low-cardinality values.
- Queries that lack the partition key.
- In-process `hashCode()`-style functions used for partitioning: some give different values in different processes.
