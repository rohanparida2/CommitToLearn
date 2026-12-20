# Chapter 10: Transactions & Concurrency Control

## What exactly is a transaction?
A transaction is a **small, complete job** that the database treats as one package. Think of sending a registered parcel: the courier either delivers the whole parcel or brings it back; never just part of it.

Example: when a teacher presses **"Publish Result"**, the system must:
1. **Insert** the new grade for every subject.
2. **Re-calculate** each student's CGPA.
3. **Set** a flag that says "Result Published = YES".

These three steps **belong together**. If power fails after step 1, steps 2 and 3 never run, so the grade and CGPA would clash. The database therefore cancels step 1 as well, leaving everything exactly as it was.

## ACID - four promises a transaction must keep (important)

| Property | Original Definition | Enhanced Definition | Example Scenario |
|---|---|---|---|
| Atomicity | All-or-nothing execution | Entire transaction succeeds or fails as a unit, including: system crashes, constraint violations, deadlocks | Power fails during fee payment: neither account is updated; log shows attempted transaction |
| Consistency | Maintains database rules | Ensures all constraints (PK, FK, CHECK) are valid before and after, even if multiple transactions run concurrently or system fails mid-transaction | Student transfer between departments: department quotas preserved; no student exists without a department |
| Isolation | Transactions don't interfere | Provides isolation levels (Read Uncommitted -> Serializable) with precise anomaly prevention | Two teachers grading same paper: Serializable = one waits; Read Committed = may see intermediate state |
| Durability | Survives crashes | Committed changes persist via write-ahead logging (WAL), synchronous replication, checksum verification | Server crash after grade submission: grades recoverable from WAL; no "lost" submissions |

**PROS of ACID**
- **Keeps data correct** - no phantom marks or wrong balances.
- **Survives crashes** - quick recovery up to last commit.
- **Supports safe concurrency** - allows multiple users to execute transactions simultaneously without conflict.

**CONS of ACID**
- **Extra overhead** - logging + locking can slow heavy traffic.
- **Complex to build** - code and storage engine get bigger.
- **Scalability limits** - strict ACID across many servers is tough; needs fancy tech (e.g. distributed consensus).

## Life-cycle of a transaction
- **ACTIVE** - SQL statements are running.
- **PARTIALLY COMMITTED** - last statement finished; DB is flushing log records.
- **COMMITTED** - success message sent to user; job is permanent.
- **FAILED -> ABORTED** - an error happened; DB UNDOs every change (roll back) and returns to the original state.
- Finally the transaction reaches the **TERMINATED** state.

Flow: Active -> (R/W operations) -> Partially Committed -> (permanent store) -> Committed -> Terminated.
On failure: Active/Partially Committed -> Failed -> (Roll back) -> Aborted -> Terminated.

## Different ways to schedule transactions

### Serial schedule
Run Transaction 1 completely, then Transaction 2.
- **Benefit:** always safe.
- **Risk:** increased response time for users due to sequential execution.

### Interleaved (parallel) schedule
Mix the steps: T1-step, T2-step, T1-step, and so on.
- **Benefit:** better CPU use, faster for many users.
- **Risk:** need rules so results still look like some serial order.

### Serializable schedules - safe interleaving
**Goal:** ensure that even with interleaving, the final result is equivalent to some serial execution.

| Flavour | Test | Example |
|---|---|---|
| Conflict-serializable | Build a "who-uses-same-data" graph; if no cycle -> good | T1 writes CGPA, T2 later reads the same CGPA. Edges show T1 -> T2; if graph has no loop, schedule is safe |
| View-serializable | Same final **values** and same "first-read" data as a serial run. Superset of conflict-serializable | Even if ops don't commute, as long as marks and attendance end up identical to some serial run, it passes. Blind writes (write without read) can be OK here |

### Recoverability Ladder - Transaction Commit Permissions
- **Recoverable schedule**
  If T2 has read data written by T1, T2 can commit **only after** T1 commits. Prevents inconsistencies such as a transaction depending on data that was later rolled back.
- **Cascading (may trigger chain aborts)**
  Reading uncommitted data is allowed. If T1 aborts, every T2, T3 that touches T1's dirty writes must also abort -> domino effect.
- **Cascadeless (ACA)**
  A transaction is allowed to **read only committed data**. Zero domino problem, but still lets another transaction **write** over uncommitted data.
- **Strict schedule (gold standard)**
  No one may read or write a value changed by T1 until T1 has committed or aborted. Guarantees both no dirty reads and no dirty writes; most real systems get this via **Strict Two-Phase Locking (S2PL)**.
- **Non-recoverable schedule - why you should avoid it**
  T2 reads T1's uncommitted value and then commits before T1. If T1 aborts later, the database is stuck with bad data from T2; no clean rollback path. Exam keyword: **"dirty commit."**

> "Serializable decides order, Recoverability decides commit timing, Strict says 'hands off my data till I'm done.'"

## Isolation levels (from weakest to strongest)

| Level | Implementation | Lock Scope | Anomalies Prevented |
|---|---|---|---|
| Read Uncommitted | No read locks | Row-level | None |
| Read Committed | S-locks on reads | Row-level | Dirty reads |
| Repeatable Read | S-locks held | Row + index | + Non-repeatable reads |
| Serializable | Range locks | Predicate | + Phantoms |

Example:
```sql
-- Set per-transaction isolation
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
UPDATE grades SET score = 85 WHERE student_id = 101; COMMIT;
```
Stronger isolation = more safety but extra locking and slower writes.

### Picking the right isolation level

| Isolation choice | Why to choose | Example |
|---|---|---|
| Higher level (e.g. Serializable) | Data always stays correct, but more waiting because locks are held longer | Only one student is served at a time to avoid data conflicts, though this slows down processing |
| Lower level (e.g. Read Committed) | Everyone works faster, but you might hit small inconsistencies | Canteen opens two counters. Food comes quicker, yet occasionally the same samosa is billed to two people before staff notices |

**Advantages of Isolation**
- **More classmates can work together:** fewer "table occupied" moments in the DB library.
- **Choose your consistency:** critical apps get stricter rules; casual ones get speed.
- **Fewer weird errors:** helps avoid dirty/non-repeatable/phantom reads.
- **Flexible tuning:** you can set the level per transaction if your DBMS allows.

**Disadvantages of Isolation**
- **Extra overhead:** DB spends CPU time checking locks/versions.
- **Lower concurrency at high levels:** Serializable may line students up single-file.
- **Not universal:** some cloud DBs skip Repeatable Read, so your code becomes less portable.
- **Mental load:** developers must manage isolation levels per module carefully; otherwise inconsistencies may occur.

## Isolation Problems

| Phenomenon | What happens in the DB | Hostel twist |
|---|---|---|
| Dirty read | T1 changes fees but hasn't committed -> T2 reads it. If T1 rolls back, T2 sees fake data | Senior updates Mess Bill = ₹0 (just testing). You peek before he presses Undo. You think you owe nothing and leave |
| Non-repeatable read | T1 reads a row twice, but T2 commits an update between the two reads -> value differs | You check the room-allocation list at 10 AM (shows Room 101). After lunch the warden swaps you to Room 202. At 2 PM you re-check; list now says 202 |
| Phantom read | T1 runs a SELECT with condition grade > 8. Meanwhile T2 inserts a new qualifying row and commits. T1 reruns the query and sees an extra row | You list "all students with 85%+ attendance" to plan a class trip. While booking the bus, two friends clear attendance backlogs and now also appear on the list when you refresh |

## Serializability
Serializability ensures the results of executing multiple transactions concurrently are the same as if they were executed one after the other, in some order. It helps achieve a consistent database state, even when transactions overlap in time.

### Conflict-serializability quick test
- Draw a node for each transaction (T1, T2, ...).
- Draw an arrow Ti -> Tj when Ti writes a row and Tj later reads or writes the same row.
- **If the graph has no loops**, the schedule is safe.

Example: T1 writes Ananya's grade. T2 later reads that grade. If the graph has an arrow from T1 to T2 and no path from T2 back to T1, there is no loop, so the schedule is safe.

## Why do we need concurrency control?
On result-day hundreds of teachers, students, and placement staff hit the database together. Without control they could:
- read half-processed/updated data,
- overwrite each other's changes, or
- cause indefinite blocking or deadlocks.

Concurrency-control rules keep everyone safe and keep the system quick.

**Real-world applications**
- **Banking Systems:** guarantees accurate transaction processing (deposits/withdrawals) even with simultaneous user access.
- **E-commerce Platforms:** prevents double bookings or inventory errors during concurrent purchases.
- **Social media:** maintains data consistency when users interact with content simultaneously.
- **Online Reservations:** ensures accurate availability and prevents overbooking despite multiple simultaneous reservation attempts.

## Popular techniques to control concurrency (important)

### Locking
- **Shared (S) lock** - multiple users can read, but no one can write.
- **Exclusive (X) lock** - only one transaction can both read and write; others are blocked.

### Two-Phase Locking (2PL)
- **Growing phase** - a transaction grabs all locks it needs.
- **Shrinking phase** - it releases locks; it cannot take new ones.
- Following this rule guarantees serializability (strict 2PL: no lock is released until commit/abort).

Example: Teacher (T1) takes an **X-lock** on row (roll = 22104567, CS101) to change the grade. Placement office (T2) asks for an **S-lock** on the same row to show the grade on screen. T2 waits until T1 commits, then reads the final, correct mark.

### Timestamp ordering
Every transaction gets the current timestamp when it starts. If two transactions fight for the same row, the older timestamp wins; the newer one waits or rolls back. Works well when the system does many reads and few writes, e.g. when students keep refreshing **RESULT_FLAT** while teachers rarely update grades.

### Optimistic control
Assume clashes are rare. Transactions read without locks; at commit, the DB checks for conflicts. If a clash is found, one transaction rolls back and restarts. Suitable for read-heavy workloads like statistical reports, where data changes are infrequent.

## Recovery management - fixing crashes
Getting a database back to normal after something goes wrong. It ensures information stays correct and accessible, even after computer crashes, software glitches, or human errors.
- **Keeps data safe:** prevents losing or corrupting important information.
- **Stops disruptions:** minimizes downtime so things get back to normal quickly.
- **Ensures operations continue:** helps college systems like admission or exam results run smoothly again after a problem.

### Types of Database Failures
- **Transaction Failure:** a specific transaction cannot complete due to logical errors or constraint violations.
- **System Failure:** the whole system crashes.
- **Media Failure:** physical damage to storage.
- **Natural Disasters:** major events causing widespread damage.

### Techniques for Database Recovery
- **Backup and Restore:** taking regular copies of the database.
  Example: the IT department takes daily backups of attendance records; if the live system crashes, they load yesterday's data.
- **Log-Based Recovery:** maintaining a detailed log of all operations.
  Example: the fee payment portal logs every payment; if the system fails mid-transaction, the log helps either complete the payment fully or cancel it entirely, so no payment is duplicated or lost.
- **Shadow Paging:** maintaining a backup version while changes are made.
  Example: when you update profile details, a "shadow" copy of your old profile exists until the new one is perfectly saved; if something goes wrong, the old consistent state is retained.
- **Checkpointing:** taking snapshots at specific times.
  Example: the course registration system saves its state every 15 minutes; if it crashes, it only reprocesses registrations from the last 15 minutes, not the whole day.
- **Rollback and Rollforward:** undoing uncommitted transactions (rollback) and reapplying committed operations from logs (rollforward).
  Example: if your scholarship application fails midway, a rollback cancels any partial updates; once fixed, a rollforward can apply all successful application data to the system.

### Best Practices for Database Recovery
- **Regular Backups:** back up data frequently (e.g. daily attendance records).
- **Off-Site Backups:** store copies in different locations (e.g. admission data on a cloud server outside the campus).
- **Test Recovery:** regularly practice restoring data to ensure it works.
- **Automate Processes:** automate recovery procedures with dedicated tools to reduce human intervention and errors.

### Additional isolation techniques supported by many DBMSs
- Snapshot Isolation
- MVCC (Multi-Version Concurrency Control)