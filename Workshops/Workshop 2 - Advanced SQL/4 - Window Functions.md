# Window Functions

In a regular SQL query, expressions in the SELECT clause typically calculate values using data from the current row. Aggregate functions, on the other hand, calculate values using multiple rows but combine those rows into a single result row per group.

Window functions combine aspects of both approaches. They allow a value to be calculated for each individual row using data from a set of related rows, without combining those rows into a single result row.

This makes it possible to compare an individual row with other rows, calculate running totals, determine rankings, or calculate moving averages.

### Data source

Throughout this section, we will use the `student_results` view, which is already available in the university database.

This view combines data from the `results`, `enrollments`, and `courses` tables. It also filters out non-numeric grades and converts the remaining grades to the numeric data type. This is a practical application of a view: it hides the complexity of joins, filtering, and data type conversions, allowing us to focus on analysing the data using window functions.

## 1. Window Function Syntax

A window function uses the `OVER` clause to define the context in which it operates.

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

### Understanding the concept

Consider the following simplified subset of data from the `student_results` view.

**View: `student_results` (subset)**

|student_id|	course_name|	grade|
|----------|-------------|-------:|
|101|	Python	|8|
|102|	Python	|6|
|103|	Python	|7|
|104|	Databases	|9|
|105|	Databases	|7|


Using a regular aggregate function in combination with `GROUP BY`, we can calculate the average grade for each course:

```sql
SELECT course_name,
       AVG(grade) AS course_avg
FROM student_results
GROUP BY course_name;
```

The result for the example data is:

| course_name | course_avg |
|---|---:|
| Python | 7 |
| Databases | 8 |

However, suppose we want to retrieve each student's individual grade alongside the average grade for the corresponding grade.

When using `GROUP BY`, the individual rows are combined into a single result row per group. As a result, the individual student details are no longer available in the result set.

A window function provides a solution to this problem:

```sql
SELECT student_id,
       course_name,
       grade,
       AVG(grade) OVER (
           PARTITION BY course_name
       ) AS course_avg
FROM student_results;
```

The result for the example data is:

| student_id | course_name | grade | course_avg |
|---|---|---:|---:|
| 101 | Python | 8 | 7 |
| 102 | Python | 6 | 7 |
| 103 | Python | 7 | 7 |
| 104 | Databases | 9 | 8 |
| 105 | Databases | 7 | 8 |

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

▶️ [Explore the interactive average example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-course-average.html)
&nbsp;


## 2. Calculating a Moving Average

A moving average calculates the average of a limited number of consecutive values. As the current row changes, the set of rows used in the calculation changes as well.

Using the `student_results` view, we can calculate a moving average of the three most recent grades for each student.

```sql
SELECT student_id,
       academic_year,
       course_name,
       grade,
       ROUND(AVG(grade) OVER (
           PARTITION BY student_id
           ORDER BY academic_year, result_id
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ), 2) AS moving_avg
FROM student_results
ORDER BY student_id, academic_year, result_id;
```

### Understanding the OVER clause

- **PARTITION BY student_id** — Creates a separate partition for each student.
- **ORDER BY academic_year, result_id** — Defines the logical order of the rows within each partition.
- **ROWS BETWEEN 2 PRECEDING AND CURRENT ROW** — Defines a window frame containing the current row and up to two preceding rows.

For the first two rows within each partition, fewer than three rows are available. The average is therefore calculated using only the available rows.

▶️ [Explore the interactive moving average example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-moving-average.html)

## 3. Ranking Students Within a Course

The `RANK()` window function assigns a rank to each row based on the ordering defined within its partition.

Using the `student_results` view, we can rank students within each course based on their grades, with the highest grade receiving rank 1.

````sql
SELECT student_id,
       course_name,
       grade,
       RANK() OVER (
           PARTITION BY course_id
           ORDER BY grade DESC
       ) AS student_rank
FROM student_results
ORDER BY course_name, student_rank, student_id;
````

### Understanding the OVER clause

- **PARTITION BY course_id** — Creates a separate partition for each course. The ranking starts at 1 within each partition.
- **ORDER BY grade DESC** — Defines the logical order of the rows within each partition, with the highest grade receiving rank 1.

Unlike `AVG()`, the `RANK()` function does not use the window frame. Instead, it determines the rank of the current row based on its position within the ordered partition. Rows with identical grades receive the same rank. Subsequent ranks are adjusted accordingly, which may result in gaps in the ranking.

▶️ [Explore the interactive ranking example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-course-ranking.html)


### Comparing Ranking Functions

In the previous example, we used `RANK()` to rank students within each course based on their grades. Students with identical grades received the same rank, which resulted in gaps in the ranking.

SQL provides two additional window functions for assigning positions to rows within an ordered partition: `DENSE_RANK()` and `ROW_NUMBER()`.

All three functions operate on an ordered partition. In the following descriptions, 'value(s)' refer to the values used in the ORDER BY clause.

|Function|How is the value calculated?|
|--------|----------------------------|
|RANK()|	1 + the number of preceding rows with a different value|
|DENSE_RANK()|	1 + the number of distinct preceding values, excluding the current value|
|ROW_NUMBER()|	1 + the total number of preceding rows|

To understand these differences, we will extend the previous query to include all three functions and compare their results.

```sql
SELECT student_id,
       course_name,
       grade,
       RANK() OVER (
           PARTITION BY course_id
           ORDER BY grade DESC
       ) AS student_rank,
       DENSE_RANK() OVER (
           PARTITION BY course_id
           ORDER BY grade DESC
       ) AS dense_rank,
       ROW_NUMBER() OVER (
           PARTITION BY course_id
           ORDER BY grade DESC
       ) AS row_number
FROM student_results
ORDER BY course_name, row_number;
```
&nbsp;

▶️ [Explore the interactive compare ranking example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-ranking-comparison.html)

## 4. Calculating a Running Count

A running count calculates the cumulative number of rows within an ordered partition. As the current row moves forward, the window frame grows to include additional rows.

Using the `student_results` view, we can calculate how many numeric results each student has obtained up to and including the current result.

```sql
SELECT student_id,
       academic_year,
       course_name,
       grade,
       COUNT(*) OVER (
           PARTITION BY student_id
           ORDER BY academic_year, result_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_count
FROM student_results
ORDER BY student_id, academic_year, result_id;
```

### Understanding the OVER clause

- **PARTITION BY student_id** — Creates a separate partition for each student.
- **ORDER BY academic_year, result_id** — Defines the logical order of the rows within each partition.
- **ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW** — Defines a window frame containing all rows from the beginning of the partition up to and including the current row.

▶️ [Explore the interactive running count example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-running-count.html)

### Comparing window frames
Unlike the moving average example, where the window frame contains a maximum of three rows, the running count uses a window frame that grows as the current row moves forward.

<p>
Moving average — sliding window frame<br/>
<img src="data/img/moving-average-sliding-window-frame.svg" alt="Moving average - Sliding window frame" width="600"><br/>
<sub>
  <img src="data/img/current-row.svg" width="12" height="12" />&nbsp;Current row&nbsp;&nbsp;<img src="data/img/window-frame.svg" width="12" height="12" />&nbsp;Other rows in the window frame
</sub>
</p>

<p>
Running count — growing window frame<br/>
<img src="data/img/running-count-growing-window-frame.svg" alt="Moving average - Sliding window frame" width="600"><br/>
<sub>
  <img src="data/img/current-row.svg" width="12" height="12" />&nbsp;Current row&nbsp;&nbsp;<img src="data/img/window-frame.svg" width="12" height="12" />&nbsp;Other rows in the window frame
</sub>
</p>


&nbsp;

## 5. Retrieving the First and Last Values

The `FIRST_VALUE()` and `LAST_VALUE()` window functions retrieve the value of an expression from the first and last row of the window frame, respectively.

Using the student_results view, we can retrieve the first and last grade of each student alongside their individual grades.


````sql
SELECT student_id,
       academic_year,
       course_name,
       grade,
       FIRST_VALUE(grade) OVER w AS first_grade,
       LAST_VALUE(grade) OVER w AS last_grade
FROM student_results
WINDOW w AS (
    PARTITION BY student_id
    ORDER BY academic_year, result_id
    ROWS BETWEEN UNBOUNDED PRECEDING
             AND UNBOUNDED FOLLOWING
)
ORDER BY student_id, academic_year, result_id;
````

### Understanding the OVER clause
- **PARTITION BY student_id** — Creates a separate partition for each student.
- **ORDER BY academic_year, result_id** — Defines the logical order of the rows within each partition.
- **ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING** — Defines a window frame containing all rows within the partition, regardless of the position of the current row.
Unlike the moving average and running count examples, the window frame remains unchanged as the current row moves forward.

### Understanding named windows
When multiple window functions use the same window definition, the `WINDOW` clause allows us to define it once and reference it by name.

In this example, both `FIRST_VALUE()` and `LAST_VALUE()` reference the named window `w`.


▶️ [Explore the interactive first-last example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-first-last.html)

&nbsp;


&nbsp;

## 6. Dividing Student Results into Quartiles

The `NTILE(n)` window function divides the rows within an ordered partition into a specified number of groups of approximately equal size. Each row is assigned a group number, starting at 1.

Using `NTILE(4)`, we can divide student results within each course into four groups, also known as quartile groups, based on their grades.

````sql
SELECT student_id,
       course_name,
       grade,
       NTILE(4) OVER (
           PARTITION BY course_id
           ORDER BY grade DESC, result_id
       ) AS grade_quartile
FROM student_results
ORDER BY course_name, grade_quartile, grade DESC, result_id;
````

### Understanding the OVER clause
- **PARTITION BY course_id** — Creates a separate partition for each course.
- **ORDER BY grade DESC, result_id** — Defines the logical order of the rows within each partition, placing the highest grades first. The result_id ensures a deterministic order when grades are identical.

The argument passed to NTILE() determines the number of groups. In this example, NTILE(4) divides each partition into four groups, provided that at least four rows are available.

Like RANK(), DENSE_RANK() and ROW_NUMBER(), the NTILE() function does not use the window frame.

### Handling unequal group sizes
When the number of rows cannot be divided equally by the number of groups, the additional rows are distributed among the first groups.

|Number of rows|	Group 1|	Group 2|	Group 3|	Group 4|
|--------------|-----------|-----------|-----------|-----------|
|8|	2|	2|	2|	2|
|9|	3|	2|	2|	2|
|10|	3|	3|	2|	2|
|11|	3|	3|	3|	2|
|12|	3|	3|	3|	3|

### Handling identical values
Unlike RANK() and DENSE_RANK(), the NTILE() function does not guarantee that rows with identical values are assigned to the same group. Its primary purpose is to distribute rows into groups of approximately equal size.

▶️ [Explore the interactive n-tile example](https://hogeschool.github.io/Data-Technologies-public/Workshops/Workshop%202%20-%20Advanced%20SQL/data/interactive/window-ntile.html)

&nbsp;
# When to Use Window Functions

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
