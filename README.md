# DBMS1: 2025-08-09

## ALTER TABLE
- used to add, delete, or modify columns in an existing table.

### Adding a Column
**EXAMPLE:** Add the column `department` to the `courses` table.
```sql
ALTER TABLE `courses`
ADD `department` varchar(10);
```

### Removing a Column
EXAMPLE: Remove the column `category` from the `courses` table.
```sql
ALTER TABLE `courses`
DROP COLUMN `category`;
```
### Renaming / Modifying Data Type of a Column
**EXAMPLE:** Rename the column `department` to `department_code` in the `courses` table:
```sql
ALTER TABLE `courses`
CHANGE COLUMN `department` `department_code` varchar(255);
```

---

## JOIN
- combines rows from two or more tables based on a related column between them, allowing you to retrieve related data in a single query.

### Syntax
```sql
SELECT [table1.column1, table1.column2, table2.column3, ...]
FROM table1
JOIN table2 ON table1.foreign_column = table2.primary_column
WHERE [condition]
```

### JOIN EXAMPLE 1:
Get all columns of sections under the course with a code of "BSCS".
#### Code:
```sql
SELECT `sections`.* FROM `sections`
JOIN `courses` ON `sections`.`course_id` = `courses`.`id`
WHERE `courses`.`code` = "BSCS";
```

#### Output:
| id | course_id | level | name |
|:--:|:---------:|:-----:|:----:|
| 3  |     1     |   1   |  A   |
| 4  |     1     |   1   |  B   |
| 5  |     1     |   2   |  A   |
| 6  |     1     |   2   |  B   |

### JOIN EXAMPLE 2:
Get all the sections of the course with a code of "BSCS",
but with the following format: "BSCS 1A"

#### Output
| section |
|:-------:|
| BSCS 1A |
| BSCS 1B |
| BSCS 2A |
| BSCS 2B |

#### Code
- The `CONCAT()` function is used to concatenate or combine column values.
- The `AS` keyword is used to assign temporary name or alias to column in the result.
```sql
SELECT CONCAT(`courses`.`code`, " ", `sections`.`level`, `sections`.`name`) AS `section`
FROM `sections`
JOIN `courses` ON `sections`.`course_id` = `courses`.`id`
WHERE `courses`.`code` = "BSCS";
```

### JOIN EXAMPLE 3:
Get all the subject loads of each instructor.

#### Output

| instructor       | subject                                 | units | section |
|------------------|-----------------------------------------|-------|---------|
| Mr. Warren Peace | IT 6202 - Database Management System 1  | 3/1   | ACT 2A  |
| Mr. Warren Peace | ITE 6201 - Data Structures & Algorithms | 3/1   | BSCS 2A |
| Mr. Warren Peace | IT 6202 - Database Management System 1  | 3/1   | BSCS 2B |
| Mr. Sam Ting     | ITE 6102 - Computer Programming 1       | 4/1   | BSCS 1A |
| ...              | ...                                     | ...   | ...     |

### Code
- The `ORDER BY` clause is used to sort the result.
```sql
SELECT
    CONCAT(`instructors`.`title`, " ", `instructors`.`firstname`, " ", `instructors`.`lastname`) AS `instructor`,
    
    CONCAT(`subjects`.`code`, " - ", `subjects`.`description`) AS `subject`,

    CONCAT(`subjects`.`lec_units`, "/", `subjects`.`lab_units`) AS `units`,

    CONCAT(`courses`.`code`, " ", `sections`.`level`, `sections`.`name`) AS `section`

FROM `subject_loads`
    
JOIN `instructors` ON `subject_loads`.`instructor_id` = `instructors`.`id`
JOIN `subjects` ON `subject_loads`.`subject_id` = `subjects`.`id`
JOIN `sections` ON `subject_loads`.`section_id` = `sections`.`id`
JOIN `courses`  ON `sections`.`course_id` = `courses`.`id`

ORDER BY `instructors`.`firstname` DESC, `section`;
```
---

## COUNT()
- returns the number of rows that matches a specified criterion

### Example
Count all subjects.

#### Code:
```sql
SELECT COUNT(*) AS `total_subjects` FROM `subjects`;
```

#### Output:

| total_subjects |
|:--------------:|
|       13       |



---
## MIN() AND MAX()
- `MIN()` function returns the smallest value of the selected column.
- `MAX()` function returns the largest value of the selected column.

### Min() Example
Determine the minimum `lec_units` in the `subjects` table.

#### Code:
```sql
SELECT MIN(`lec_units`) AS `minimum_lec_units` FROM `subjects`;
```

#### Output:
| minimum_lec_units |
|:-----------------:|
|         3         |


### Max() Example
Determine the maximum `lab_units` in the `subjects` table.

#### Code:
```sql
SELECT MAX(`lab_units`) AS `maximum_lab_units` FROM `subjects`;
```

#### Output:
| maximum_lab_units |
|:-----------------:|
|         1         |

---

## SUM() and AVG()
- `SUM()` function returns the total sum of a numeric column.
- `AVG()` function returns the average value of a numeric column.

### SUM() Example
Determine the sum of `lec_units` in the `subjects` table.

#### Code:
```sql
SELECT SUM(`lec_units`) AS `total_lec_units` FROM `subjects`;
```

#### Output:
| total_lec_units |
|:---------------:|
|       40        |

### AVG() Example
Determine the average of `lec_units` in the `subjects` table.

#### Code:
```sql
SELECT AVG(`lec_units`) AS `average_lec_units` FROM `subjects`;
```

#### Output:
| average_lec_units |
|:-----------------:|
|      3.0769       |

---

## GROUP BY
- groups rows that have the same values into summary rows
- often used with aggregate functions (`COUNT()`, `MAX()`, `MIN()`, `SUM()`, `AVG()`) to group the result-set by one or more columns.

### Example
Summarize the total lec_units of each instructor.

#### Output
| instructor       | total_lec_units |
|:-----------------|:---------------:|
| Mr. Warren Peace |        9        |
| Mr. Sam Ting     |        8        |
| Dr. Justin Case  |        6        |
| ...              |       ...       |

#### Code
```sql
SELECT
    CONCAT(`instructors`.`title`, " ", `instructors`.`firstname`, " ", `instructors`.`lastname`) AS `instructor`,

    SUM(`subjects`.`lec_units`) AS `total_lec_units`

FROM `subject_loads`
JOIN `instructors` ON `subject_loads`.`instructor_id` = `instructors`.`id`
JOIN `subjects` ON `subject_loads`.`subject_id` = `subjects`.`id`

GROUP BY `instructor`

ORDER BY `instructors`.`firstname` DESC;
```
---

## LIKE
- used in a `WHERE` clause to search for a specified pattern in a column.
- the percent sign `%` represents zero, one, or multiple characters
- the underscore sign `_` represents one, single character

### Examples:
#### Display all columns of instructors whose firstname has the word "in".
#### Code:
```sql
SELECT * FROM `instructors` WHERE `firstname` LIKE '%in%';
```

#### Display all columns of courses with a code that begins with any character followed by "SCS"
##### Code:
```sql
SELECT * FROM `courses` WHERE `code` LIKE '_SCS';
```

---

## IN
- allows you to specify multiple values in a WHERE clause

### Example
#### Display all columns of subjects with a code of "ITE 6201" or "GE 6103"
#### Code:
```sql
SELECT * FROM subjects
WHERE `code` IN ('ITE 6201', 'GE 6103');
```

---

## BETWEEN
- selects values within a given range

### Example
#### Display all columns of subjects which has an id of 1 to 5.
#### Code:
```sql
SELECT * FROM `subjects`
WHERE `id` BETWEEN 1 AND 5;
```