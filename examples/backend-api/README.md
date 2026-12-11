# Illustrative backend API — Fulfillment events

A partner submits shipment updates asynchronously. Use Advanced here because several parties depend on recoverable state transitions and reconciled audit evidence. No visual product surface is planned.

## Drivers and contract

- Durable acknowledgment matters more than immediate completion. Agree on peak rate, recovery time, retention and maximum queue age before sizing. Keep tenant separation and traceability across retries.
- POST /v1/events requires an authenticated partner with submit permission. Derive tenant from identity. Require eventId, shipmentId, positive integer sequence, type and schemaVersion. Example synthetic payload follows.

```json
{"eventId":"evt-7","shipmentId":"box-3","sequence":2,"type":"shipped","schemaVersion":1}
```

Respond 202 only after durable commit with receipt ID and status URL. The same tenant and event ID with equivalent validated content returns the original receipt. Reject different content under the same key with 409, invalid schema with 422 and insufficient permission with 403. On a temporary store outage return 503. Retry with the original key and bounded backoff. GET /v1/receipts/{id} requires tenant-scoped read access and reports pending, applied or quarantined.

A worker reads committed inbox rows. For each shipment apply the next sequence and mark the receipt in one transaction. Hold gaps for reconciliation. Quarantine conflicting sequence reuse or exhausted retries. Replays retain identity. A future external notification would need its own recoverable delivery contract.

## ADR 0001 — Proposed durable inbox

**Context and problem** — A partner may lose the acknowledgment after commit. Duplicate application would corrupt shipment history. Current assumption is one transactional store with unique constraints.

**Alternatives** — In-memory dispatch loses accepted work on restart. An independent broker adds a second durability boundary. A database inbox allows the receipt and work item to commit together.

**Decision proposed** — Use a unique tenant and event key, retain a canonical payload digest and process with a leased worker. Serialize updates per shipment. This simplifies recovery at the cost of polling and database load. Assign a reconciliation owner and expire leases safely.

**Reversal and review** — Introduce a broker behind the same receipt contract if measured lag exceeds the agreed objective under representative load. Drain or reconcile outstanding rows before switching ownership. Requires technical owner approval.

## Evidence plan

Test validation and state transitions at unit level. Run concurrent duplicates, crash after commit, expired lease, out-of-order sequences, restore and replay against an isolated database. Check client contracts for 202, 409 and retry safety. Reconcile each accepted ID with exactly one receipt and at most one applied effect. Observe oldest pending age, quarantine count, processing latency and conflicts. Trace receipt IDs in protected logs without payloads. Alert the operations owner on sustained age breaches and pause intake if durability is uncertain.

Resume at workload and recovery objectives. No throughput or recovery result is claimed.
