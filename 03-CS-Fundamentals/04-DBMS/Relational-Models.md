# Chapter 6: Relational Model

## Relational Model in DBMS
Every relational database, whether it runs your college ERP or the canteen app, follows the same four-part "grammar". If you understand these parts and the rules that protect them, you can design tables that never lose marks, fees, or attendance records.

## Fundamental Building Blocks

| Building Block | Definition | Example |
|---|---|---|
| Domain | A set of valid values with constraints (e.g. RollNo INT CHECK (RollNo BETWEEN 21000000 AND 21999999)) | Roll Number Domain = "any 8-digit number from 21000000 to 21999999" |
| Attribute | A single column in a table; its values must come from one domain | RollNo INT, Name VARCHAR(30), Programme CHAR(10), MobileNo CHAR(10) |
| Tuple | One complete row that talks about exactly **one** real-world item | Atomic values only (e.g. split Name into FirstName, LastName for 1NF compliance) |
| Relation | The whole table: many tuples under the same set of columns | The STUDENT table that contains every student's details this year |

Keep this ladder in mind: **Domain -> Attribute -> Tuple -> Relation**.

## Relational Schema vs. Instance

### Schema (also called "intension")
A stable structure defining tables, attributes, domains, and constraints. It lists the table name, each attribute, its domain, and any rules (like which column is the primary key).

Example:
```sql
STUDENT (roll_no INT PRIMARY KEY, name VARCHAR(30), programme CHAR(10), mobile_no VARCHAR(10))
```

### Instance (also called "extension")
The actual data right now: the collection of rows currently sitting in the table. Tomorrow's instance may have new students or fewer if someone drops out.

Think of the schema as the empty worksheet template and the instance as the filled worksheet after everyone's marks are entered.

### Sample Relation

| Roll_No | Name | Programme | Mobile_No |
|---|---|---|---|
| 22104567 | Parikshit Sharma | BTech CSE | 9876543210 |
| 22104612 | Rajat Mehta | BTech ECE | 9123456780 |
| 22104755 | Sakshi Bansal | MBA | 9001122334 |

This table represents the **STUDENT** relation. Each row is a tuple, and each column is an attribute with its own domain.

## Integrity Constraints (important)

### Key Constraint
**Rule:** every table must have at least one candidate key, a column (or set of columns) whose values uniquely identify each row and never repeat.
Example: Roll No is unique for every student; if your script tries to insert the same roll number twice, the DBMS blocks it. Keys can be single-column (RollNo) or composite (StudentID, CourseID).

### Entity Integrity
**Rule:** a primary-key column cannot contain NULL values.
Example: you cannot add a student record with an empty roll number; otherwise nobody could tell who that row belongs to.

### Referential Integrity
**Rule:** a foreign key must match an existing primary key value in the referenced table. If NULL is allowed, it means the relationship is optional.
Example: the MARKS table has a foreign key column, Roll No, which references the primary key (Roll No) in the STUDENT table. If you upload marks for Roll No 22109999 but that student does not exist in STUDENT, the DBMS rejects the upload to maintain referential integrity.