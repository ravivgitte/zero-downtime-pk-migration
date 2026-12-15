# Zero-Downtime PostgreSQL Primary Key Migration

## 1. Executive Summary

Use shadow tables on the existing PostgreSQL primary to move 500 million rows from a sequential integer primary key to UUIDv7. Keep the legacy tables authoritative while each live mutation updates both layouts in one commit and a throttled worker fills historical gaps. After validating the parent and child tables, move reads first and then write authority. Both transitions admit new writes throughout.

Proceed only if every writer can use the same database gateway and both the primary and its replicas can sustain the added storage and commit work. A separate target avoids writing a second copy on the source but requires a different availability contract for its write handoff.

## 2. Problem Definition

The assignment requires migrating 500 million parent rows and the relationships that depend on their key. The server, workload, child row counts and service objectives are unspecified. This proposal uses the following acceptance criteria:

| Requirement | Acceptance criterion |
| --- | --- |
| Zero downtime | Valid reads and writes continue within agreed availability and latency objectives. There is no planned global write hold. A request can still contend on the records it touches; platform outages are governed by the service’s availability and recovery policy. |
| Zero dropped writes | A success response follows a durable database commit. Every acknowledged mutation remains in the authoritative history, subject to later valid changes such as deletion. If a response is lost, a retry with the same idempotency key returns the committed outcome without reapplying the mutation, within the documented retry window. |
| No full-table lock | Migration SQL neither acquires nor queues a relation lock that conflicts with ordinary DML on an active business table. PostgreSQL still uses compatible relation locks, row locks, and transaction-level advisory locks. |
| Successful migration | The table that serves production has an enforced `PRIMARY KEY (id)` on a PostgreSQL `uuid` column. Each affected child points to the correct UUID parent through an enforced foreign key (FK). Legacy clients still resolve the same entity during the compatibility window. |

A committed business transaction is never split across the two representations. One durable database decision determines which representation accepts new writes. Preserving the legacy table’s PostgreSQL object ID is outside the scope; if it is mandatory, the design decision changes.

## 3. Assumptions and Scope

The row count, the key change and the availability constraints come from the assignment. Everything below is a design assumption or an approval dependency.

| Area | Assumption and consequence |
| --- | --- |
| PostgreSQL and durability | Use PostgreSQL 18 for native `uuidv7()`. Use write-ahead log (WAL) backed tables, `fsync=on` and an effective `synchronous_commit=on` for mutations. Local flush covers a restart, not loss of the primary. If zero loss across failover is required, require durable acknowledgement from eligible synchronous standbys and fence the old primary on promotion. A replica missing acknowledged WAL is ineligible. |
| Identity | Assume the current integer is `BIGINT`, globally unique for the parent table, immutable and never recycled. Allocate a numeric guard identity for each new order while this protocol is active; expose it as an alias only where the client contract requires it. If ID reuse or tenant-local sequences exist, define a wider, immutable identity before building the map. |
| Relation group | For illustration, `orders.id` is referenced by `order_lines.order_id`. A line’s own `BIGINT` primary key need not change. The plan covers all tables whose enforced relationships must move to the new relation objects, even when some of their keys keep the same type. The base design assumes the FK graph can be rebuilt without adding an FK against an unchanged hot table. |
| Business transactions | An order and its dependent rows form the usual unit of mutation. A writer can identify and lock every order and other resource whose state affects its decision before modifying data. A multi-order command must follow the same protocol in a fixed lock order. Dynamic bulk changes, reparenting, or cross-order invariants without this coverage block activation until designed explicitly. |
| Writers and release | API servers, background jobs, importers, repairs and operational tools can be upgraded or fenced. Old and new API versions coexist, but all active service versions use the same database-owned admission rules. Migration admission uses PostgreSQL `READ COMMITTED` and fresh control reads. If stronger isolation is necessary for an existing command, do not silently weaken it to fit this design. |
| Load and infrastructure | Reads, inserts, updates and deletes continue, including at peak load. Actual peak demand, hot keys, child fan-out, CPU quota, memory, disk, I/O, WAL, archive and standby apply headroom are unknown until discovery. Both the dual-write path by itself and the combination with bounded copy and validation must fit the service budget. |

## 4. Technical Challenges

Size the migration by the full FK graph: wide child rows and high fan-out can dominate I/O, WAL and audit cost. The new FK must preserve which parent a child belongs to, not just find a valid UUID. The key type also affects indexes, joins, triggers and client validation.

Sequence allocation is not commit order. A copy cursor bounds history but does not capture live changes. A delayed worker can overwrite a newer value or resurrect a deleted row; a route switch can miss an already admitted transaction. A correct design needs ordering for both races.

Copy, audit, WAL flush and standby replay compete with foreground traffic. Long snapshots can impede vacuum, and even a queued DDL lock can block new writes. Data parity, health, disk and latency are separate readiness checks.

## 5. Design Alternatives and Decision

| Dimension | Shadow tables on the same primary | Separate PostgreSQL target |
| --- | --- | --- |
| Live writes and control | All writers use a shared gateway. One commit updates the old and new layouts. New write admission can remain open at the final flip. | Source writes continue during copy. Logical capture observes covered commits, including from non-gateway producers, but **every** source writer must be controllable at the final fence. |
| Capacity and WAL | Both layouts and indexes occupy the same primary and standby storage. Mirror writes and copy add primary I/O, CPU and WAL. No migration logical slot is needed. | Target pays for the new heaps, indexes, spool and apply work. Source still pays for snapshot reads, logical decoding, retained WAL and row versions held by the snapshot. Requires reliable network and an apply rate above incoming change volume. |
| Historical rows and FKs | Copy with per-order guards and current row images. Map parents before their dependent rows; create the new constraints on empty tables. | Copy one exported snapshot into a prebuilt schema. Capture and transform changes from that snapshot’s logical consistency point, replaying whole source transactions and preserving the derived UUID relationships. |
| Cutover and locks | Publish read and write epochs; drain retired epochs while admitting their replacements. No active-table rename or key replacement. | No primary key DDL on the source table. To prove a finite end of source writes, seal source admission and apply through a final committed marker. Writes arriving in that interval must wait for the elected database. |
| Recovery and complexity | On one primary, the business change, receipt and epoch are durable in the same database. Early rollback restores legacy routing; after the authority flip the UUID layout is repaired forward. | Source position, durable capture, target apply and authority are distinct. Lost WAL or snapshot continuity can require a rebuild. A target failure during handoff can prolong the hold; stale source writes cannot safely be reopened on a timeout. |

**Decision:** use shadow tables. The gate that changes authority is a database row update, and the mutation on either side of that update uses the same per-entity serialization. This fits a strict no-hold requirement if both capacity and writer control are confirmed. An in-place UUID column and a concurrently built unique index would reduce preparation locks, but still leave a conflicting lock for the final primary key and FK changes.

**Conditional fallback:** a separate target is appropriate if shadow storage or mirror latency will not fit, `wal_level=logical` is already available, and the service explicitly permits a bounded write hold. Its consistency protocol is:

1. Create a logical slot and use its exported snapshot and consistency position together. Keep that snapshot importable for copy restarts. Copy parent identities, children, idempotency receipts and pending outbox records in dependency order. Persist each target page and its cursor atomically. Compare typed rows and keys against that same snapshot before applying changes. If the export is lost before baseline completion, rebuild the baseline rather than mixing snapshots.
2. Capture committed changes from the same source and slot generation. Persist each complete transaction and its end LSN (WAL position) before giving flush feedback. Apply the decoded operations in commit order, with the changes and applied checkpoint in the same target transaction. Verify duplicates against durable transaction identities. Preserve omitted unchanged TOAST values; reject unexpected relation definitions or missing replica keys. Validate data, slot continuity and apply capacity before handoff. Sequence positions, privileges and DDL need separate preparation; logical capture does not transfer them as ordinary row changes.
3. Fence old writers at the database, drain admitted transactions and commit a marker on the source. Apply through that marker’s exact commit position, verify the changed keys and initialize target sequences beyond issued IDs while both sides are fenced. Keep source reads available until the target has applied the marker. Switch and drain source reads before opening target writes. New writes may enter a bounded durable journal with their original keys; placing a request there is not a business acknowledgement.
4. Elect the target with a durable decision tied to the same attempt token. Execute parked commands using their original idempotency keys and acknowledge them only after the target commits the effect and receipt. Close and drain journal admission in a coordinated transition to direct writes so a late park cannot strand a command. Restore source admission only after a durable abort makes target election impossible for that token. If authority is uncertain, keep the source sealed. No lag metric alone proves the fence, and this protocol does not meet the selected no-hold contract.

## 6. Proposed Architecture

```mermaid
flowchart LR
    clients["API services and jobs"] --> gateway
    worker["Throttled copy worker"] --> txn
    auditor["Read-only validator"] --> legacy
    auditor --> uuid
    controller["Cutover controller"] --> control
    subgraph primary["Existing PostgreSQL primary"]
        gateway["Command and query gateway"] --> control["Durable read and write epochs"]
        gateway --> txn["Database transaction with order guards"]
        txn --> legacy["Legacy BIGINT tables"]
        txn --> uuid["UUID parent and child tables"]
        txn --> identity["Integer-to-UUID map"]
        txn --> ledger["Shared receipt ledger and outbox"]
    end
```

Only mirror-mode commands write both layouts. Queries follow the read epoch. The worker uses the gateway’s order guards, and the controller governs copy and authority. Application roles execute the gateway; they cannot change business tables directly. The shared receipt ledger and outbox retain command and event identity across the switch.

## 7. Detailed Migration Plan

### 7.1 Discover dependencies and decide whether to start

Create a signed dependency manifest before changing the schema. Query `pg_attribute` and `pg_attrdef` for every column, type, default, nullability and generated expression. Walk `pg_constraint` from the root along inbound FKs; pair `conkey` and `confkey` by ordinal position to list the actual child and parent columns, including composite keys. Inspect outbound FKs, their actions and validation status, partition ancestry, indexes, unique rules, triggers, row security, views, functions and publication memberships. Record relation OIDs so a dependency still bound to the old table cannot be mistaken for a consumer of the new one.

Find application dependencies using both code and observed traffic. Review routes, request validators, hardcoded numeric IDs and casts, ORM bindings, cache keys, URLs, authorization claims, job payloads, outbox events, CDC, reports, searches and warehouse joins. Enumerate writer roles, inherited grants, direct SQL, batch jobs and emergency access. Reconcile observed sessions and statements with service ownership and grants; absence from a log sample does not prove a writer is gone.

**Proceed when** each dependency has a migration or retention owner, every writer can be fenced, and the primary and standby capacity checks support the intended workload. Unknown writers, unhandled FK edges, unsupported transactions or inadequate headroom block activation.

### 7.2 Prepare schema and identity

Create the UUID layout in a separate schema. The new parent declares `id uuid PRIMARY KEY` and references the map’s unique UUID. A child with a mandatory relationship declares `order_id uuid NOT NULL REFERENCES orders_uuid(id)`. Preserve business constraints, nullability and delete behavior where relevant. Create FK lookup indexes explicitly; PostgreSQL does not add them on the referencing side. Build constraints, indexes and the mapping on empty new relations, with no FK DDL against a live old relation. For an old composite tenant FK, preserve tenant integrity, for example by requiring a unique `(tenant_id, id)` on the new parent and referencing that pair.

Use a logged map with `legacy_id BIGINT PRIMARY KEY` and `uuid_id UUID NOT NULL UNIQUE`. The first transaction that materializes an order generates UUIDv7 under the order guard and persists the pair. All copies and mutations look up that pair; they never compute a UUID from the integer or assign a replacement to an existing mapping. The mapping is deterministic **after it commits**, even though UUID generation is not a deterministic function of the original ID. Enforce version 7 with `CHECK (uuid_extract_version(uuid_id) IS NOT DISTINCT FROM 7)`. A collision rolls back or retries with a fresh candidate; it cannot rebind an order. The UUID timestamp represents assignment time, not the order’s original creation time. Preserve `created_at` for business ordering.

Retain mappings for deleted orders as tombstones while aliases and delayed requests are supported. A mapping alone does not make an entity live. Parent lookup still requires a live parent row.

**Proceed when** the new schema’s constraints and indexes match the manifest, every mapped relationship has a defined conversion, and no preparation DDL touches an active table incompatibly.

### 7.3 Deploy compatibility without changing authority

Keep existing routes and their agreed wire types. Bind numeric path parameters as exact signed 64-bit values; do not cast them through floating point. New contracts should encode numeric aliases as decimal strings and canonical UUIDs as UUID strings. Where an old JSON contract exposes numeric IDs beyond JavaScript’s exact range, qualify those clients and migrate their contract separately before relying on them. Introduce versioned UUID read and write handling behind the admission policy. After the flip, old identifiers resolve through the map to the UUID layout rather than reading or writing old tables. Revisit pagination and sorting as well as validation.

Roll out the shared gateway in legacy-only mode. Drain sessions on old binaries, revoke or fence their direct credentials, and route scheduled jobs through the same gateway. Pin the lock order and transaction timeout policy. Deploy one stable receipt per scoped idempotency key and one outbox record per committed business event. Cache and consumer compatibility must be in place before UUID identifiers are advertised.

**Proceed when** all traffic uses the gateway and bypass paths are closed. An old credential or job that can still issue business DML blocks the mirror.

### 7.4 Enable atomic mirroring and drain old writers

Publish a new write epoch that admits mirroring transactions. Old legacy-only transactions may finish. Both generations already hold the same order guards, so the first mirrored write on a given order sees any earlier legacy-only change to it. Do not start historical work until the last legacy-only writer has committed or rolled back. Section 11 specifies how to prove that drain without stopping new admission.

Evaluate each mirror command against the legacy layout and project its final row changes into the UUID layout in the same commit as the receipt and outbox. Preserve generated values such as creation time. Only the logical command emits business side effects; a shadow write must not fire a second business event. A write to a child whose parent has not been copied materializes the parent and mapping before writing the child; only the legacy layout answers business reads while the mirror is incomplete. A mirror constraint failure rolls back the entire command.

**Proceed when** the retired writer epoch is drained, the mirror is healthy even with copy stopped, and no effective grant bypasses it.

### 7.5 Backfill parents and children in bounded transactions

Fix durable high-water keys only after the legacy-only drain. Assign work by indexed key ranges with one owner per range. Page over existing keys, not `OFFSET` or assumed contiguous sequence numbers. Use candidates only to identify work. A copy transaction checks its active generation, tries order guards, then re-reads each source row under its acquired guard before projecting it. If the row was deleted, the worker cannot recreate it. Record busy keys for retry rather than waiting behind user traffic.

Complete the parent sweep and resolve parent retries before sweeping children. Translate each FK via its actual legacy parent; do not generate a UUID for a child reference independently. A missing required mapping or orphan is a reconciliation error. For deletes, remove or cascade the corresponding child rows and then remove the new parent in the same business transaction. Historical children that were never copied remain absent. For a permitted update of parent membership, require a separately qualified protocol that locks and rechecks both roots; otherwise membership is immutable.

Commit data, cursor and skipped keys together. Each batch holds its range record and verifies its ownership token and active generation. Reclaim a range by changing that token after the prior batch ends. Close copy admission and drain enrolled batches before validation so no stale worker can later write an old row into the UUID layout.

**Proceed when** all parent and child ranges are covered, retry sets are empty, and no worker can still copy from the legacy layout.

### 7.6 Validate the whole relation group

Compare the legacy and translated UUID layouts using the **same** read-only `REPEATABLE READ` snapshot on the primary. Check both directions for missing and extra rows, compare typed business values with NULL-aware equality, and compare each translated child’s parent to its actual legacy parent. Check that live parents have a unique UUIDv7 mapping, that deleted IDs do not resolve to live rows, and that the new constraints and indexes are valid and enforced. Counts and checksums can prioritize investigation; they are insufficient as the only completion gate.

If one snapshot would exceed the allowed vacuum or I/O budget, audit disjoint immutable key ranges in bounded transactions, taking a shared snapshot of both layouts **within each range**. Cover the entire addressable keyspace, including the open-ended tail and both anti-join directions. Record completion by range and generation. This is valid only while mirroring continuously preserves equality for every completed range and no unaudited repair or writer bypass can change it. Reset affected validation on any violation.

**Proceed when** every range passes, no errors or retries remain, and production latency, replica and disk gates are healthy. Establishing row equality is separate from approving service capacity.

### 7.7 Move reads, then writes

Canary reads from the UUID tables for a deterministic cohort while keeping the existing wire contract. Keep canonical UUID routes and event fields unexposed until write authority changes. Move all readers, including compatibility endpoints and job queries, then prove that every epoch that could read the legacy tables has drained. Only after that drain and a fresh readiness decision may the controller publish UUID write authority. New writes go to UUID tables immediately; older mirror transactions complete under the same order guards. Drain those mirror transactions before declaring stabilization. Section 11 defines the exact fence and recovery behavior.

**Proceed when** the UUID layout serves reads and writes, the retired writer epoch is drained, and the legacy route has no remaining authority.

### 7.8 Observe before retirement

Keep the former tables inaccessible to normal traffic during a defined observation period. Retain the alias map while a client uses it or the gateway needs its numeric guard identities. Retire old credentials, consumers and table dependencies before removing storage. Perform archival and destructive DDL as separate work against retired objects after confirming that no active relation or job would be affected.

**Finish when** owners confirm the service no longer uses the retired objects, recovery media contains the authoritative UUID data and receipts, and retention obligations have been met.

## 8. Data Consistency and Concurrency

The serialization key is the order’s immutable numeric identity, even after the UUID becomes canonical. An incoming UUID resolves back to that identity before acquiring a guard. A guard is an exclusive transaction-level advisory lock in a reserved key namespace. For commands touching more than one order or shared business resource, acquire the complete declared guard set in a stable order before reading mutable business state. If an operation discovers an additional required guard, roll back and replan before applying any change.

The write path uses one database transaction:

```text
BEGIN
  claim the scoped key or load its existing receipt
  reject a receipt with a different normalized command
  if a matching receipt exists, reuse its outcome
  otherwise:
    resolve immutable identities and acquire all required guards
    enroll in the current write epoch and recheck it in a fresh snapshot
    execute the command once against the admitted layout
    if mirroring, project its row changes to the UUID layout
    store the outcome and append any outbox events
COMMIT
return the outcome only after the required WAL durability
```

The receipt’s unique key serializes concurrent retries. Normalize the command under its tenant and operation scope, resolving aliases to the same logical identity where retries across API versions are supported. A rollback leaves neither the effect nor a successful receipt; a lost response after commit leaves the receipt for the retry. Retain receipts at least as long as supported client retries and delayed delivery. The outbox has stable event IDs; an external consumer still needs deduplication because delivery can repeat. A sequence gap after abort is not evidence of a missing committed write.

| Race | Resolution |
| --- | --- |
| Insert after the copy cursor has passed its key | All inserts admitted after the legacy-only drain are mirrored, including an earlier allocated ID that commits later. The cursor is not relied on to capture those changes. |
| Update after the worker selects its candidate | If the writer acquires the guard first, the worker sees the new committed version after obtaining the guard and issuing a fresh read. If the worker is first, the later writer updates both layouts. The worker never applies a payload read before acquiring the guard. |
| Parent or child deleted while copy is in flight | The worker re-reads existence under the same guard. An absent row is not inserted; mirroring removes any already materialized row. At commit, neither the old nor new enforced FK can leave an orphan. |
| Child write before its historical copy | The writer brings over the required parent under the guard, resolves its fixed UUID, then writes the correctly linked child. A later child copy sees current source state and makes no duplicate. |
| Worker loses the commit result | Reopen the durable range checkpoint. A committed batch includes its data and progress; an uncommitted batch includes neither. Retried candidates use the same live re-read and immutable mapping. |

After each historical key is materialized under its guard, atomic mirroring preserves its equality, including the child’s translated parent. New rows start in both layouts. This is why a complete audit remains valid between its snapshot and cutover while mirroring is active and no writer bypasses it.

## 9. PostgreSQL Locking Strategy

| Operation | PostgreSQL behavior and design implication |
| --- | --- |
| Read and write DML | Plain reads normally take `ACCESS SHARE`; insert, update and delete take `ROW EXCLUSIVE` on their target plus applicable tuple and FK locks. Those relation modes allow concurrent ordinary DML. Per-order guards can delay a hot order without locking unrelated orders. |
| Key DDL or table rename | A rename or primary-key replacement can take `ACCESS EXCLUSIVE`. Even a change that only edits metadata can block DML or queue behind an older reader and block new traffic. A data type conversion can additionally rewrite the heap and index data. Neither path is required on an active table in this proposal. |
| `CREATE INDEX CONCURRENTLY` | It permits ordinary reads and writes and uses `SHARE UPDATE EXCLUSIVE` rather than the write-blocking lock of a regular index build. Multiple scans and waits on transactions or old snapshots still consume resources. A failed build can leave an invalid index. A unique index built this way does not eliminate the lock needed by a later `ALTER TABLE ... ADD PRIMARY KEY USING INDEX`. The new indexes here are created on empty, unserved tables. |
| Foreign keys | Adding an FK with `ALTER TABLE` takes `SHARE ROW EXCLUSIVE` on referencing and referenced tables, even with `NOT VALID`. The latter skips checking existing data at creation; it still enforces new writes. Later validation uses `SHARE UPDATE EXCLUSIVE` on the referencing table and `ROW SHARE` on the referenced table. Building the new constraints between new tables avoids imposing the initial FK lock on active tables. |
| Migration coordination | Advisory locks protect an order, a copy generation or an admission epoch. The controller probes retired epochs with nonblocking exclusive lock attempts. Publishing an epoch changes a control row, not a live relation definition. An application request does not take a write lock on that control row. |

Audit lock modes against the deployed PostgreSQL version and all FK edges before execution. Use bounded `lock_timeout` and `statement_timeout` for migration sessions, small batches, and nonblocking guard acquisition for background work. Retry from durable state with backoff; do not repeatedly queue incompatible DDL on a live relation. Monitor granted and waiting locks, old transactions and snapshot age. A long transaction may delay an epoch drain; it prevents the next phase until resolved, without forcing new writers into that retired epoch.

## 10. Failure Handling and Recovery

| Failure | Detect | Safe action and resume condition |
| --- | --- | --- |
| Backfill process or controller crashes | Worker lease expires or a durable cursor stops advancing. | Read the current generation, phase and checkpoint from the primary. Fence the expired range token before reclaiming it. Resume from the last committed batch if mirroring never stopped. |
| Application crashes or loses its commit response | Client observes a disconnect, timeout or unknown outcome. | Retry the same normalized command and key against the current writer. An uncommitted transaction rolls back; a committed one yields its receipt. Do not guess success or submit under a new key. |
| Database restart or promotion | Primary identity changes, a connection resets or the backend recovers WAL. | Re-establish a single primary and read its committed migration state. Resume only after verifying durability and authority. Never promote a copy known to be behind acknowledged WAL merely to continue migration. Reacquire advisory guards; they are runtime locks, not the durable state. |
| Constraint failure, deadlock or lock timeout | A transaction aborts, deadlock telemetry rises, or changes fail schema checks. | Roll back both layouts and the receipt. Retry transient contention within the normal request budget. A semantic mismatch blocks validation and cutover: pause bulk work, inspect the affected keys, and repair under the same guards or abort before UUID authority. |
| Duplicate or stale work | Duplicate request key, repeated range claim, unexpected projection or key ownership. | The selected design has no background event apply path for live writes. Receipts prevent command repeats and the guard plus fresh re-read defeats stale backfill. Treat a bypass or missed relationship as an integrity incident, not a row to skip. |
| Disk, vacuum, resource or standby pressure | Reserve forecast crosses its bound, cleanup falls behind, or foreground SLOs deteriorate. | Pause copy and validation before reserve is exhausted. Keep mirroring only if dual writes alone are safe. Before UUID authority, follow the rollback procedure if pressure persists. After it, regain capacity or repair the UUID path without reopening old writes. |
| Audit incomplete or mismatched | Coverage is incomplete, either anti-join finds rows, or a typed field or FK differs. | Keep legacy authority and withhold the read or write transition. Investigate, reconcile under guards, and revalidate affected ranges. A timeout or a matching count is not a pass. |
| Cutover interrupted | A controller disappears during drain or after sending a control update without seeing its commit. | Re-read the durable phase and epoch, including retired epochs still to drain. Before the UUID write decision, finish validation or revert reads and restore legacy-only writes. Once UUID authority committed, finish the retired mirror drain and recover forward. |
| WAL interruption or invalid slot on the conditional target design | Spool stops, retention rises, a slot is missing, or durable capture no longer covers the resume position. | When continuity is intact, reconnect, verify duplicates, and replay from the durable checkpoint. Reject unknown order or unexplained gaps. If required WAL or the unfinished baseline’s export is lost, rebuild while source authority is known. If handoff authority is uncertain, keep the source fenced until it is known. |

## 11. Cutover, Rollback and Recovery

### Admission and the synchronization boundary

Store the current generation, read policy, writer mode, monotonic epochs and unfinished drains on the primary. Each controller update checks the lease token, generation and expected state in the same transaction. A router hint is never an authority decision.

For each read or write, the database gateway reads the current epoch, tries to acquire its shared transaction-level advisory lock, then reads the policy and epoch again in a **fresh `READ COMMITTED` statement snapshot**. For a write, the affected order guards have already been acquired. If no lock was obtained or the epoch or policy changed, retry admission before doing business work. Use separate statements or a `VOLATILE` routine that takes fresh statement snapshots. A cached value or transaction-wide snapshot cannot authorize admission. Once admitted, hold the shared epoch lock through commit or rollback. A read assembles its result within the enrolled database transaction; any same-snapshot multi-table view is read as one statement.

The controller publishes a fresh epoch before draining the retired one. It checks for an exclusive transaction lock on that retired epoch without queuing a blocking request. Success proves all previously admitted holders have finished. A late session that observed the old epoch before publication may still obtain its lock, but its fresh recheck prevents it from using the old route. The new epoch accepts work throughout. Order, read epoch, write epoch and copy locks use distinct namespaces where appropriate.

| Transition | New work | Completion condition |
| --- | --- | --- |
| Legacy writers to mirror | New writes mirror; older legacy-only writers finish under their existing order guards. | Legacy-only write epoch drained before capturing history bounds. |
| Canary, then all reads to UUID | Writes still mirror; authorized canary reads use UUID storage while other reads use legacy. | All readers use the UUID layout, and every retired read epoch that could serve legacy has drained. Before the canary, route affected reads to the primary and drain any already running replica reads. Budget that primary load. Restore replica reads only once they can enforce the cutover and required visibility. Invalidate or version caches that could bypass the new route. |
| Mirror to UUID writer | UUID-only writes can start as soon as the decision commits. Older mirror transactions may still write both representations, never legacy alone. | An old mirror transaction already holds every guard it needs. A new UUID-only writer cannot overtake it on the same order or dependency. The last mirror epoch drains before marking the migration stable. |

The synchronization boundary is therefore the completed parity audit, preserved by every later mirrored commit, followed by the durable UUID write decision and the per-order ordering across it. There is no period when two independent writer destinations accept changes. The remaining mirror commits reach the UUID layout too, and no reader starts on the legacy layout once UUID-only changes can commit.

### Safe rollback versus forward recovery

**Before UUID write authority:** stop copy and drain its workers. If reads had moved, first publish legacy reads and drain all retired UUID-reading epochs while mirroring still maintains equality. Then publish legacy-only writes and drain the mirror epoch. The legacy tables and shared receipts include all successful commands. Mark that migration generation abandoned. Resuming its old cursor after a legacy-only interval would miss updates behind the cursor; re-establish coverage under a fresh generation.

**After the authority decision commits:** assume a UUID-only write may already have succeeded. Routing a legacy endpoint through the UUID layout is safe; pointing it back at the old tables is not. Complete the mirror drain, restore service on the UUID layout and reconcile there. Any return to the old representation would require a separately designed reverse migration that captures and reconciles all UUID-era writes and proves another authority transfer. An old backup or the retained tables cannot supply that guarantee. Retire them only after the observation, dependency and retention gates.

## 12. Monitoring and Operational Safety

| Signal | What it tells the operator |
| --- | --- |
| Application | Request rate, p95/p99 read and write latency, timeout/error rates and commit outcomes by route. Compare to production objectives and comparable load, including periods of elevated demand. |
| Database and locks | CPU quota utilization and throttling, memory pressure, I/O queue depth and latency, pool and session saturation, row/epoch waits, deadlocks and queued relation locks. Inspect transaction and snapshot age, vacuum debt and checkpoint or WAL flush latency. |
| Storage and replication | Free and projected space per data, WAL and temporary device; heap, TOAST and index growth; WAL bytes/s and archive backlog; physical standby receive, flush and replay positions. For a separate target add slot restart and confirmed positions, retained WAL, snapshot age, spool size and apply backlog. |
| Migration progress | Rows and bytes copied per healthy window, committed range coverage, estimated remaining work, busy-key age and worker heartbeat. Track audit coverage and every typed or integrity mismatch. A sparse numeric key range is not a progress percentage. |

Set warning and hard limits from service objectives, the current workload profile and the available reserve. At a soft breach, shrink the batch or reduce concurrency; if pressure persists or service load surges, finish or cancel the bounded background transaction and pause new copy and audit work. Resume only after a sustained healthy window, at a lower rate. Keep capacity for normal autovacuum and foreground requests, even at the cost of a later completion date.

Stop advancement on unavailable safety telemetry, an unknown writer, a parity failure, uncertain authority, an unexpected conflicting table lock or a forecast breach of emergency space. Escalate replica durability and WAL retention before they threaten production. Monitoring triggers a safe pause or the phase-appropriate recovery; it does not authorize silently accepting lost writes or stale data.

## 13. Capacity Planning and Performance Considerations

Use `pg_table_size` and `pg_indexes_size` by relation and `pg_stat_wal` deltas over comparable load windows. Measure value widths, churn, child fan-out, high-fan-out deletes and hot keys. Estimate the new row and index widths from the intended schema, including all dependent writes.

- **Data and indexes.** A `BIGINT` value occupies eight bytes and a `uuid` occupies sixteen before tuple and index overhead. The difference applies to changed PK and FK columns and their indexes. Model alignment, fill factor, TOAST, bloat and secondary indexes. Add both unique indexes of the alias map, the map heap and retained tombstones. UUIDv7 generally gives insert locality based on assignment time; write concurrency and old-row materialization can still cause page splits.
- **Free space by device.** Budget new heaps and indexes, metadata and retry work, transient copy and comparison space, growth and bloat in both layouts, incremental WAL retention, and an emergency reserve above current allocation. Include backup or archive staging on shared devices. Apply the calculation to each standby as well as the primary. Require `free_now - projected_additional_peak >= emergency_reserve` on each device. Standbys replay the extra writes even though they do not execute the foreground SQL.
- **WAL and replication.** Plan for the peak measured WAL generation over the longest tolerated replay or archive interruption, plus checkpoint and segment reserve. For the separate target, include slot retention from `restart_lsn` and source row versions pinned by export, as well as the target’s decoded spool and replay WAL. Do not count overlapping retained WAL segments twice. The separate target must sustain apply above the source’s change rate; approximate catch-up by backlog divided by net drain rate in comparable units.
- **CPU, memory and I/O.** Measure the existing budget first. Allocate worker connections, memory per query and advisory lock entries explicitly. Index maintenance and FK checks occur during load even when indexes were cheap to create on empty tables. Budget any additional index builds by scan, sort, write and WAL cost; avoid scheduling them alongside peak copy. Assess read canaries and exact comparisons as workloads of their own.

An estimate for elapsed copy is the sum, by table or range, of remaining rows divided by the sustained **committed** rows per second while a worker can run, adjusted for the expected duty cycle. Account separately for retries, validation and drain/observation windows. For skewed widths or fan-out, model bytes and transaction work alongside row rate. Start with one worker and a small cap on batch duration, data bytes and number of held guards. Increase parallelism only on disjoint ranges when the primary and replicas retain headroom. Lower it when guard contention, WAL, latency or pressure rises. No elapsed time for 500 million rows is defined until those inputs are collected.

## 14. Risks, Trade-offs and Limitations

- **The primary pays for mirroring on every affected commit.** Slowing copy will not fix a mirror path that already exceeds the write budget. That is a preflight requirement and a reason to abort before UUID authority. If a separate server and a bounded write hold are both acceptable, consider the conditional design.
- **Uncontrolled writers or dependencies can invalidate the concurrency argument.** A privileged script, a new trigger, an FK to an unchanged hot relation, a bulk command whose read set cannot be guarded, or a consumer directly reading the old relation can make this design unsuitable. Freeze relevant DDL and drift in grants or schema. Resolve the unsupported cases before activation.
- **Auditing costs resources and cannot compensate for bad inputs.** Wide rows and long snapshots can delay vacuum or starve reads; throttle the exact audit and use bounded ranges when needed. An insufficient service or durability budget cannot be replaced by a successful row comparison.
- **Aliases and retirement extend the lifecycle.** UUIDv7 does not preserve old ordering or authorization semantics by itself. Keeping compatibility has ongoing storage, API and operating costs. Retiring the old relation requires dependency clearance; preserving its exact OID while forbidding blocking PK DDL requires a different contract.

Final approval requires the actual data and FK manifest, caller and writer inventory, measured server and replica budgets, traffic and transaction shape, acknowledged-write durability policy, and signed service objectives and stop conditions. If neither architecture fits the requirements after that review, add capacity or change the service contract before proceeding.

## 15. Production Execution Plan

| Milestone | Owner and action | Go / no-go |
| --- | --- | --- |
| Discovery | Database owner and service owners complete the catalog, route and writer inventories. | Every dependency belongs to an owner and migration group; unknown writers and unsupported FKs block. |
| Preparation | Database reliability owner reviews the lock plan, capacity model, durability configuration and recoverability of the authoritative data. | Enough primary and standby reserve for both layouts and emergency recovery. Roles, constraints and controller permissions match the manifest. |
| Compatibility release | Application owners roll out the gateway, legacy alias support, request receipts, routing and consumer changes. | Older binaries and direct credentials cannot bypass the gateway. Both ID contracts preserve entity identity. |
| Mirror activation | Migration operator publishes the mirror epoch, watches foreground and replica health, and drains the legacy-only epoch. | Mirror-only resource usage fits the budget; no new copy while the retired epoch is still live. |
| Copy and validation | Migration operator runs bounded background batches; database owner signs off exact coverage and constraints. | All retry keys resolved, workers drained and parity complete. Any uncertainty stops progress. |
| Read canary and cutover | Service owner enables canary reads, then all reads. The named cutover owner verifies retired read epochs and commits the write decision. | Withhold the UUID writer epoch if the canary, drain or health gate fails. After the decision, recover forward. |
| Observation | On-call operators track UUID traffic, receipts, error rate, replicas, remaining consumers and old-route access. | Normal service objectives hold with no stale path. Keep repair capability on the UUID representation. |
| Retirement | Data and database owners approve retention and remove unused legacy storage and privileges. | No active dependencies, authoritative UUID data recoverable, legacy consumers closed or served by retained aliases. Schedule retired-object DDL separately. |

Designate an on-call operator who can pause immediately and a cutover owner who resolves ambiguous states from the primary. Before execution, walk through a lost client response, worker restart, controller interruption on each side of the write decision, and promotion eligibility with the relevant owners. The written handoff should name the state to inspect and the permitted action for each case.

## 16. Conclusion

Shadow tables are the primary choice because one PostgreSQL commit can preserve both representations while traffic continues, and the database can move authority without a write hold or blocking DDL on the serving tables. A stable identity map, guarded current-row backfill, exact parity, and ordered admission changes make the correctness argument. The migration should proceed only once writer coverage, real capacity, durability and the recovery plan satisfy the production gates.
