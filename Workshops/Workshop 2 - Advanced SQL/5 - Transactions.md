# Transactions

A transaction is a **logical unit of work** that consists of one or more database operations. Although a transaction may involve multiple individual SQL statements, these statements collectively represent a single meaningful operation from a business or application perspective.

## A transaction as a logical unit of work
For example, transferring money from one bank account to another involves two database operations:

- Deducting money from the source account.
- Adding money to the destination account.

These operations are logically related and should therefore be treated as a single unit of work. Either both operations succeed, or neither operation takes effect.  An important business rule in this example is that transferring money between accounts must not change the total amount of money held in these accounts.

<p>
<img src="data/img/successful_transaction_flow_diagram.png"
     alt="Succesfull Transaction Flow"
     width="750"><br/>
</p>

## Handling failures and maintaining consistency
In the example above, both UPDATE statements are executed successfully and the transaction is committed. The money is transferred from the source account to the destination account, while the total balance remains unchanged.

However, what happens if the first UPDATE statement succeeds, but the second UPDATE statement fails?

The following illustration compares the outcome of executing the two statements as separate transactions and with executing them as a single transaction.

<p>
<img src="data/img/database_transactions_consistency_explained.png"
     alt="One UPDATE fails, all the result of the commands in the transaction are undone."
     width="750"><br/>
</p>

When the UPDATE statements are executed as separate transactions, the first change is already committed when the second statement fails. As a result, the database is left in an inconsistent state from a business perspective.

By grouping both statements into a single transaction, the database management system can ensure that either both changes are committed or neither change takes effect.

**A successful SQL statement does not necessarily mean a successful business operation.**

## Concurrent transactions
So far, we have considered a single transaction. However, in a real-world database, multiple users and applications may execute transactions concurrently.

<p>
<img src="data/img/concurrent_transactions_and_account_balances.png"
     alt="One UPDATE fails, all the result of the commands in the transaction are undone."
     width="750"><br/>
</p>

Each transaction represents an independent logical unit of work. Even when transactions access or modify the same data, the database management system must manage their interaction to prevent unwanted interference.

## ACID properties
To ensure reliable transaction processing, database management systems provide transactional guarantees described by the **ACID properties**:

- **Atomicity**: A transaction is treated as an indivisible unit of work. Either all its operations take effect, or none of them do.
- **Consistency**: A successful transaction moves the database from one valid state to another, respecting its integrity constraints.
- **Isolation**: Concurrent transactions are isolated from each other to prevent unwanted interference.
- **Durability**: Once a transaction has been successfully committed, its changes survive subsequent system failures.

&nbsp;

### Autocommit mode is the default
By default, PostgreSQL operates in autocommit mode. This means that each individual SQL statement is executed as a separate transaction and is automatically committed upon successful completion.

Transaction control commands allow you to explicitly define transaction boundaries, grouping multiple SQL statements into a single logical unit of work.

## Transaction control

SQL provides commands to explicitly define the boundaries of a transaction:

- **BEGIN TRANSACTION** - Marks the beginning of a transaction. *The SQL standard equivalent is `START TRANSACTION`*
- **COMMIT** − Successfully completes a transaction and makes its changes permanent.
- **ROLLBACK** − Aborts a transaction and discards its uncommitted changes.

The operations performed between the beginning and the end of a transaction form a single logical unit of work.

> Note: In PostgreSQL, transactions are not limited to DML statements (INSERT, UPDATE, DELETE). They can also include SELECT statements and most DDL statements, such as CREATE TABLE, ALTER TABLE and DROP TABLE.



&nbsp;

#### `BEGIN TRANSACTION` command

Transactions can be started using the `BEGIN TRANSACTION` or shorthand `BEGIN` command. 
*(SQL native equivalent is `START TRANSACTION`), examples are all in PostgreSQL syntax*.

If an SQL statement fails within a transaction, PostgreSQL marks the transaction as aborted. A `ROLLBACK` is required to discard the changes and end the transaction.
If the database connection is closed before the transaction is committed, its uncommitted changes are automatically rolled back.

**Syntax**

````sql
BEGIN;

or

BEGIN TRANSACTION;
````

&nbsp;

#### `COMMIT` command

The `COMMIT` command successfully completes the current transaction and makes all changes performed within that transaction permanent.

**Syntax**

````sql
COMMIT;

or

END TRANSACTION;
````

&nbsp;

#### `ROLLBACK` command

The `ROLLBACK` command aborts the current transaction and discards all uncommitted changes performed within that transaction.

**Syntax**

````sql
ROLLBACK;
````

&nbsp;

### Examples

#### Changing a course enrollment

When a student switches from one course to another, two database operations are required: removing the existing enrollment and creating a new enrollment for the destination course.
These operations represent a single logical unit of work and should therefore be executed within the same transaction. If creating the new enrollment fails, the original enrollment must be preserved.

````sql
BEGIN;

DELETE FROM enrollments
WHERE student_id = 123
  AND course_id = 10
  AND academic_year = 2026;

INSERT INTO enrollments
    (student_id, course_id, academic_year)
VALUES (123, 20, 2026);

COMMIT;
````

&nbsp;

#### Transaction with savepoint

Savepoints allow partial rollbacks within a transaction. A savepoint marks a position within a transaction to which you can roll back without discarding the changes made before that savepoint.

````sql
BEGIN TRANSACTION;

-- Enroll student
INSERT INTO enrollments (student_id, course_id, academic_year)
VALUES (1, 3, 2025);

SAVEPOINT enrollment_saved;

-- Insert result
INSERT INTO results (enrollment_id, grade)
VALUES (1, 'A');

-- Something goes wrong, rollback only results insert
ROLLBACK TO enrollment_saved;

COMMIT;
````

In a real-world application, rolling back to a savepoint is typically controlled by application logic.

In the following Python example, a student is enrolled in a mandatory course and an optional course. If the optional enrollment fails, the application rolls back to the savepoint, preserving the mandatory enrollment. If both operations succeed, both enrollments are committed.

```python
import psycopg

conn = psycopg.connect(dbname="university", user="postgres", password="password", host="localhost", autocommit=True)
cursor = conn.cursor()
cursor.execute("BEGIN TRANSACTION")

# Enroll student in the mandatory course
cursor.execute("""INSERT INTO enrollments (student_id, course_id, academic_year) 
                  VALUES (%s, %s, %s)""", (1, 3, 2025))

cursor.execute("SAVEPOINT first_enrollment")

try:
    # Enroll student in the optional course
    cursor.execute("""INSERT INTO enrollments (student_id, course_id, academic_year)
                      VALUES (%s, %s, %s)""", (1, 4, 2025))
except psycopg.errors.ForeignKeyViolation:
    # The optional course does not exist
    cursor.execute("ROLLBACK TO SAVEPOINT first_enrollment")
    print("Optional enrollment cancelled.")

cursor.execute("COMMIT")

cursor.close()
conn.close()
```

&nbsp;

You can **release** a savepoint when it's no longer needed via:

````sql
RELEASE SAVEPOINT enrollment_saved;
````

&nbsp;

### Common read anomalies

When multiple transactions run concurrently, several read anomalies can occur if isolation is too low:

- **Dirty read**  
  A transaction reads data that has been modified by another transaction that has not yet been committed.  
  If that other transaction rolls back, the first transaction has read data that never actually existed.

- **Non-repeatable read**  
  A transaction reads the same row twice and gets different values, because another committed transaction modified the row in between.

- **Phantom read**  
  A transaction re-executes a query and getting different set of rows that were inserted or deleted by another committed transaction.

#### Dirty read example
```mermaid
sequenceDiagram
    participant T1 as Transaction 1 (Reader)
    participant DB as Database
    participant T2 as Transaction 2 (Writer)

    T2->>DB: BEGIN
    T2->>DB: UPDATE account SET balance = 999 WHERE id = 1
    Note over T2,DB: Change is NOT committed yet

    T1->>DB: BEGIN
    T1->>DB: SELECT balance FROM account WHERE id = 1
    DB-->>T1: 999
    Note over T1: Dirty read (value may be rolled back)

    T2->>DB: ROLLBACK
    Note over DB: Balance returns to original value
```

#### Non-repetable read example
```mermaid
sequenceDiagram
    participant T1 as Transaction 1 (Reader)
    participant DB as Database
    participant T2 as Transaction 2 (Writer)

    T1->>DB: BEGIN
    T1->>DB: SELECT balance FROM account WHERE id = 1
    DB-->>T1: 100

    T2->>DB: BEGIN
    T2->>DB: UPDATE account SET balance = 150 WHERE id = 1
    T2->>DB: COMMIT

    T1->>DB: SELECT balance FROM account WHERE id = 1
    DB-->>T1: 150
    Note over T1: Non-repeatable read (same row, different value)
```

#### Phantom read example
```mermaid
sequenceDiagram
    participant T1 as Transaction 1 (Reader)
    participant DB as Database
    participant T2 as Transaction 2 (Writer)

    T1->>DB: BEGIN
    T1->>DB: SELECT COUNT(*) FROM orders WHERE amount >= 100
    DB-->>T1: 2

    T2->>DB: BEGIN
    T2->>DB: INSERT INTO orders(amount) VALUES (120)
    T2->>DB: COMMIT

    T1->>DB: SELECT COUNT(*) FROM orders WHERE amount >= 100
    DB-->>T1: 3
    Note over T1: Phantom read (same query, more rows)

```

### Isolation levels

SQL provides isolation levels to handle concurrent transactions safely. Each isolation level determines which read anomalies are allowed:

|Isolation Level|Dirty Read|Non-repeatable Read|Phantom Read|
|---------------|----------|-------------------|------------|
|Read Uncommitted|Allowed|Allowed|Allowed|
|Read Committed|Prevented|Allowed|Allowed|
|Repeatable Read|Prevented|Prevented|Allowed*|
|Serializable|Prevented|Prevented|Prevented

> **Note:**  
> In PostgreSQL, `READ UNCOMMITTED` behaves the same as `READ COMMITTED`.  
> Dirty reads are not possible in PostgreSQL.

\* According to the SQL standard, phantom reads may still occur in `REPEATABLE READ`.


You can set the isolation level like this:

````sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
````

**Why not always use SERIALIZABLE?**

At first glance, it may seem logical to always use the SERIALIZABLE isolation level, since it prevents all read anomalies. However, stronger isolation comes with important trade-offs.

Choosing an isolation level is a balance between data correctness, performance, and concurrency:
- Higher isolation → stronger guarantees, but lower concurrency and performance
- Lower isolation → better performance and scalability, but more tolerance for anomalies

In practice, the right isolation level depends on the type of workload and the consequences of inconsistent reads.

| Isolation Level      | Consistency Guarantees                                                              | Performance & Concurrency                                             | Typical Use Cases                                           |
| -------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------- |
| **READ UNCOMMITTED** | Weakest guarantees. Dirty reads, non-repeatable reads, and phantom reads may occur. | Highest concurrency, lowest overhead.                                 | Rarely used in practice; mainly theoretical.                |
| **READ COMMITTED**   | Prevents dirty reads. Data may change between queries.                              | Good performance and concurrency.                                     | Reporting, dashboards, general CRUD applications.           |
| **REPEATABLE READ**  | Prevents dirty and non-repeatable reads. Phantom reads may still occur.             | Lower concurrency than READ COMMITTED.                                | Consistent reads within a transaction, analytical queries.  |
| **SERIALIZABLE**     | Strongest guarantees. Transactions behave as if executed one after another.         | Lowest concurrency, highest overhead; transactions may need to retry. | Financial transactions, reservations, inventory management. |


## See Transaction Isolation in Action

During class or as homework, explore transaction isolation levels in practice using the following exercise:

[Isolation Levels Exercise](data/isolation_levels/isolation_levels_lab.pdf)
