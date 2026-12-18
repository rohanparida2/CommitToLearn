# Chapter 1: DBMS Introduction

## What is a Database and a DBMS?
A **Database Management System (DBMS)** is software that enables users to create, manipulate, and administer databases. It allows secure data storage, quick retrieval, modification, and adding new data.
Example: a college library - books arranged shelf-by-shelf by subject; the catalog works like a DBMS index.

## Why do we need a DBMS?
Ensures data consistency, handles concurrent access by multiple users, enforces security policies, and provides recovery mechanisms (backups).
Example: if every department kept its own Excel file, a student's address would be copied many times; Admissions might update it but Fees might not, so data no longer matches.

## Main Advantages
- **Security** - decide who can view or change which data. (Fee clerk sees names and fee status; principal also sees marks.)
- **No Extra Copies** - minimizes redundancy; controlled duplication (e.g. indexes) may exist for efficiency. One "Student" table is read by Admissions, Exams, Fees.
- **Accuracy (ACID)** - every update is all-or-nothing and valid.
  - Atomicity: transactions are all-or-nothing.
  - Consistency: data remains valid after updates.
  - Isolation: concurrent transactions don't interfere.
  - Durability: committed changes survive crashes.
  - Example: issuing a book writes "Issued = Yes" and "Available Copies = Total - 1" together; if power fails, the DBMS rolls everything back.
- **Speed (Indexing)** - B-trees (O(log n) search) for ranges, Hash indexes (O(1)) for exact matches.
- **Growth (Scalability)** - vertical (more resources) or horizontal (more servers) expansion with minimal application changes.

## Popular Types of Databases (important)

| Type | Definition | Use Case | Real-life picture |
|---|---|---|---|
| Relational (SQL) | Tables with defined schemas, linked via primary/foreign keys, ACID | Highly structured tasks | UPI transactions: each transfer recorded atomically with debit/credit as a single transaction |
| Document | Schema-flexible documents (JSON/BSON), optional field validation | Flexible menus or profiles | Swiggy menus: each restaurant's JSON document can have unique fields |
| Key-Value | Distributed hash tables with collision resolution | Ultra-fast look-ups | Flipkart session storage (browsing history), not transactional carts |
| Graph | Nodes (people) and edges (links) | Connections and networks | Fraud detection: accounts connected via shared devices/IPs |
| Time-Series | Optimised for time-stamped data with efficient time-range scans | Sensors and stock prices | IMD weather station stores temperature every minute |
| Object-Oriented | Stores software objects unchanged | Embedded or niche apps | Medical device stores each sensor object with its status |

- Choose your database by the problem, not by popularity.
- SQL is a language; many non-relational databases now let you query in SQL-like style.
- **Self Search:** Why might Flipkart use a key-value store for user sessions, while UPI requires a relational database?