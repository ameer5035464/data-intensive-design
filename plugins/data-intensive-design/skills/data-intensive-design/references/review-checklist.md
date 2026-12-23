# Review checklist

Use this for reviewing an existing project or a pull request. Read the code first; do not ask the user what the code can tell you.

## Find the evidence
Search for these, adjusted to the language:

| Look for | To find |
|---|---|
| Schema, migrations, ORM models | Missing constraints, unbounded lists, unsafe migrations |
| `begin`, `transaction`, `atomic`, isolation settings | What is protected, and at which level |
| Read, then `if`, then write | Lost update, write skew |
| `publish`, `send`, `enqueue`, `index(`, `cache.set` near a database write | Dual writes, premature publishing |
| HTTP/RPC clients | Missing timeouts, unsafe retries |
| Consumers, workers, cron | Duplicates, acknowledgement order, several instances |
| Connection strings, replica use | Stale reads |
| `now()`, `Date.now`, `time.time` | Clock used for ordering, durations, windows |
| Deploy and backup configuration | Rollback, restore, single points of failure |

## Questions, in order of damage
**1. Can it corrupt or lose data?**
- [ ] Can two simultaneous requests break an invariant?
- [ ] Is every "must be unique / not negative / must exist" enforced by the database?
- [ ] If the process dies between any two writes, what is left behind?
- [ ] If the same request or message arrives twice, does the effect happen twice?
- [ ] Is any fact written to two stores by application code?
- [ ] Can acknowledged writes be lost on failover, and has someone accepted that?
- [ ] Has a backup been restored recently? How long did it take?

**2. Can it fall over?**
- [ ] Timeout on every remote call? Retries limited, with backoff and jitter?
- [ ] What happens when each dependency is slow, not down?
- [ ] Any unbounded queue, list, query or payload?
- [ ] Single machine or process whose loss stops everything?

**3. Can it be changed safely?**
- [ ] Do old and new code work against the schema during a deploy?
- [ ] Can the last deploy be rolled back without losing data?
- [ ] Do events and APIs tolerate unknown fields and values?
- [ ] Can each derived dataset be rebuilt with one command?

**4. Will it keep up?**
- [ ] Queries per request; indexes for each filter; fan-out for the largest user or tenant?
- [ ] p95/p99 measured, per endpoint, at the client side?
- [ ] Analytic queries away from the serving database?

**5. Can anyone tell what is happening?**
- [ ] Error rate, latency percentiles, saturation, replication lag, queue age?
- [ ] Reconciliation that would detect silent damage?

**6. Is it right to hold this data?**
- [ ] Purpose, retention and real deletion for personal data?

**7. Is it simpler than it could be?**
- [ ] Any system, service or queue with no number that justifies it? Recommend removal.

## Report findings like this
```
[Severity] Title: file:line
What happens: the exact interleaving or failure, step by step
Impact: who notices, and is it permanent?
Fix: smallest sufficient change, with code
Verify: the test or query that proves it
```
**Critical**: permanent loss or corruption, money, privacy. **High**: outage or wrong results under realistic load. **Medium**: hurts when growing or changing. **Low**: hygiene.

Give the concrete interleaving ("A reads 1, B reads 1, both write 0"). If one cannot be constructed, it is a question and not a finding. Say what was not examined. If the design is sound, say so and stop.
