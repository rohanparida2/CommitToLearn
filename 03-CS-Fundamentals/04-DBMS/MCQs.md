# Chapter 14: MCQs & Answer Key

1. Which benefit of a DBMS is illustrated when a fee clerk can view only the fee status, whereas the principal can also view marks?
   A. Growth (Scalability)
   B. Security
   C. Speed (Indexing)
   D. No Extra Copies

2. Flipkart stores every customer's shopping cart in a key-value database primarily because key-value systems offer what advantage?
   A. Table-level referential integrity
   B. Ultra-fast look-ups via a simple key-value structure
   C. Built-in ACID transactions for complex joins
   D. Time-series data for analytics

3. The library's subject-based shelf organization mirrors how DBMS ______ accelerate searches by maintaining sorted references to data locations.
   A. Full-table scans
   B. Clustered indexes (physically reorder data)
   C. Non-clustered indexes (separate sorted references)
   D. Transaction logs

4. In a three-tier DBMS architecture, which component issues SQL queries to the database server?
   A. Mobile client app
   B. Application (middle) server
   C. Web browser's JavaScript runtime
   D. Load balancer

5. A personal inventory system built entirely in Microsoft Access on a single laptop exemplifies which architectural style?
   A. Two-tier
   B. Three-tier
   C. One-tier
   D. Distributed

6. According to the CAP-theorem examples, UPI wallet payments favor which two guarantees during a network partition?
   A. Availability + Consistency
   B. Consistency + Partition Tolerance
   C. Availability + Partition Tolerance
   D. Durability + Consistency

7. The hostel-warden portal, which displays only Roll No., Name, and Hostel Fee Status, operates at what level of abstraction?
   A. Physical level
   B. Logical level
   C. View level
   D. File-system level

8. Which scenario best illustrates physical data independence?
   A. Splitting an Address column into Street, City, and Pin Code without updating the application code
   B. Moving attendance files from HDDs to faster SSDs and adding a B-tree index, with no change to SQL queries
   C. Creating a new Faculty table linked to Students by Roll No.
   D. Granting the examination branch access to marks via an additional view

9. Altering the logical schema (e.g. breaking address into three columns) without rewriting other modules demonstrates:
   A. Physical independence
   B. Logical independence
   C. No independence
   D. View-level caching

10. Which data model organises records strictly in a top-down parent-child tree where each child has exactly one parent?
    A. Object-Oriented Model
    B. Hierarchical Model
    C. Network Model
    D. Entity-Relationship Model

11. A student belonging to several clubs, with each club linked back to many students, illustrates the need for a specific data model.
    A. Relational
    B. Hierarchical
    C. Network
    D. Time-Series

12. During conceptual design, engineers draw entities like Student and Course connected by ENROLLED_IN. Which data model is being used?
    A. Entity-Relationship (ER)
    B. Object-Oriented
    C. Relational
    D. Key-Value

13. A weak entity in an ER model MUST have:
    A. A many-to-many relationship
    B. Total participation in its identifying relationship
    C. Double-lined relationship diamond
    D. Both B and C

14. A relationship where one A relates to many B's, and each B to exactly one A is classified as:
    A. M : N
    B. 1 : N
    C. 1 : 1
    D. M : 1

15. Treating a relationship set and its participating entities as one higher-level unit so it can participate in another relationship is called:
    A. Specialization
    B. Generalization
    C. Aggregation
    D. Composition

16. In the relational model, a single column whose values come from one domain is called a(n):
    A. Domain
    B. Attribute
    C. Tuple
    D. Relation

17. Which statement correctly distinguishes a schema from an instance?
    A. Schema changes with every insert/delete; instance is fixed
    B. Schema is the permanent structure; instance is the current rows
    C. Schema lists current primary-key values; instance lists data types
    D. Schema enforces referential integrity; instance enforces entity integrity

18. The integrity rule that forbids NULL values in a primary-key column is called:
    A. Key Constraint
    B. Referential Integrity
    C. Entity Integrity
    D. Domain Constraint

19. A candidate key is defined as:
    A. Any unique attribute set, even with extras
    B. A minimal super key; remove one attribute, and uniqueness breaks
    C. The chosen official identifier of the table
    D. A foreign-key reference to another table

20. Which rule is mandatory for a primary-key column (or set)?
    A. Must reference another relation's key
    B. Must allow NULLs for optional rows
    C. Must be unique and not NULL
    D. Must include more than one attribute

21. Which statement is true of super keys, candidate keys, and primary keys?
    A. Every composite key is a candidate key
    B. Every candidate key is also a super key
    C. Every candidate key is minimal by definition
    D. A primary key may contain duplicates if no foreign key uses it

22. Which schema violates 2NF?
    A. STUDENT(rollNo PK, name)
    B. MARKS(rollNo PK, courseCode PK, grade, studentName)
    C. COURSE(code PK, title, credits)
    D. All comply

23. In BCNF, for every functional dependency X -> Y, X must be:
    A. A non-minimal super key
    B. A foreign key
    C. A candidate key
    D. A subset of Y

24. The ability to reconstruct the original relation without data loss after decomposition is called the _______ property.
    A. Dependency preservation
    B. Lossless (non-additive) join
    C. Partial-dependence removal
    D. Referential integrity

25. Denormalisation refers to:
    A. Splitting a wide table into smaller ones
    B. Combining normalized tables or including redundant data to reduce costly joins
    C. Encrypting data so only DBAs can view it
    D. Applying BCNF to all relations

26. Denormalisation is justified when the workload is mainly:
    A. Heavy on writes, light on reads
    B. Write-once, read-never
    C. Read-intensive with few updates
    D. CPU-bound on triggers

27. The chief drawback of denormalising a schema is:
    A. Higher risk of update anomalies due to duplicated facts
    B. Loss of primary-key enforcement
    C. Mandatory distributed transactions for every write
    D. Loss of the lossless-join property among the remaining tables

28. Durability is achieved through:
    A. Write-ahead logging (WAL)
    B. Two-phase locking
    C. Snapshot isolation
    D. All of the above

29. The isolation level that blocks dirty reads but still allows non-repeatable reads is:
    A. Read Uncommitted
    B. Read Committed
    C. Repeatable Read
    D. Serializable

30. Strict 2PL improves basic 2PL by:
    A. Releasing locks immediately after use
    B. Holding all locks until commit/abort
    C. Using timestamp ordering
    D. Eliminating the shrinking phase

31. The SQL family used to grant or revoke privileges is:
    A. DML
    B. DDL
    C. DCL
    D. TCL

32. After grouping rows, which clause filters entire groups based on aggregates?
    A. WHERE
    B. HAVING
    C. ORDER BY
    D. LIMIT

33. Which aggregate counts all rows, including those with NULLs?
    A. COUNT(column_name)
    B. COUNT(*)
    C. AVG(column_name)
    D. SUM(column_name)

34. Which index type physically orders table rows by the key itself?
    A. Secondary (non-clustered)
    B. Primary (clustered)
    C. Bitmap
    D. Hash

35. Adding more machines and partitioning data across them to handle the load is called:
    A. Vertical scaling (scale-up)
    B. Horizontal scaling (scale-out)
    C. Query parallelism
    D. Snapshot isolation

36. In RBAC, permissions are first attached to:
    A. Individual users
    B. Database triggers
    C. Roles
    D. Stored procedures

---

## ANSWER KEY

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 2 | B | 3 | C | 4 | B | 5 | C |
| 6 | B | 7 | C | 8 | B | 9 | B | 10 | B |
| 11 | C | 12 | A | 13 | D | 14 | B | 15 | C |
| 16 | B | 17 | A | 18 | C | 19 | B | 20 | C |
| 21 | B | 22 | B | 23 | C | 24 | B | 25 | B |
| 26 | C | 27 | A | 28 | A | 29 | B | 30 | B |
| 31 | C | 32 | B | 33 | B | 34 | B | 35 | B |
| 36 | C | | | | | | | | |

> Note: the printed key lists Q17 as (A), but by the PDF's own definitions option B is correct (schema = permanent structure, instance = current rows). Q21 could also arguably accept C, but the key says B.