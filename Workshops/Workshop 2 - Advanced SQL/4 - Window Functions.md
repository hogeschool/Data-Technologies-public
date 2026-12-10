# Window Functions

In a regular SQL query, expressions in the SELECT clause typically calculate values using data from the current row. Aggregate functions, on the other hand, calculate values using multiple rows but combine those rows into a single result row per group.

Window functions combine aspects of both approaches. They allow a value to be calculated for each individual row using data from a set of related rows, without combining those rows into a single result row.

This makes it possible to compare an individual row with other rows, calculate running totals, determine rankings, or calculate moving averages.

## 1. What are Window Functions?

A window function performs a calculation for the current row based on a set of rows defined by the OVER clause.

Unlike aggregation using GROUP BY, window functions do not reduce the number of rows in the result set. Instead, the calculated value is added to each individual row.

**Syntax**

````sql
SELECT column_name,
       window_function() OVER (
           [PARTITION BY column]
           [ORDER BY column]
           [window_frame]
       )
FROM table_name;
````

The `OVER` clause defines the context in which the window function operates.

- **PARTITION BY**: Defines which rows belong together. Each group of rows is called a partition. If omitted, all rows form a single partition.
- **ORDER BY**: Defines the logical order of rows within each partition.
- **Window frame**: Defines the subset of rows within a partition used for the calculation of the current row. The frame may change as the current row changes.

All three components of the `OVER` clause are optional. If none are specified (`OVER ()`), all rows form a single partition, no ordering is defined, and the window frame covers the entire partition.

The window function is evaluated for each row, using the context defined by the OVER clause.

## Understanding the concept

Consider the following table containing students and their grades for different courses.

**Table: `student_grades`**

| student | course | grade |
|---|---|---:|
| Alice | Python | 8 |
| Bob | Python | 6 |
| Charlie | Python | 7 |
| David | Databases | 9 |
| Emma | Databases | 7 |

Using a regular aggregate function in combination with `GROUP BY`, we can calculate the average grade for each course:

```sql
SELECT course, AVG(grade) AS course_avg
FROM student_grades
GROUP BY course;
```

The result is:

| course | course_avg |
|---|---:|
| Python | 7 |
| Databases | 8 |

However, suppose we want to retrieve each student's individual grade alongside the average grade of the course they are taking.

When using `GROUP BY`, the individual rows are combined into a single result row per group. As a result, the individual student details are no longer available in the result set.

A window function provides a solution to this problem:

```sql
SELECT student,
       course,
       grade,
       AVG(grade) OVER (PARTITION BY course) AS course_avg
FROM student_grades;
```

The result is:

| student | course | grade | course_avg |
|---|---|---:|---:|
| Alice | Python | 8 | 7 |
| Bob | Python | 6 | 7 |
| Charlie | Python | 7 | 7 |
| David | Databases | 9 | 8 |
| Emma | Databases | 7 | 8 |

<p>
<img src="data/img/student_result_window_function.svg"
     alt="Student result window function"
     width="600"><br/>
<sub>
🟦 Python partition&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;🟩 Databases partition<br/>
Each individual row is preserved. The average is calculated using the rows belonging to the same partition.
</sub>
</p>

The `PARTITION BY course` clause divides the rows into partitions based on their course. For each individual row, the window function calculates the average grade using all rows within the same partition.

Unlike the previous query using `GROUP BY`, all individual rows are preserved. Each row is extended with the calculated average grade of its corresponding course.

This illustrates the fundamental concept of window functions: **a window function can calculate a value for the current row using data from other rows, without combining those rows into a single result row.**

▶️ [Explore the interactive moving average example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-moving-average.html)
&nbsp;

## 2. Key Window Functions

### 2.1 Ranking Students by enrollment date

Using `RANK()` to rank students based on when they enrolled:

````sql
SELECT id, first_name, last_name, city, enrolled,
       RANK() OVER (ORDER BY enrolled ASC) AS enrollment_rank
FROM students;
````

*Ranks students by their enrollment date (earliest gets rank 1).*

▶️ [Explore the interactive ranking example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-ranking.html)

&nbsp;

### 2.2 Running Total of Students Enrolled Per City

Using `COUNT()` to calculate a cumulative count of students in each city:

````sql
SELECT id, city, enrolled,
       COUNT(*) OVER (
           PARTITION BY city
           ORDER BY enrolled ASC, id ASC
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM students
ORDER BY city, enrolled, id;
````

*Shows how many students have enrolled in each city over time.*

▶️ [Explore the interactive running total example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-running-total.html)

&nbsp;

### 2.3 Moving Average of Student Grades

Using `AVG()` with rows-based windowing to calculate a moving average of grades:

````sql
SELECT e.student_id,
       r.enrollment_id,
       r.grade,
       AVG(r.grade::numeric) OVER (
           PARTITION BY e.student_id
           ORDER BY r.enrollment_id
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS moving_avg
FROM results r
JOIN enrollments e ON r.enrollment_id = e.id
WHERE r.grade ~ '^[0-9]+(\.[0-9]+)?$';
````

*Calculates a moving average of each student's three most recent numeric grades, excluding non-numeric assessments.*

▶️ [Explore the interactive moving average example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-moving-average.html)

&nbsp;

### 2.4. First & Last Course Taken Per Student

Using `FIRST_VALUE()` and `LAST_VALUE()` to find a student's first and last courses:

````sql
SELECT e.student_id,
       e.academic_year,
       c.name AS course_name,
       FIRST_VALUE(c.name) OVER w AS first_course,
       LAST_VALUE(c.name) OVER w AS last_course
FROM enrollments e
JOIN courses c ON e.course_id = c.id
WINDOW w AS (
    PARTITION BY e.student_id
    ORDER BY e.academic_year ASC, e.id ASC
    ROWS BETWEEN UNBOUNDED PRECEDING
             AND UNBOUNDED FOLLOWING
);
````

*Retrieves the first and last course a student enrolled in.*

▶️ [Explore the interactive running total example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-first-last.html)

&nbsp;


&nbsp;

### 2.5. Percentile Ranking of Courses by Credit Count

Using `NTILE(4)` to split courses into quartiles based on their credits:

````sql
SELECT id, name, department, credits,
       NTILE(4) OVER (ORDER BY credits DESC, id ASC) AS credit_quartile
FROM courses
ORDER BY credits DESC, id ASC;
````

*Divides courses into quartiles, grouping similar ones together.*

▶️ [Explore the interactive quartiles example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-percentile-ranking.html)

&nbsp;
## 3. When to Use Window Functions

Both aggregate functions and window functions allow calculations involving multiple rows. The main difference is how they affect the result set.

| Requirement | SQL technique |
|---|---|
| Calculate a single value for each group | `GROUP BY` |
| Calculate a group average while preserving individual rows | Window function |
| Determine the ranking of individual rows | Window function |
| Calculate a running total | Window function |
| Calculate a moving average | Window function |
| Compare an individual row with other rows in the same partition | Window function |

When defining a window function, consider the following questions:

1. **Partition:** Which rows belong together?
2. **Ordering:** Does the calculation depend on the order of the rows?
3. **Window frame:** Which rows within the partition should be included in the calculation for the current row?

The answers to these questions determine how to construct the `OVER` clause.
