# Relational Databases

### 1. What is a Relational Database?

A relational database is a type of database that stores data in structured tables, where the relationships between the data are explicitly recorded. This model was introduced in the 1970s by Edgar F. Codd and has since formed the basis of many relational database management systems (RDBMS).

In a relational database:

- Data is organized into rows (records) and columns (attributes).
- Tables are linked by keys (primary and foreign).
- Structured Query Language (SQL) is used to query and manipulate data.

Examples of relational database systems (RDBMS) include:

|RDBMS|	Licensing model|	Maintained by|	Architecture|
|-----|----------------|-----------------|------------------|
|MySQL|	Open source / commercial|	Oracle|	Client-server|
|PostgreSQL|	Open source|	PostgreSQL community|	Client-server|
|Oracle Database|	Proprietary|	Oracle|	Client-server|
|Microsoft SQL Server|	Proprietary|	Microsoft|	Client-server|
|IBM Db2|Proprietary|IBM|Client-server|
|SQLite|Public domain|SQLite development team|Embedded|

#### Client-server versus embedded RDBMS

**Client-server**

Most relational database management systems use a client-server architecture, in which applications communicate with a separate database server.

![Client-server RDBMS](data/img/client-server-rdbms.svg)

**Embedded**

SQLite, however, is an embedded relational database management system. The database engine runs within the application process and accesses the database file directly, without requiring a separate database server or a network connection.

![Embedded RDBMS](data/img/embedded-rdbms.svg)

SQLite is one of the most widely deployed database engines in the world. It is used in production environments ranging from desktop and mobile applications to automotive and embedded systems. Examples include Apple Photos, Adobe Lightroom, Firefox and the Airbus A350 Flight software. For more examples of applications and organizations using SQLite, see [Well-Known Users of SQLite](https://www.sqlite.org/famous.html) on the official SQLite website.

An embedded database is not necessarily less capable or less professional than a client-server database. The choice between these architectures depends on the application's requirements, such as concurrent access, network accessibility, scalability, and operational complexity.

#### Deployment models

The available deployment options depend on the architecture of the relational database management system.

**Client-server RDBMS**

Client-server relational database management systems offer multiple deployment options:

- **Self-managed:** installed and maintained on physical or virtual servers, either on-premises or in the cloud.
- **Containerized:** deployed using container technology such as Docker.
- **Database as a Service (DBaaS):** provided as a managed database service by a cloud provider.

These deployment options are not mutually exclusive. For example, a containerized database can also be self-managed.

**Embedded RDBMS**

An embedded relational database management system, such as SQLite, is integrated into the application as a software library. The database engine is deployed as part of the application rather than as a separate database service.

As a result, the deployment and lifecycle of the database engine are closely tied to those of the application. No separate database server needs to be installed, configured, or maintained.

&nbsp;

### 2. Basic Concepts of Relational Databases

Relational databases use a few fundamental concepts to manage data efficiently:

&nbsp;

#### :books: Tables and structure

A table represents a data set. For example, a university database might have the following tables:

```mermaid
erDiagram
    students {
        integer id
        varchar first_name
        varchar last_name
        date date_of_birth
        varchar email
        varchar city
        date enrolled
    }
    
    teachers {
        integer id
        varchar code
        varchar first_name
        varchar last_name
        varchar email
    }
    
    courses {
        integer id
        varchar name
        varchar department
        integer credits
        bool active
    }
    
    course_teachers {
        integer course_id
        integer teacher_id
        integer academic_year
    }
    
    enrollments {
        integer id
        integer student_id
        integer course_id
        integer academic_year
    }
    
    results {
        integer id
        integer enrollment_id
        varchar grade
    }

    teachers ||--o{ course_teachers : "teaches"
    courses ||--o{ enrollments : "includes"
    courses ||--o{ course_teachers : "taught_by"
    students ||--o{ enrollments : "has"
    enrollments ||--o{ results : "produces"
```

The `course_id` in `enrollments` is a foreign key that references the `id` in `courses`, creating a relationship between the two tables.

&nbsp;

#### :key: Keys

Relational databases use keys to uniquely identify records and define relationships between tables.

- Primary Key – A unique identifier for a record (e.g. `id` in `students`, `teachers` and `courses`).
- Foreign Key – A reference to a record in another table (e.g. `course_id` and `student_id` in `enrollments`).

&nbsp;

#### :pencil: Normalization

To avoid redundancy and inconsistent data, relational databases are often normalized:

- 1NF (First Normal Form) – A table is in 1NF if all attributes contain atomic (indivisible) values and there are no repeating groups or arrays in a single column.
- 2NF (Second Normal Form) – A table is in 2NF if it is in 1NF and every non-key attribute is fully functionally dependent on the entire primary key (not just part of it).
- 3NF (Third Normal Form) – A table is in 3NF if it is in 2NF and all non-key attributes depend only on the primary key, not on other non-key attributes.

**1NF Bad example**:
```
students(id, first_name, last_name, emails)
1, John, Smith, "john@mail.com; john.smith@uni.edu"
```
Here, the field emails contains multiple email addresses.

**2NF Bad example**:
```
enrollments(student_id, course_id, academic_year, student_city)
```
Here, student_city depends only on student_id, not on the full composite key (student_id, course_id).

**3NF Bad example**:
```
courses(id, name, department, department_head)
```
Here, department_head depends on department, not directly on id.

&nbsp;
  
*:mortar_board: We will learn more about normalization later on in this course.*

&nbsp;

#### :revolving_hearts: Relationships between tables

Relational databases support several types of relationships:

- One-to-one (1:1) – For example, a table of users and their unique profile information.
- One-to-many (1:N) – For example, customers and their orders (one customer can have multiple orders).
- Many-to-many (N:M) – For example, students and their courses (a student can take multiple courses, and a course has multiple students).

&nbsp;

### 3. Characteristics of Relational Databases

Relational database management systems provide mechanisms for structuring, querying, and maintaining data according to the relational model.

Key characteristics include:

- **Structured data:** Data is organized into tables with explicitly defined attributes, data types, and constraints.
- **Relationships:** Relationships between entities can be represented using primary and foreign keys.
- **Normalization:** Data can be organized to reduce redundancy and minimize the risk of insertion, update, and deletion anomalies.
- **Declarative querying:** SQL allows users to specify what data they want to retrieve or manipulate without explicitly defining how the database engine should perform the operation.
- **Data integrity:** Constraints, such as primary keys, foreign keys, unique constraints, and check constraints, allow the database engine to enforce defined integrity rules.
- **Transaction management:** Transactions allow multiple database operations to be executed as a single logical unit of work.

These mechanisms help developers build reliable and consistent applications. However, their effectiveness depends on the database design, configuration, and how the application interacts with the database.

Many of these characteristics are also supported by database management systems based on other data models.

#### Transactions and ACID

**What is a transaction?**

A transaction is a sequence of one or more database operations treated as a single logical unit of work. A transaction can be committed to make its changes permanent or rolled back to undo its changes.

**Why are transactions important?**

Transactions allow related database operations to be performed reliably as a single unit of work. For example, transferring money between two bank accounts requires both a debit and a credit operation. These operations should either both succeed or neither take effect.

**ACID principles**

ACID describes four properties of reliable database transactions:

- **Atomicity:** All operations within a transaction take effect, or none of them do.
- **Consistency:** A committed transaction preserves the defined integrity rules of the database.
- **Isolation:** Concurrent transactions are isolated from one another according to the configured isolation level.
- **Durability:** Once a transaction has been successfully committed, its changes survive subsequent system failures within the guarantees provided by the database system.

ACID properties are not exclusive to relational databases. Other types of database management systems may also provide transactional guarantees.
