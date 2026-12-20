# Chapter 4: Types of Data Models

## What are Data Models in DBMS?
A data model supplies the **formal grammar** for describing how facts are organised inside a database. Choosing the correct model influences performance, flexibility, and ease of maintenance.

## At-a-Glance Comparison

| Model | Core Structure | Ideal For |
|---|---|---|
| Hierarchical | Parent -> child tree | One-to-many chains |
| Network | Records linked by multiple parent-child sets (many-to-many) | Complex associations |
| Relational | Tables, rows, columns; joined by keys | General-purpose data |
| Object-Oriented | Persistent programming objects | Highly complex, behaviour-rich data |
| Entity-Relationship (ER) | Diagrammatic blueprint of entities and relationships | Conceptual design stage |

## Model Descriptions with Examples

### Hierarchical Model
Arranges records in a strict top-down tree; each child has exactly one parent.
Example: the university's administrative system stores data as a chain: **University -> College -> Department -> Course -> Student**. A query for all students in "CSE, 2022 Batch" simply follows the path from root to leaves.

Diagram idea: College -> Department, Infrastructure; Department -> Course, Teachers, Students; Course -> Theory, Labs.

### Network Model
Expands the tree by allowing a record to have multiple parents, supporting many-to-many links.
Example: a **Student** can be linked to several **Clubs**, while each **Club** links back to many **Students** and multiple **Events**. Retrieving every student attending a coding marathon involves traversing these linked sets.

Diagram idea: Students 1/2/3 -> Club 1/2/3 -> Event 1/2.

### Relational Model
Stores data in two-dimensional tables and enforces relationships with primary and foreign keys. Queries use structured query language (SQL).
Example: the college database maintains tables **STUDENT (rollNo, name, programme)**, **COURSE (code, title, credits)**, and **MARKS (rollNo, code, grade)**. Joins enable the examination section to publish marksheets.

### Object-Oriented Model
Persists classes exactly as defined in an object-oriented language, keeping both attributes and methods.
Example: in a robotics research database, each **Robot** object stores arrays of **Sensor** objects. When technicians fetch a robot record, they immediately get the objects associated with it.

Diagram idea: Robot (robotId, model, firmwareVersion, sensors[]) -> TemperatureSensor (sensorId, type=temperature, unit=°C), GPSSensor (sensorId, maxRange, resolution), GyroSensor (sensorId, axes, bias).

### Entity-Relationship (ER) Model
A high-level, picture-oriented method for mapping reality into entities, attributes, and relationships before physical implementation.
Example: during the design phase, database engineers draw an ER diagram containing entities **Student**, **Course**, **Instructor**, and relationships **ENROLLED_IN** and **TAUGHT_BY**. This conceptual map later guides table creation in a relational database.