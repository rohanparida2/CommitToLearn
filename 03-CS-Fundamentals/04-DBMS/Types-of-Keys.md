# Chapter 7: Types of Keys (important)

## What are keys?
A **key** is a set of one or more columns that lets the DBMS (and you) pick out a single, exact row from a table. Without keys, duplicate data would creep in and your queries would return the wrong student, the wrong mark, or even both.

## Quick-look Table of Key Types

| Key Type | Definition | Example |
|---|---|---|
| Super Key | A column-set (possibly with redundant columns) that uniquely identifies rows | { rollNo, mobileNo }, { rollNo }, { email } - each super key is unique |
| Candidate Key | A minimal super key: remove any column and it stops being unique | { rollNo } or { email }. Both stand alone and are minimal |
| Primary Key | The single candidate key the DBA chooses as the official row identifier | College chooses rollNo as the primary key for STUDENT |
| Alternate Key | Any remaining candidate key not chosen as the primary key | Often indexed for faster lookups (e.g. searching by email) |
| Composite Key | A key built from two or more columns | In MARKS, { rollNo, courseCode } forms a composite key, uniquely identifying each mark entry for a student and course |
| Foreign Key | A column set that points to the primary (or alternate) key of another table | MARKS.rollNo -> STUDENT.rollNo ; MARKS.courseCode -> COURSE.code |

## Mind Map
```
                  Super Key
                 /         \
        Minimal? No      YES (Candidate Key)
                              |
                       Chosen as PK?
                       /           \
                Primary Key     Alternate Key
```

**Remember:** every primary key is a candidate key, every candidate key is a super key, but not the other way round.

## Keys Examples in Detail (important)

### Primary Key
Table: STUDENT

| Roll No (PK) | name | programme | email |
|---|---|---|---|
| 22104567 | Ananya Sharma | BTech CSE | ananya.sharma@college.edu.in |

Roll No never repeats and is never NULL, so the DBMS can efficiently identify a unique student.

### Composite Key
Table: MARKS

| Roll No (FK) | Course Code (FK) | grade |
|---|---|---|
| 22104567 | CS101 | 8.5 |

- Roll No alone is not unique (a student has marks in many subjects).
- Course Code alone is not unique (many students take CS101).
- Together they are unique, forming a composite key.

### Foreign Key
If someone tries to insert Roll No = 22109999 in **MARKS** but that Roll No is missing from STUDENT, the foreign-key check fails and the insert is refused.

## Checks for Keys in Exams & Interviews
- **Minimality test:** drop one column from the key; if the remaining columns no longer uniquely identify the row, then the key was minimal.
- **Null rule:** in composite PKs, no column can be NULL (unlike foreign keys); a foreign key may be NULL if the relationship is optional.
- **Composite vs. Super:**
  - Composite Key: a **minimal** multi-column candidate key.
  - Super Key: **any** unique column-set (may include non-key columns).