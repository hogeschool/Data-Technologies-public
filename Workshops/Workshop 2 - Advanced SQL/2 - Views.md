# Views

A view in SQL is a **virtual table** that is based on the result of a query. Unlike physical tables, views do not store data themselves; instead, they dynamically retrieve data from underlying tables whenever queried. Views help simplify complex queries, enhance security, and improve data abstraction.

## Why use views?

- **Simplify complex queries** by storing reusable logic.
- **Enhance security** by restricting access to sensitive data.
- **Improve maintainability** by abstracting database structure.

&nbsp;

## SQL `VIEW` Syntax

Unlike a table, a view does not store data physically. The database system only stores the view’s definition.
When you query data from a view, the database system executes the query to retrieve data from the underlying tables.

### Creating

To create a new view, you use the `CREATE VIEW` statement.

```sql
CREATE [OR REPLACE] VIEW view_name AS
-- view-defining query
SELECT columns FROM table_name WHERE condition;
```

To create a view, use the `CREATE VIEW` statement followed by the name of the view and the `AS` keyword.
The query following `AS` is called the view-defining query. It specifies the data exposed by the view and can retrieve data from one or more tables or other views.

The optional `OR REPLACE` clause allows an existing view definition to be replaced.

> [!NOTE]
> A regular view does not store its query results. When a view is queried, the database engine uses the stored view definition to retrieve data from the underlying tables. 
> Changes to the underlying data are therefore reflected in subsequent queries against the view.

&nbsp;

Let's create a view for student enrollments

```sql
CREATE VIEW student_enrollments AS
SELECT s.id, s.first_name, s.last_name, c.name AS course_name, e.academic_year
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id;
```

The above query will create a `VIEW` in our database that we can now access via a regular query:

```sql
SELECT * FROM student_enrollments WHERE academic_year = 2024;
```

&nbsp;

### Modifying a view definition

To modify an existing view definition, you can use the `CREATE OR REPLACE VIEW` statement.

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT columns FROM table_name WHERE condition;
```

The `CREATE OR REPLACE VIEW` statement creates a view if it does not exist or replaces its existing definition.

In PostgreSQL, replacing a view definition is subject to the following compatibility requirements:

- Existing column names must remain unchanged.
- Existing column data types must remain unchanged.
- The order of existing columns must remain unchanged.
- Additional columns may be appended to the end of the existing column structure.

The underlying query may be modified, provided that these requirements are satisfied.

For example, the following statement modifies the `student_enrollments` view by adding the student `email` and `city` columns:

```sql
CREATE OR REPLACE VIEW student_enrollments AS
SELECT
    s.id,
    s.first_name,
    s.last_name,
    c.name AS course_name,
    e.academic_year,
    s.email,
    s.city
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id;
```

The new columns are appended to the existing column structure.

After modifying the view definition, we can query the view using the newly available `city` column:

```sql
SELECT *
FROM student_enrollments
WHERE city = 'Amsterdam';
```

#### Incompatible changes

Changes that are incompatible with the existing column structure, such as removing columns, changing their data types, or changing their order, cannot be performed using `CREATE OR REPLACE VIEW`.

Such changes may require dropping the existing view using `DROP VIEW` and creating a new view using `CREATE VIEW`.

When dropping a view, dependencies on the view and previously granted access privileges must be taken into account.

Source: [PostgreSQL Documentation – CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)

&nbsp;

### Deleting

To remove a view from the database, you use the `DROP VIEW` statement with the following syntax:

```sql
DROP VIEW IF EXISTS view_name;
```

We start by specifying the name of the view (`view_name`) we want to remove after the `DROP VIEW` keywords.
You could also add the `IF EXISTS` option to conditionally drop a view only if it exists. If you don't use the `IF EXISTS` option, and the view does not exists; the databsae system will issue an error. 

> [!NOTE]
> The `DROP VIEW` statement deletes the view only, it does not remove the tables.

The following query uses the `DROP VIEW` statement to drop the `student_enrollments` view from the database:

```sql
DROP VIEW IF EXISTS student_enrollments;
```

&nbsp;



## Example and exercises

Views can contain any form of `SELECT` queries, which means they can also contain complexer queries:

```sql
CREATE VIEW course_statistics AS
SELECT c.name AS course_name, c.department, COUNT(e.id) AS total_enrollments
FROM courses c
LEFT JOIN enrollments e ON c.id = e.course_id
GROUP BY c.id;
```

The above `VIEW` can be used to query `course_statistics` based on course enrollment count.

1. Can you come up with a query to get only the `course_statics` data for courses with a `total_enrollments` of 50 or more?
2. Create a view that shows students who enrolled before 2023. Include first name, last name, and enrollment date.
3. Update the view you just created to include the `email` of the student.
4. Run some query's on the new view.
5. Remove the view you created, use `IF EXISTS` on it.

&nbsp;
&nbsp;