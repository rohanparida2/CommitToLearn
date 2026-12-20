# Chapter 9: Denormalisation (important)

## What is Denormalisation?
Denormalisation intentionally introduces controlled redundancy by:
1. Combining normalized tables vertically (fewer tables)
2. Adding derived columns horizontally (pre-computed values)
3. Creating materialized views (persisted query results)

It always maintains a normalized source of truth. You accept some data repetition so that common queries avoid expensive joins.

## When and Why do we Denormalise? (important)

### Heavy read, light write
Example: the placement-cell dashboard shows current CGPA for every student frequently, but updates only once per semester.
Denormalisation helps by avoiding joins between **STUDENT and RESULT** tables at every page load.

### Aggregates needed repeatedly
Example: the canteen system prints a monthly mess bill by aggregating daily swipe data; totals are reused the whole month.
Denormalisation helps by pre-storing the total, which saves 30 x daily calculations.

### Star schema for reports
Example: the annual NAAC report fetches student, course, and programme data in one query.
Denormalisation helps by allowing simpler, faster analytics queries.

Common motives: **speed**, **simplified code**, **analytics convenience**, or **working around** slow networks.

## Trade-offs: Performance vs Redundancy

```
More speed (Denormalized) <----- balance point -----> Cleaner data (Fully Normalised)
```

| Metric | Normalized | Denormalized | Impact |
|---|---|---|---|
| Read Performance | 100ms per join | 10ms flat | 10x faster |
| Write Performance | 5ms | 20ms (plus sync) | 4x slower |
| Storage | 100GB | 150-300GB | +50-200% |
| Consistency | Immediate | Eventual (batch) | Staleness risk |

### Pros of Denormalization
- Fewer joins -> faster SELECTs.
- Simpler queries for BI dashboards.
- Lower CPU cost on overloaded DB servers.

### Cons
- Repeated data eats storage.
- Extra columns can go stale (update anomalies).
- More triggers or batch jobs are needed to keep copies in sync.

**Rule of thumb:** denormalise **only** after measuring that joins are your real bottleneck, not before.

## Example: From BCNF to a Denormalised "Result View"
Recall the BCNF design from the previous chapter:

| Table | Key Columns |
|---|---|
| STUDENT | Roll No PK |
| COURSE | Course Code PK |
| INSTRUCTOR | Instructor ID PK |
| RESULT | Roll No + Course Code PK |

Daily requirement: the exam branch must list **rollNo, name, programme, courseName, credits, instructorName, grade** for 5,000 students every hour during result season.

### 4.1 Pain Point
The report currently joins **STUDENT x RESULT x COURSE x INSTRUCTOR**. If, say, 20 ms per row x 5,000 = 100 s.

### 4.2 Denormalised Schema
Create a new table **RESULT_FLAT**, refreshed nightly:

| Roll No | Student Name | programme | Course Code | Course Name | credits | Instructor Name | grade |
|---|---|---|---|---|---|---|---|
| 22104567 | Ananya Sharma | BTech CSE | CS101 | Intro to CS | 4 | Dr Rao | 8.5 |
| ... | ... | ... | ... | ... | ... | ... | ... |

**Redundant fields:** studentName, programme, courseName, credits, instructorName
**Result:** the hourly report now runs as a single-table scan.

### Another Mini Example: Pre-computed Mess Balance

**Normalised set**
- SWIPE (student ID, date, amount) - thousands of rows per month
- STUDENT (student ID, name, programme)

**Denormalized helper table:**
- MESS_BALANCE (student ID PK, month, total amount)

**Result:** the kiosk app reads MESS_BALANCE efficiently instead of summing every swipe in real time.

## Guidelines for Safe Denormalisation
- **Measure first** - use EXPLAIN, look at actual query times.
- **Target hot paths** only - keep the rest normalised.
- **Automate refresh** - triggers, materialised views, or nightly data syncs to keep copies fresh.
- **Document** - note which fields are duplicated and who owns the "truth".
- **Rollback plan** - ensure you can revert if storage or update costs become excessive.