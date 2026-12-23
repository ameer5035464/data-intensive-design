# Encoding and schema evolution (Ch. 4)

Read this for any migration, API change, event format, or rolling deployment.

## The core fact
Old and new code run at the same time (rolling deploys, clients that never update), and **data outlives code**: five-year-old rows are still in their original form. So every change needs:

- **Backward compatibility**: new code reads old data. Usually easy.
- **Forward compatibility**: old code reads new data. Harder: old code must ignore what it does not know.

| Dataflow | Needed |
|---|---|
| Database | Both. During a rolling deploy, old code reads rows written by new code |
| Service API (servers upgraded first) | Backward on requests, forward on responses |
| Public API or mobile clients | Same, for a long time, because you cannot force upgrades |
| Message queue / event log | Both. Producers and consumers deploy in any order, and stored events may be replayed years later |

## Safe change rules
| Change | Rule |
|---|---|
| Add a field | Optional or with a default. Never newly required |
| Remove a field | Only if optional/defaulted; stop reading it everywhere first; never reuse its tag number or name with a new meaning |
| Rename | Binary tag formats: free. JSON, columns, Avro: treat as add + copy + remove (Avro can use reader aliases) |
| Change type | Widening is safe for new readers but old readers may truncate |
| Single to list | Depends on the format; otherwise add a new field |
| Add an enum value | Old readers will meet it: define what they do with an unknown value |

**Unknown-field trap:** old code reads a record, maps it to a model object, changes one field and writes the whole object back, silently deleting the field that newer code added. Update only the changed columns, or preserve unknown fields. The same applies to consumers that republish events.

## Expand and contract (applies the rules above to a live database)
1. **Expand**: add the new nullable column/table/field. Nothing reads it yet.
2. **Write both** from new code.
3. **Backfill** old rows in small, restartable batches.
4. **Switch reads**, and compare old with new.
5. **Contract**: stop writing the old one, then drop it in a later release.

Each step is a separate deploy that can be rolled back. Never combine a destructive schema change with the code that needs it. Adding a nullable column is usually cheap; rewriting every row is not. Check locking behaviour for the specific engine and version.

## Choosing a format
| Use | Reasonable default |
|---|---|
| Public or cross-organization API | JSON over HTTP with a published schema (OpenAPI) |
| Internal service-to-service, high volume | Schema-driven binary: Protocol Buffers or similar |
| Event streams and large files of records | Avro or Protobuf with a schema registry |
| Analytics archive | Columnar, e.g. Parquet |
| Language built-ins (pickle, Java serialization, Marshal) | Avoid except for very transient data: tied to one language, poor versioning, and decoding untrusted bytes can run arbitrary code |

JSON traps: integers above 2^53 lose precision in JavaScript, so send large IDs as strings; no binary type (Base64 adds a third); no distinction between integer and float; send money as integer minor units or a decimal string. CSV has no schema and vague escaping.

Keep schemas in version control and check compatibility in CI before deploying. A schema that decoding depends on is documentation that cannot go stale.

## Remote calls are not local calls
A network request can be lost, be slow, succeed and lose its reply, or time out with an **unknown** outcome. Therefore:
- Every remote call has a timeout, and the code treats a timeout as "do not know", not "failed".
- Retries need idempotency: a request ID that the server deduplicates.
- Do not hide the network behind something that looks like a method call.
- REST is good for public APIs and debugging; RPC frameworks suit services inside one organization.

A message broker instead of a direct call buffers overload, redelivers after crashes, and decouples sender from receiver. The price: one-way, asynchronous, and the consumer must handle duplicates.

## Check in code
- Migrations that add NOT NULL without a default, rename or drop in one step, or rewrite a large table in one statement.
- ORM saves that write every column.
- Event payloads with no version or schema; consumers that crash on unknown fields or enum values.
- HTTP clients with no timeout; retry loops around non-idempotent POSTs.
