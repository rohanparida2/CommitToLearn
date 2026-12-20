# Chapter 12: Indexing, SQL Optimisation, Sharding

## Need for optimising SQL queries
Slow queries make the whole site feel "laggy". Good optimisation means pages open faster, less load on the server, and smaller cloud bills.

## Practical techniques to speed up SQL

| Tip | One-line idea | Example |
|---|---|---|
| Select only needed columns | Avoid SELECT * | The merit-list page needs rollNo, name, CGPA; it does **not** need mobile numbers |
| Filter early, join later | Put the WHERE clause **before** big joins | First filter to 'students in CSE 2023 batch', then join with placements table |
| Use indexes in predicates | Put indexed columns inside WHERE or JOIN ON | WHERE rollNo = 22104567 uses PK index; WHERE LOWER(name) cannot |
| Avoid functions on indexed columns | Functions hide the index | WHERE name = 'Ananya' is fast; WHERE UPPER(name) = 'ANANYA' forces a full scan |
| Take advantage of LIMIT / TOP | Fetch only what the UI shows | The leaderboard shows top-10 CGPAs: ORDER BY cgpa DESC LIMIT 10 |
| Examine the execution plan | Let the DB tell you the slow step (EXPLAIN) | If EXPLAIN shows "Seq Scan", think about adding or fixing an index |

## Indexing - what and why? (important)
An **index** is a tiny, sorted copy of one or more columns. The database can **jump straight to the row** instead of scanning the whole table, just like a textbook index jumps straight to page numbers.

## Index types (important)

| Index type | Short idea | Example |
|---|---|---|
| Primary (clustered) | Sorts the table itself by the primary-key column | STUDENT table physically stored by rollNo |
| Secondary (non-clustered) | Separate index file points back to rows. Table order stays unchanged | Index on mobileNo so admin can find a student by phone |
| Clustering index | Determines the physical order of data in the table (usually the primary key) | STUDENT table stored in rollNo order. Non-clustered (secondary) indexes point to rows without altering table order |

## How B-trees and B+-trees store an index
- **B-tree:** keys in internal nodes guide searches; leaves contain keys and row pointers.
- **B+-tree (used by most DBMSs):** all keys are copied to leaves, and leaves are linked for range scans. Leaves are linked left-to-right, so range scans (e.g. CGPA BETWEEN 8 AND 9, inclusive) are very fast.

Think of it like a library index: internal nodes act as guides, pointing to the exact drawer (leaf node) containing the record.

```
   B-tree:                 B+-tree:
   [Internal]              [Internal]
   /    |    \             /    |    \
[Leaf][Leaf][Leaf]     [Leaf]->[Leaf]->[Leaf]   (linked)
```

## Scaling a database server (important)

### Vertical scaling (scale-up)
Upgrade a single machine by adding more RAM, faster SSDs, and additional CPUs.
Example: upgrading the library's PC with extra RAM sticks.

### Horizontal scaling (scale-out)
Add more machines; split or copy data across them.
Example: deploying three help desks instead of one during peak fee payment periods.

## Sharding (important)
**Sharding** divides a large database into smaller, independent pieces called **shards**, each hosted separately. This boosts **performance, scalability, and availability**.

Example: a university chain keeps **Delhi campus records** on Server-A and **Mumbai campus** on Server-B. Student look-ups stay local; only a cross-campus query touches both servers.

### Key Components
- **Shards:** independent partitions of data (e.g. each department maintains its own student records).
- **Shard Key:** a column that determines where data goes (e.g. student's Branch determines their department's database).
- **Shared-Nothing Architecture:** each shard operates independently.

### Sharding Methods
- **Range-Based Sharding:** divides data by value ranges.
  Example: Student Roll No. 1-1000 -> Shard 1.
  **Pros:** simple. **Cons:** can lead to uneven data.
- **Hashed Sharding:** uses a formula on the shard key for even distribution.
  Example: a hash function applied to the Admission ID determines the target server.
  **Pros:** even data spread. **Cons:** requires rehashing (and data movement) when adding/removing shards, though consistent hashing minimizes this impact.
- **Directory Sharding:** uses a lookup table to map keys to shards.
  Example: Course ID maps to a specific department server.
  **Pros:** flexible. **Cons:** may fail if the lookup table contains incorrect or outdated mappings.
- **Geo Sharding:** partitions data by location.
  Example: Delhi Campus students -> Delhi Server for low-latency access, with failover to Mumbai if needed.
  **Pros:** faster access by routing users to geographically closer servers, but may result in uneven data distribution if user density varies by location.

### Optimizing Sharding
- **Cardinality:** more unique shard key values allow more shards.
- **Frequency:** avoid popular shard keys to prevent overloaded shards ("hotspots").
- **Monotonic Change:** avoid monotonic keys (e.g. sequential timestamps) as they can lead to unbalanced shard distribution and write hotspots.

**Poor Sharding Example:** sharding student feedback by "courses completed" (e.g. 11+ courses -> Shard C) can overload Shard C as students progress.

Sharding is powerful for large datasets. Choosing an appropriate shard key is crucial to ensure performance and balanced data distribution.

## RBAC - Role-Based Access Control (important)
- **Define roles:** Student, Faculty, Admin.
- **Attach permissions** to roles, not to individual users:
  - Student -> SELECT marks, pay fees.
  - Faculty -> INSERT / UPDATE marks for their courses.
  - Admin -> full rights.
- **Assign users** to roles: Roll No. 22104567 inherits "Student" rights on first login.

This keeps security rules simple and easy to manage.

## Encryption - keeping data secret

| Layer | What is protected? | Example |
|---|---|---|
| At rest | Files on disk are scrambled | A stolen hard disk cannot reveal student Aadhaar numbers |
| In transit | Data is encrypted during network travel | Student portal uses **HTTPS**, so Wi-Fi snoopers cannot read passwords |
| Column-level | Encryption is applied only to sensitive columns, such as bank account numbers or Aadhaar | The bank Account No column is stored with AES encryption; queries must decrypt when needed |

## Data masking - hiding real values in non-prod copies
**Data masking (or obfuscation)** hides sensitive original data by replacing it with modified, non-sensitive content. It keeps the data format, making it safe for use in testing, development, or training without risking privacy.

### Key Techniques
- **Static Data Masking (SDM):** modifies data permanently in a copy of the database.
  Example: the IT department masks student names and mobile numbers when creating a test database for a new admissions portal.
- **Dynamic Data Masking (DDM):** masks data on-the-fly as it's accessed, without changing the original data.
  Example: a helpdesk representative sees only the last four digits of a **student's bank account number** when accessing fee payment records.
- **Deterministic Data Masking:** replaces the same original value with the same masked value every time.
  Example: "rollno123@college.edu" is always masked as "masked.student1@college.edu" across all test systems.
- **Non-Deterministic Data Masking:** replaces the same original value with a different masked value each time.
  Example: a student's **parent's contact number** might be masked differently each time it's pulled for internal reports, making it harder to link.
  Note: avoid non-deterministic masking for columns referenced in foreign keys to maintain relational integrity.
- **Format-Preserving Masking:** masks data while keeping its original format.
  Example: a student's university ID (e.g. AB1234567) is masked in a way that retains the two-letter prefix and the seven-digit format.
- **Shuffling:** rearranges existing data within a column.
  Example: student **exam scores** are shuffled across different students in a research dataset, making scores realistic but delinked from individuals.
- **Redaction:** irreversibly removes or blacks out sensitive information from view, unlike masking which keeps structure.
  Example: a **student's medical history** is completely blacked out before a general academic advisor views their file.
- **Nulling Out:** replaces sensitive data with SQL NULL values.
  Example: for a student satisfaction survey, names and addresses are replaced with NULL before sharing the data with external analysts.

Data masking is vital for **protecting sensitive information**. With these techniques, colleges can ensure data usability in non-production environments while maintaining **privacy and security**.

## Speed and Safety Checklist

| Goal | Tool you reach for |
|---|---|
| Fast SELECT by primary key | **B+-tree primary index** |
| Fast range of CGPAs | Secondary B+-tree on CGPA |
| High read traffic at result time | Denormalized **RESULT_FLAT** view + indexes |
| Sudden user surge | Add a second read-only replica (**Horizontal Scaling**) |
| Different campuses | **Shard** on campusID |
| Protect sensitive data | RBAC roles + column encryption + masking in test dumps |
| High write throughput | Partitioning + batch inserts |