# Common Table Expressions

Common Table Expressions (CTEs), introduced using the `WITH` clause, are a powerful feature in SQL that improve query structure, readability, and performance. CTEs allow temporary result sets to be referenced multiple times within a query, making them useful for **breaking down complex queries**, handling **recursive operations**, and improving **maintainability**.

&nbsp;

A **Common Table Expression (CTE)** is essentially a temporary named result set that exists for the duration of a query.

## Basic syntax

````sql
WITH cte_name AS (
    SELECT column_names FROM table_name WHERE condition
)
SELECT * FROM cte_name;
````

CTEs provide a **cleaner alternative** to subqueries, improving readability and reusability.

&nbsp;

## Benefits of Using CTEs

- **Improves Readability**: Simplifies complex queries by breaking them into logical parts.
- **Enhances Performance**: Reduces redundant calculations by reusing temporary results.
- **Supports Recursion**: Enables hierarchical queries, such as organizational structures.

&nbsp;

### Simple data extraction
Let's learn by example. We will retrieve all students enrolled in courses.

````sql
WITH enrolled_students AS (
    SELECT student_id, course_id, academic_year FROM enrollments
)
SELECT * FROM enrolled_students WHERE academic_year = 2025;
````

&nbsp;

### Using CTEs for Aggregation
Finding the average course credits per department:

```sql
WITH department_credits AS (
    SELECT department, AVG(credits) AS avg_credits
    FROM courses
    GROUP BY department
)
SELECT * FROM department_credits;
```

&nbsp;

### Multiple CTEs in one query
CTEs can also be **stacked**, allowing independent calculations.

````sql
WITH active_courses AS (
    SELECT id, name FROM courses WHERE active = true
), 
recent_enrollments AS (
    SELECT student_id, course_id FROM enrollments WHERE academic_year = 2024
)
SELECT * FROM active_courses ac 
JOIN recent_enrollments re ON ac.id = re.course_id;
````

&nbsp;

## Recursive CTEs for hierarchical data

Recursive queries are particularly useful for **organizational hierarchies**, **course prerequisites**, and **nested relationships**.

The university dataset has a table for course prerequisites.
This table is: ```course_dependencies```, which stores prerequisite relationships between courses.

What if we need to find course prerequisites recursively? We could use:

````sql
WITH RECURSIVE course_tree AS (
    -- Anchor query: Start with the target course
    SELECT course_id, prerequisite_id, 1 AS level FROM course_dependencies WHERE course_id = 76
    
    UNION ALL
    
    -- Recursive query: Find dependencies of prerequisites
    SELECT cd.course_id, cd.prerequisite_id, ct.level + 1 
    FROM course_dependencies cd
    JOIN course_tree ct ON cd.course_id = ct.prerequisite_id
)
SELECT * FROM course_tree;
````
The anchor query defines the starting set of rows.\
The recursive query repeatedly builds on the previous result by joining with the CTE itself.\
The recursion terminates when the recursive query returns an empty result set.

![alt text](data/img/Recursive_CTE_Course_Prerequisite_Flow.png "Recursive CTE Flow")

### Understanding the execution of a recursive CTE

Although a recursive CTE is defined recursively, PostgreSQL evaluates it iteratively.

For a recursive CTE using `UNION ALL`, the evaluation process can be illustrated using the following pseudocode:

```python
working_table = execute_anchor_query()
result = working_table.copy()

while working_table:
    new_rows = execute_recursive_query(working_table)
    result.extend(new_rows)
    working_table = new_rows

return result
```

The `working_table` contains the rows produced by the most recent iteration, whereas `result` contains all rows accumulated so far.

During each iteration, the recursive query uses the current working table as input. The newly produced rows replace the contents of the working table and are appended to the accumulated result. The process terminates when the working table becomes empty.

&nbsp;

### Define a view from this recursive CTE

When we make the CTE more generic by factoring out the specific target course we can create a view from it.

```sql
CREATE VIEW course_hierarchy as  (
    WITH RECURSIVE course_tree AS (
        
    -- anchor: start for every course as root
    SELECT course_id AS root_course_id, course_id, prerequisite_id, 1 AS level
    FROM course_dependencies

    UNION ALL

    -- Recursive query
    SELECT ct.root_course_id, cd.course_id, cd.prerequisite_id, ct.level + 1
    FROM course_dependencies cd
    JOIN course_tree ct ON cd.course_id = ct.prerequisite_id
    )
    SELECT * FROM course_tree
);
```
The view can be queried as follows:

```sql
SELECT *
FROM course_hierarchy
WHERE root_course_id = 76;
```

▶️ [Explore the interactive recursive CTE example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/recursive-cte.html)

## Aggregation & Statistical Computations

What if we want to calculate the average grade per student using CTEs for a cleaner logic, we could use:

````sql
WITH student_grades AS (
    SELECT enrollment_id, AVG(grade) AS avg_grade FROM results GROUP BY enrollment_id
)
SELECT * FROM student_grades WHERE avg_grade > 3.0;
````

&nbsp;
&nbsp;