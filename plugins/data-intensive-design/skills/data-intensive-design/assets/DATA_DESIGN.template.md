# Data design: <project>

_Last reviewed: <date>. Update this file in the same change that alters any answer below._

## 1. What must never go wrong
Invariants, and what enforces each one.

| Invariant | Enforced by |
|---|---|
| e.g. A seat has at most one active booking | Unique index on (event_id, seat_id) where status = 'active' |

## 2. Load
| Parameter | Now | Expected in 12 months | Source (measured / estimated) |
|---|---|---|---|
| Requests/s at peak | | | |
| Read:write ratio | | | |
| Data size and growth | | | |
| Largest single user/tenant | | | |

Targets: p50 ___ ms, p99 ___ ms, availability ___. Data loss tolerated (RPO) ___, time to recover (RTO) ___.

## 3. Data map
| Dataset | Record or derived | Source / updated by | Max staleness | Rebuild with |
|---|---|---|---|---|

## 4. Decisions
### D1. <title>
- **Choice:**
- **Because:** the number or requirement that led to it
- **Rejected:** alternative, and why
- **Gives up:** what gets worse
- **Revisit when:** a measurable trigger

## 5. Failure behaviour
| If this fails or slows | Users see | Data effect | Recovery |
|---|---|---|---|

## 6. Personal data
| Field | Purpose | Kept for | Deleted by |
|---|---|---|---|

## 7. Corners cut on purpose
| Shortcut | Risk | Fix before |
|---|---|---|
