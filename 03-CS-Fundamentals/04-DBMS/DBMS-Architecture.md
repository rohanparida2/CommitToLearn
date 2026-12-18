# Chapter 2: DBMS Architecture

The architecture describes **where each software component resides and how components communicate**. A clear understanding enables informed decisions on performance, security, and scalability.

## One, Two, Three-Tier Architectures

| Architecture | Design | Example | Key Observations |
|---|---|---|---|
| One-Tier | UI and database engine run on the same machine | Python script with SQLite on one machine; app and DB share the same process | Instant setup, but single-user and uses significant local resources |
| Two-Tier | Client app talks directly to a dedicated DB server | Desktop PCs with a Java GUI connecting straight to a central MySQL server for lab grades | Better for multiple users; clients talk directly to DB, often via middleware (ODBC / JDBC) that manages connections |
| Three-Tier | Client -> application server -> database server | Mobile app sends requests to a REST API (Node.js), which handles authentication and queries PostgreSQL | Business logic and security centralized in the middle tier; DB shielded; clients lightweight; stateless scalability |

## Distributed Databases
A **distributed database** stores segments of data on two or more geographically separated servers, yet presents them as a single logical database.

Example: an educational trust with campuses in Delhi, Mumbai, and Bengaluru keeps each city's attendance data on a local server for rapid retrieval. Records sync asynchronously (eventual consistency) or via distributed transactions (strong consistency), depending on requirements.

## CAP Theorem (important)
In distributed systems, Partition Tolerance is mandatory; the trade-off is between C and A.

- **Consistency (C)** - every node reflects identical data at any given moment.
- **Availability (A)** - every request receives a timely response, without guarantee that the data is the most recent.
- **Partition Tolerance (P)** - the system continues operating even when communication between nodes is disrupted.

Pick two:
- **CP**: risk of some data becoming unavailable. Ex: MongoDB, HBase, Memcache, BigTable, Redis.
- **CA**: network problem might stop the system. Ex: RDBMS (Oracle, SQL Server, MySQL).
- **AP**: clients may read inconsistent data. Ex: Cassandra, Riak, CouchDB.

| Scenario | Two properties followed | Explanation |
|---|---|---|
| UPI-based mess-wallet payments | Consistency + Availability (block transactions during partitions to prevent double-spending) | Monetary transfers must never diverge, even if slight delays occur during network disturbances. Temporary unavailability may be tolerated |
| Digital notice-board website | Availability + Partition Tolerance | Displaying an older notice is preferable to complete inaccessibility during Wi-Fi outages |
| Intra-college coding-contest scoreboard | Availability + Consistency | Network partitions are rare within the LAN, so participants expect scores that are simultaneously current and instantly visible |

**Self Search:** What 2 properties among CAP are guaranteed in financial applications like Paytm/PayPal?