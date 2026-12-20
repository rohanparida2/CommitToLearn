# Chapter 11: SQL Commands (important)

## SQL Command Families

| Family | Original Definition | Enhanced Definition | Key Commands Added |
|---|---|---|---|
| DDL (Data Definition) | Shape the tables | Defines/modifies database schema with transactional safety | TRUNCATE, RENAME, COMMENT |
| DML (Data Manipulation) | Add/change rows | Manipulates data with optional returning clauses | MERGE, RETURNING clause |
| DCL (Data Control) | Access control | Granular permission management | DENY (SQL Server) |
| TCL (Transaction Control) | Save/undo work | Manages transaction boundaries | SAVEPOINT, SET TRANSACTION |

## Key DML Commands

**INSERT** (insert data in a table)
```sql
INSERT INTO STUDENT (rollNo, name, programme)
VALUES (22105123, 'Nisha Verma', 'BTech ECE');
```

**UPDATE** (update data in a table)
```sql
UPDATE MARKS
SET grade = 9.1
WHERE rollNo = 22104567 AND courseCode = 'CS101';
```

**DELETE** (delete data from a table)
```sql
DELETE FROM STUDENT
WHERE rollNo = 22109999;
-- Student left the college
```

**SELECT** (select some data from a table)
```sql
SELECT rollNo, name
FROM STUDENT
WHERE programme = 'MBA';
```

**Important DDL Change: ALTER** (alter/change the structure of a table)
```sql
ALTER TABLE STUDENT
ADD COLUMN phoneNo CHAR(10);
```

## Operators & Aggregates
SQL provides **two key** categories of tools for everyday calculations:
- **Operators** - let you compare, add, multiply, or combine conditions while the query is running.
- **Aggregate functions** - scan a whole set of rows and give back **one** summarized number such as a count, sum, or average.

### Operators (work row-by-row)

| Category | Original Operators | Added Operators | NULL Handling |
|---|---|---|---|
| Arithmetic | + - * / | % (mod), ^ (power) | COALESCE(mark, 0) + 5 |
| Comparison | = <> > < | <=> (NULL-safe equal), IS DISTINCT FROM | WHERE grade IS NOT NULL |
| Logical | AND OR NOT | ANY, ALL, BETWEEN | WHERE COALESCE(attendance, 0) > 75 |

**Sample queries**

Add bonus marks to a score:
```sql
SELECT score + 5 AS new_score FROM EXAM WHERE rollNo = 22104567;
```

Find students who scored above 90 and are in the 'CSE' batch:
```sql
SELECT rollNo, name FROM EXAM WHERE score > 90 AND programme = 'CSE';
```

### Aggregate functions (work on many rows at once)

| Function | What it returns | Example question |
|---|---|---|
| COUNT(*) | Number of rows | How many students wrote the exam? |
| SUM(col) | Total of a column | What is the total mess bill this month? |
| AVG(col) | Average value | What is the average CGPA in IT? |
| MAX(col) | Highest value | Who has the highest CGPA? |
| MIN(col) | Lowest value | What is the lowest attendance %? |

**Sample queries**

Count registered students:
```sql
SELECT COUNT(*) AS total_students FROM STUDENT;
```

Total sales in the canteen:
```sql
SELECT SUM(amount) AS total_sales FROM CANTEEN_SALES
WHERE saleDate >= '2025-05-01' AND saleDate <= '2025-05-31';
```

Average CGPA for the IT department:
```sql
SELECT AVG(CGPA) AS avg_IT_cgpa FROM STUDENT WHERE programme = 'IT';
```

Highest and lowest hostel fees paid:
```sql
SELECT MAX(totalFee) AS max_fee, MIN(totalFee) AS min_fee FROM HOSTEL_ACCOUNTS;
```

Use **row-level operators** when you need to filter rows (e.g. WHERE salary > 5000), perform calculations inside a row (e.g. price x quantity AS lineTotal), or combine conditions (AND / OR). Use **aggregate** functions when you need one summary number such as total students, average marks by course (GROUP BY courseCode), or the highest CGPA in the college.

## SQL Clauses (the "sentence order")
```sql
SELECT column_list
FROM table_name
WHERE filter_condition              -- row filter
GROUP BY grouping_columns           -- group rows by values
HAVING group_filter                 -- filter groups after grouping
ORDER BY column_list [ASC|DESC]     -- sort results
LIMIT count OFFSET start;           -- limit output (MySQL/PostgreSQL)
```

Example: average grade per course, only if avg >= 8, top 5 hardest first
```sql
SELECT courseCode, AVG(grade) AS avgGrade
FROM MARKS
WHERE semester = 6
GROUP BY courseCode
HAVING AVG(grade) >= 8
ORDER BY avgGrade ASC
LIMIT 5;
```

## Joins - putting tables together (important)

| Join Type | Original Definition | Performance Tip | Syntax Variants |
|---|---|---|---|
| INNER | Matching rows | Use indexed columns in ON clause | FROM A, B WHERE... (theta) vs A JOIN B ON... (ANSI) |
| LEFT | All left + matches | Add WHERE B.key IS NOT NULL to simulate INNER | LEFT OUTER JOIN |
| RIGHT | All right + matches | Rarely used - restructure as LEFT | RIGHT OUTER JOIN |
| FULL | All rows from both | Expensive - consider UNION ALL | FULL OUTER JOIN |

```sql
-- INNER JOIN sample
SELECT s.rollNo, s.name, m.grade
FROM STUDENT AS s
INNER JOIN MARKS AS m
ON s.rollNo = m.rollNo;
```

## UNION in SQL
UNION combines two SELECTs with the **same column list** and removes duplicates (UNION ALL keeps duplicates).

```sql
-- Girls or MBA students
SELECT rollNo FROM STUDENT WHERE gender = 'F'
UNION
SELECT rollNo FROM STUDENT WHERE programme = 'MBA';
```

## Views in SQL
A **view** acts like a virtual table whose content comes from a query.

```sql
CREATE VIEW V_TOPPERS
AS
SELECT rollNo, name, CGPA
FROM STUDENT
WHERE CGPA >= 9.0;
```

**Why are views useful?** Views encapsulate complex joins behind a virtual table name, grant read-only access to sensitive data (RBAC), and provide a denormalised read-helper without storing extra data.

## Sub-Queries (queries inside queries)

**Scalar sub-query** (returns one value)
```sql
-- Returns all students with the maximum CGPA
SELECT name
FROM STUDENT
WHERE CGPA = (SELECT MAX(CGPA) FROM STUDENT);
```

**Row or table sub-query** (returns many rows)
```sql
-- Students who scored above course average
SELECT rollNo, grade
FROM MARKS AS m
WHERE grade > (
  SELECT AVG(grade)
  FROM MARKS
  WHERE courseCode = m.courseCode
);
```
This is a correlated subquery, supported by most DBMSs like MySQL/PostgreSQL.

**EXISTS / NOT EXISTS** (for membership tests)
```sql
-- SELECT 1 is used for existence check; it doesn't return data
SELECT rollNo, name
FROM STUDENT s
WHERE NOT EXISTS (
  SELECT 1 FROM ATTENDANCE
  WHERE rollNo = s.rollNo
    AND status = 'ABSENT'
);
```