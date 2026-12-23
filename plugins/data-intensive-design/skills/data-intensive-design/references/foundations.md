# Foundations: reliability, scalability, maintainability (Ch. 1)

Read this when framing any new system, setting targets, or arguing about "will it scale".

## Reliability: stop faults becoming failures

A *fault* is one component misbehaving; a *failure* is the user losing the service. Faults cannot be driven to zero, so design so that they do not turn into failures. Security breaches are the exception: they cannot be undone, so prevent them.

| Fault class | Character | What to do |
|---|---|---|
| Hardware | Random, mostly independent | Redundancy; survive loss of a whole machine; this also buys rolling upgrades |
| Software | Systematic, correlated across nodes, dormant until an assumption breaks | Write assumptions down; isolate processes; let them crash and restart; limit shared-resource use; monitor; self-check invariants in production (messages in = messages out) |
| Human | Configuration mistakes are a leading cause of outages | Interfaces that make the right thing easy; sandbox with realistic data; fast rollback; gradual rollout; ability to recompute data; clear telemetry |

Fault handling that is never exercised does not work. Trigger faults deliberately (kill processes, restore backups, drop connections) in tests.

Cutting reliability for a prototype or thin-margin product is legitimate. Doing it without saying so is not: record each corner cut.

## Scalability: a question, not a label

"X is scalable" means nothing. Ask: *if load grows in this particular way, what are our options?*

1. **Describe load** with a few load parameters that fit this system: requests/s, read:write ratio, concurrent users, cache hit rate, payload size, data volume and growth, **fan-out** (how many downstream reads/writes one request causes), and the *distribution* (is it the average or a few extreme keys that hurts?).
2. **Describe performance**: throughput for batch jobs, response-time percentiles for online services.
3. **Ask both questions**: with resources fixed, what happens as the parameter grows? To keep performance fixed, how much more resource is needed?

### Worked pattern: work at read time or write time?
A social home timeline can be built by joining at read time (cheap posts, expensive reads) or by pushing each post to every follower's cached timeline (expensive posts, cheap reads). When reads outnumber writes by orders of magnitude, precompute on write. When a few accounts have huge fan-out, treat those few differently and merge them in at read time. The same choice appears in feeds, notifications, dashboards, search indexes and permission checks. Use the numbers, then look for the outliers that break the average.

### Measuring response time
- Use percentiles (p50, p95, p99, sometimes p999), never only the mean: the mean does not say how many users waited.
- The slowest requests often belong to the customers with the most data, who are often the most valuable.
- One user request that calls several backends waits for the slowest, so a small share of slow calls becomes a large share of slow pages (**tail latency amplification**).
- A few slow requests hold up the queue behind them (**head-of-line blocking**), so measure at the client.
- Load generators must keep sending regardless of responses. Waiting for each reply hides queueing.
- Never average percentiles across machines or time windows. Merge histograms.
- Chasing extreme percentiles has diminishing returns; choose a target and stop.

### Coping with load
- Expect to rethink the architecture at roughly each order of magnitude of growth. Do not build for three orders ahead.
- Stateless services scale out easily. Stateful data is where distribution costs complexity, so keep the database on one node until cost or availability forces otherwise.
- A few large machines are often simpler and cheaper than many small ones.
- Autoscaling suits unpredictable load; manual scaling has fewer surprises.
- For an unproven product, speed of iteration matters more than hypothetical scale. Wrong load assumptions make scaling work wasted or harmful.

## Maintainability: where most of the cost is

- **Operability**: good monitoring of internals; no dependence on a single machine; documented model ("if I do X, Y happens"); good defaults with overrides; self-healing plus manual control; predictable behaviour.
- **Simplicity**: remove *accidental* complexity, the part that comes from the implementation and not from the user's problem. Symptoms: state-space explosion, tight coupling, tangled dependencies, inconsistent naming, special cases. The main tool is a good abstraction.
- **Evolvability**: requirements will change. Simple systems with clean abstractions change more easily.

## Questions to answer before designing
- What must be correct, and what is merely nice to have fresh?
- What are the 2–4 load parameters, with current and 10x values? Mark estimates as estimates.
- What are the p50 and p99 targets for the main operations?
- Which faults are tolerated, which are not, and who has agreed to that?
- How is a bad deploy, or a bug that wrote bad data, undone?
