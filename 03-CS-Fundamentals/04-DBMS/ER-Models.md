# Chapter 5: ER Model

## Purpose of the ER Model
The ER model is a conceptual-level blueprint (not implementation-specific) that defines entities, attributes, and relationships, bridging real-world scenarios to database design.

## Terminologies

| Term | Definition | Example |
|---|---|---|
| Entity | A **strong entity** (e.g. Student) has a unique key; a **weak entity** (e.g. Dependent) depends on a strong entity for identification | An individual Student or a specific instance of a Course |
| Attribute | A property that describes an entity | **rollNumber** (key attribute), **studentName** (simple), **courseCredits** (derived from hours) |
| Entity Set | A collection of similar entities | The entire set of Students enrolled in the university |
| Relationship | A logical association among entities | A Student ENROLLED_IN a Course |
| Relationship Set | A collection of relationship instances among entities | All instances of a binary relationship (Student <-> Course) or ternary (Student <-> Course <-> Instructor) |

## ER Diagram Notation (Quick Reference) (important)
- **Rectangles** -> entity sets. Strong entity = rectangle; weak entity = double rectangle.
  - Weak entities use double rectangles with a dashed underline for partial keys (e.g. bedNumber in Occupancy) and a double diamond for identifying relationships (e.g. Hostel Room -> Occupancy).
- **Ellipses** -> attributes.
  - Double ellipse -> multivalued attribute (e.g. phone numbers)
  - Dashed ellipse -> derived attribute (e.g. age)
  - Underlined name -> primary key
- **Diamonds** -> relationship sets.
- **Lines** -> connections; cardinality marks appear on these lines.

Cardinality is marked as:
- 1:1 `|---|` (e.g. Student <-> Library Card)
- 1:N `|---<` (e.g. Department -> Students)
- M:N `>---<` (e.g. Students <-> Courses)

## Cardinality and Participation

| Cardinality | Definition | Example |
|---|---|---|
| 1:1 | Each entity links to exactly one on the other side | 1:1 with total participation for Library Card (must belong to a student), but partial for Students (may not have a card if lost) |
| 1:N | One entity may relate to many on the other side | One **Instructor** teaches many **Courses**, but each course has exactly one instructor for a semester |
| M:N | Many entities relate to many others | M:N becomes an **associative table** (e.g. ENROLLMENT) with composite key (StudentID, CourseID) |

**Participation**
- **Total**: every entity must participate (e.g. every Library Card must be assigned to a student).
- **Partial**: not all entities in the entity set participate in the relationship (e.g. not every student joins a Club).

## Weak Entities
A **weak entity** lacks a primary key of its own and depends on a **strong owner entity** plus a partial key.

Example:
- **OWNER** entity set: Hostel Room (roomNo).
- **WEAK** entity set: Occupancy uses a dashed underline for the partial key (bedNumber) and a double diamond for the identifying relationship with Hostel Room.
- Associated occupancy records should be automatically deleted when the owner entity is deleted (cascading delete).

## Generalization (ISA Hierarchies)
Generalization creates a superclass-subclass hierarchy, capturing shared attributes in the superclass.

```
        [PERSON]
        /      \
 [STUDENT]  [INSTRUCTOR]
```
- Subclasses **inherit** superclass attributes (e.g. STUDENT gets name from PERSON).
- STUDENT adds programme, rollNo; INSTRUCTOR adds department, salary.
- Queries requiring all people (e.g. campus email list) consult only the superclass, while programme-specific queries use STUDENT alone.

## Specialization
Specialization divides a superclass into exclusive or overlapping subclasses. It may be **total** (every entity must belong to a subclass) or **partial** (some entities may not belong to any subclass).

```
 [STUDENT]  [INSTRUCTOR]
        \    /
       [PERSON]
```
- PERSON holds common attributes (name, address).
- STUDENT has programme, rollNo; INSTRUCTOR has department, salary.
- Queries requiring all people consult only PERSON; programme-specific queries use STUDENT alone.

Difference:
- **Generalization** combines multiple lower-level entities into a higher-level entity by collecting their common attributes (e.g. STUDENT and INSTRUCTOR into PERSON).
- **Specialization** pushes **distinct features downward** ("one becomes many").

## Aggregation
Aggregation means combining smaller parts into one big meaningful unit, like making a full project from different modules. In an ER diagram, aggregation is used when a **relationship itself needs to be connected to something else**. We group the relationship + its entities and treat them as one single unit.

Example:
- The Exam Cell wants to track which projects are submitted. To submit a project, we need Student, Project and a Faculty Guide, connected by the relationship WORKS_ON (Student, Project, Faculty Guide).
- Instead of linking all 3 separately to Submission Status, wrap WORKS_ON and its entities in a **dashed box** labelled Project Submission, then link that to Submission Status.

## ER Diagram for Netflix

### i. User_Account
- **Attributes:** USER_ID (Primary Key), Firstname, Lastname, Credit_Card_No. Like your Netflix account; one account per user.
- **Relationships:**
  - User_Account - (1:5) - PROFILE with crow's foot at PROFILE.
  - Double line from PROFILE to HAS relationship.

### ii. Profile
- **Attributes:** PROFILE_ID (Primary Key), PROFILE_NAME, CREATION_DATE. Each account can have up to 5 profiles (you, your dad, your sibling).
- **Relationships:**
  - USER_ACCOUNT - (1:5) - PROFILE (one account owns 1-5 profiles).
  - Has preferences for GENRE (User Genre).
  - Has QUEUE and Rental History with movies.

### iii. Genre
- **Attributes:** GENRE_ID (Primary Key), GENRE_NAME. Types of movies (action, comedy, horror, etc.).
- **Relationships:**
  - PROFILE - (M:N) - GENRE through USER_PREFERENCE (associative entity with weight/priority).
  - Linked to MOVIE (Movie Genre).

### iv. Movie
- **Attributes:** MOVIE_ID (Primary Key), MOVIENAME, YEAR, PRODUCER, AVERAGE RATING, DURATION (minutes), STREAMING_QUALITY (HD/4K), LICENSE_EXPIRY (date).
- **Relationships:**
  - Appears in QUEUE and Rental History of a PROFILE.
  - Linked with GENRE through Movie Genre.
  - MOVIE - (M:N) - ACTORS via STARRED_BY (with ROLE attribute).

### v. Queue (Relationship)
- **Attribute:** RANKING. A profile's to-watch list with order (1st movie to watch, 2nd...).
- **Connects:** PROFILE <-> MOVIE (1 profile <-> many movies).

### vi. Rental History (Relationship)
- **Attributes:** RATING (1 to 5), WATCH_DATE, DEVICE_TYPE (mobile/TV). What movies a profile has watched and rated.
- **Connects:** PROFILE <-> MOVIE.

### vii. Actors
- **Attributes:** ACTOR_ID (Primary Key), FIRSTNAME, LASTNAME.
- ACTOR - (1:N) - AWARD (optional participation).
- Connected to MOVIE with Starred_by.

### viii. Starred by (Relationship)
- **Attribute:** CHARACTER_NAME (e.g. 'Tony Stark'). Shows which actors acted in which movies.
- **Connects:** ACTORS <-> MOVIE.