# Chapter 8: Normalisation (important)

## What is normalisation?
Normalisation decomposes large, unstructured tables into smaller, logically related tables to minimize redundancy and dependency. This removes update anomalies, improves consistency, and ensures data integrity.

## Functional Dependency (FD)
A **functional dependency** X -> Y means: if two tuples have the same value for attribute set X, they must have the same value for attribute set Y. Y is said to be functionally dependent on X.

Example: Roll No -> Student Name (the same roll number can never belong to two different names).

### Types of Functional Dependencies

| Type | Mathematical Relation | Example |
|---|---|---|
| Full Functional Dependency | X->Y where Y depends on all attributes in X, i.e. for any A ⊂ X, A does not determine Y | To know your Grade in a subject, you need both your Roll No. and the Course ID (e.g. CS101). Neither alone is enough |
| Partial Functional Dependency | X->Y where X = AZ (composite key) and A->Y (A is a proper subset of X) | Your Student Name depends only on your Roll No., not the Course ID (Roll No. -> Student Name). Partial FDs violate 2NF, so split tables (move Student Name to a STUDENT table) |
| Trivial Functional Dependency | X->Y where Y ⊆ X | Roll No., Name -> Name: if you know the Roll No. and Name, you obviously know the Name |
| Non-trivial Functional Dependency | X->Y where Y ⊄ X | Roll No. -> Dept_Name: your Department Name is determined by your Roll No., but Dept Name isn't part of the Roll No. itself |
| Transitive Dependency | A->C is transitive if it can be derived from A->B and B->C | Changing a department's building requires updating all student records. You can find the building from your roll number, but it goes through your department |
| Multivalued Dependency | A ->> {B, C} where B and C are independent | Roll No ->> Hobbies, Roll No ->> Sports: a student's Roll No can determine multiple hobbies and multiple sports independently |

## Four Key Normal Forms (important)

| Normal Form | Simple rule | Quick college illustration |
|---|---|---|
| 1NF | Every cell holds one atomic (indivisible) value; no repeating groups | No lists/arrays in a cell. Store each course in a **separate row**, not "CS101, MA102" in one cell |
| 2NF | If (Roll No, Course Code) is PK, Student Name (dependent only on Roll No) must be moved | If the key is {rollNo, courseCode}, columns like studentName (depends only on rollNo) must move to another table |
| 3NF | 2NF **and** no *transitive* FD (A->B->C). Every non-prime attribute must depend only on a super key | In a COURSE table, courseCode -> instructorID and instructorID -> instructorName create a chain; move instructor details out |
| BCNF | For **every** FD X->Y, X must be a super key. Stronger version of 3NF | If instructorID -> courseCode also holds, you need a separate TEACHES table so both sides become keys: TEACHES(instructorID PK, courseCode PK) |

## Lossless Join vs. Dependency Preservation
- **Lossless Join:** after decomposing a table, joining the pieces must **exactly** recreate the original rows - no extra, no missing.
- **Dependency Preservation:** all original FDs can still be enforced **without** joining the tables back together.

Most textbook decompositions aim for **both**; sometimes BCNF forces you to choose lossless join over perfect preservation.

## Walk-through Example: From UNF to BCNF

### Un-normalised form (UNF)
A single spreadsheet used by a hurried faculty member:

| Roll No | Student Name | programme | Course List | Grade List |
|---|---|---|---|---|
| 22104567 | Ananya Sharma | BTech CSE | CS101, MA102 | 8.5, 7.0 |
| 22104612 | Rajat Mehta | BTech ECE | EC101 | 8.0 |
| 22104755 | Farah Khan | MBA | MG201, MG202, MG203 | 7.5, 8.2, 7.9 |

**Problems:** multi-valued cells, hard to insert a new course, risky to update a single grade. Ananya's and Farah's rows store multiple values in single cells, clearly not atomic.

### First Normal Form (1NF)
**Rule:** every cell holds one value. Split repeating lists into individual rows.

| Roll No | Student Name | programme | Course Code | grade |
|---|---|---|---|---|
| 22104567 | Ananya Sharma | BTech CSE | CS101 | 8.5 |
| 22104567 | Ananya Sharma | BTech CSE | MA102 | 7.0 |
| 22104612 | Rajat Mehta | BTech ECE | EC101 | 8.0 |
| 22104755 | Farah Khan | MBA | MG201 | 7.5 |
| 22104755 | Farah Khan | MBA | MG202 | 8.2 |
| 22104755 | Farah Khan | MBA | MG203 | 7.9 |

**Problem:** still redundant, the same student data repeats on every course row.

### Find the FDs
- FD1: rollNo -> studentName, programme
- FD2: courseCode -> courseName, credits, instructorID
- FD3: instructorID -> instructorName
- FD4: (rollNo, courseCode) -> grade

### Second Normal Form (2NF)
(rollNo, courseCode) is the composite key. Columns that depend only on part of it move out.
- STUDENT (rollNo PK, studentName, programme) <- FD1
- COURSE (courseCode PK, courseName, credits, instructorID) <- FD2
- RESULT (rollNo FK, courseCode FK, grade) <- FD4
- RESULT table: rollNo FK -> STUDENT, courseCode FK -> COURSE

**Rule:** remove columns that depend on only part of a composite key (rollNo, courseCode) and create separate tables.

**STUDENT**

| Roll No | Student Name | programme |
|---|---|---|
| 22104567 | Ananya Sharma | BTech CSE |
| 22104612 | Rajat Mehta | BTech ECE |
| 22104755 | Farah Khan | MBA |

**COURSE**

| Course Code | Course Name | credits | Instructor ID |
|---|---|---|---|
| CS101 | Intro to CS | 4 | I01 |
| MA102 | Calculus I | 3 | I02 |
| EC101 | Basic Electronics | 4 | I03 |
| MG201 | Management 101 | 3 | I04 |

**INSTRUCTOR**

| Instructor ID | Instructor Name |
|---|---|
| I01 | Dr Rao |
| I02 | Prof Gupta |
| I03 | Dr Khan |
| I04 | Dr Sen |

**RESULT**

| Roll No | Course Code | grade |
|---|---|---|
| 22104567 | CS101 | 8.5 |
| 22104567 | MA102 | 7.0 |
| 22104612 | EC101 | 8.0 |
| 22104755 | MG201 | 7.5 |

After creating the INSTRUCTOR table, every non-key column in each table depends on the whole primary key.

### Third Normal Form (3NF)
FD3 is transitive because instructorID -> instructorName and both attributes are present in the COURSE table. Hence instructorName is transitively dependent on courseCode via instructorID.

Create a new table:
- **INSTRUCTOR** (instructorID PK, instructorName)
- **Update COURSE:** remove instructorName, keep instructorID.

**Rule:** remove transitive dependencies.

**COURSE** now drops instructorName but keeps instructorID:

| Course Code | Course Name | credits | Instructor ID |
|---|---|---|---|
| CS101 | Intro to CS | 4 | I01 |
| MA102 | Calculus I | 3 | I02 |
| EC101 | Basic Electronics | 4 | I03 |

All tables are in 3NF.

### Boyce-Codd Normal Form (BCNF)
**Rule:** in every functional dependency X -> Y, X must itself be a candidate key.

Assume one instructor can teach many courses (common in college). Since all FDs in the current schema have left sides that are candidate keys, the schema satisfies BCNF.

If the college instead enforced "an instructor teaches exactly one course", we would break BCNF. To resolve the violation (instructorID -> courseCode), split the relation by creating an associative table TEACHES (instructorID, courseCode), ensuring both resulting tables satisfy BCNF.

**Final BCNF set** (for the common "one instructor - many courses" rule):
- **STUDENT** (rollNo PK, studentName, programme)
- **INSTRUCTOR** (instructorID PK, instructorName)
- **COURSE** (courseCode PK, courseName, credits, instructorID FK)
- **RESULT** (rollNo FK, courseCode FK, grade, PK = rollNo + courseCode)

All joins are lossless, and the original dependencies (grade tied to student + course; instructor tied to course) are preserved without stitching tables back together during updates.