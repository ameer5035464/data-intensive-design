# Distributed systems: faults, consistency, consensus (Ch. 8–9)

Read this when more than one process or machine must cooperate: services calling services, distributed locks, leader election, scheduled jobs on several instances, multi-region.

**If it can run on a single machine, that is usually worth doing.** Distribution is justified by fault tolerance, nearness to users, or load beyond one node.

## Assume all of this
| Assumption | Consequence |
|---|---|
| Messages can be lost, delayed, or duplicated by retries | No reply means *unknown*: lost request, dead node, slow node and lost reply look identical |
| Clocks disagree and jump | Timestamps from different machines cannot order events |
| Any process can pause for seconds or minutes (GC, VM suspension, disk) and not know it | "I checked the lease a moment ago" proves nothing |
| Partial failure is normal; "limping" nodes are worse than dead ones | Test slow, not only down |

## Timeouts, retries, overload
- There is no correct timeout. Measure round-trip distribution and choose; too short declares busy nodes dead and shifts load to others, which can cascade.
- Retry with a limit, backoff and jitter, on idempotent operations only, and preferably at one layer. Retries at several layers multiply.
- Bound every queue, and shed load rather than letting latency grow without limit.
- A TCP acknowledgement does not mean the application processed the request. Only an application-level reply does.
- Define and test what users see when each dependency is down. Showing an error can be a perfectly good answer; not knowing what happens is not.

## Clocks
- Durations and timeouts: monotonic clock. Calendar time: time-of-day clock. Never subtract time-of-day values to measure elapsed time.
- Order events with a sequence from one leader/log, a version number, or logical clocks (Lamport timestamps give an order; version vectors also detect concurrency).
- If correctness depends on clock synchronization, monitor offsets and remove bad nodes.
- Client device clocks are untrusted input.

## Locks and leases need fencing
A client can get a lease, pause, lose the lease, wake up and write. So:
1. The lock service hands out a **number that increases with every grant**.
2. The client sends it with each write.
3. **The resource** rejects any number lower than the highest it has seen.

Client-side checking alone is not enough. Before using a distributed lock, ask whether it is for *efficiency* (a rare double run is harmless: a simple lock is fine) or *correctness* (then fence it, or better, replace it with a unique constraint, compare-and-set or idempotent write in the database).

## Consistency: ask for as little as is correct
| Level | Promise | Cost |
|---|---|---|
| Linearizable | Behaves as one copy; reads see the latest completed write | Latency always; unavailability for cut-off nodes in a network fault |
| Causal | Effects never appear before causes | Much cheaper; stays available |
| Eventual | Replicas converge at some point | Cheapest; the application handles every anomaly |

**Linearizable is genuinely needed for:** locks and leader election; hard uniqueness (usernames, one seat one person); hard limits (balance never negative); and when a **second channel** can outrun replication, such as putting a message on a queue about a file that is still replicating.

Notes:
- Linearizability (recency of one object) is not serializability (isolation of transactions). Snapshot-based serializability is not linearizable.
- Quorums (`w + r > n`) do not give linearizability in general. Assume leaderless stores do not provide it.
- Coordination services may serve stale reads by default. Ask for a linearizable read when it matters.
- Avoid labelling systems CP or AP. Say what happens to reads and writes when a named link fails.

## Problems that are all consensus in disguise
Leader election, atomic commit across nodes, uniqueness across nodes, locks/leases, membership, total ordering of messages. Implementing any of them by hand has a poor record. Options, simplest first:
1. Let **one database with one leader** decide (a constraint or transaction). Enough for most products.
2. Use a proven coordination service (etcd, ZooKeeper, Consul) for small, slow-changing metadata. Not for application data.
3. Never invent a protocol.

Majorities: 3 nodes tolerate 1 failure, 5 tolerate 2. More voters make it slower, not safer in proportion.

## Two-phase commit
Atomic across participants, but if the coordinator dies after "yes" votes, participants hold locks until it returns. Every participant must be up, so it amplifies failures. Inside one distributed database it can work well. **Across different technologies (database + broker) avoid it**: prefer a log, an outbox and idempotent consumers.

## Safety and liveness
State what must *never* happen (two owners, lost payment) separately from what must *eventually* happen (a reply, convergence). The first must hold even during the worst outage. The second may wait for recovery.

## Check in code
- Scheduled jobs that assume one instance.
- `now()` compared between machines, or used as a version or tie-breaker.
- "Check lock, then do slow work, then write" without a token.
- Publishing a message before the data it refers to is committed and visible.
- `catch (Timeout) { markAsFailed() }`.
- Trusting client-supplied values: the server is the authority.
