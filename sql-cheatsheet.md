# SQL Cheat Sheet — Practical Exam

> SELECT, UPDATE, DELETE patterns. No DDL.

## SELECT basics

```sql
SELECT * FROM students;
SELECT name, age FROM students;
SELECT name AS full_name FROM students;
SELECT DISTINCT city FROM students;
```

## WHERE

```sql
SELECT * FROM students WHERE age >= 18;
SELECT * FROM students WHERE city = 'Budapest';
SELECT * FROM students WHERE age BETWEEN 18 AND 25;
SELECT * FROM students WHERE city IN ('Budapest', 'Pécs', 'Debrecen');
SELECT * FROM students WHERE name LIKE 'A%';      -- starts with A
SELECT * FROM students WHERE name LIKE '%a';      -- ends with a
SELECT * FROM students WHERE name LIKE '%an%';    -- contains 'an'
SELECT * FROM students WHERE name LIKE '_anna';   -- _ = single char
SELECT * FROM students WHERE grade IS NULL;
SELECT * FROM students WHERE grade IS NOT NULL;

-- combining
SELECT * FROM students
WHERE age >= 18 AND (city = 'Budapest' OR city = 'Pécs');

SELECT * FROM students WHERE NOT (age < 18);
```

## ORDER BY

```sql
SELECT * FROM students ORDER BY age;              -- ASC default
SELECT * FROM students ORDER BY age DESC;
SELECT * FROM students ORDER BY city ASC, age DESC;
```

## LIMIT (MySQL/SQLite) vs TOP (MS SQL Server)

```sql
-- MySQL / SQLite / PostgreSQL
SELECT * FROM students ORDER BY grade DESC LIMIT 5;
SELECT * FROM students LIMIT 10 OFFSET 20;        -- skip 20, take 10

-- MS SQL Server
SELECT TOP 5 * FROM students ORDER BY grade DESC;
```

---

## Aggregate functions

```sql
SELECT COUNT(*) FROM students;
SELECT COUNT(grade) FROM students;       -- ignores NULL
SELECT COUNT(DISTINCT city) FROM students;
SELECT SUM(price) FROM orders;
SELECT AVG(grade) FROM students;
SELECT MIN(age), MAX(age) FROM students;
```

### GROUP BY

```sql
-- count students per city
SELECT city, COUNT(*) AS cnt
FROM students
GROUP BY city;

-- average grade per class
SELECT class_id, AVG(grade) AS avg_grade
FROM students
GROUP BY class_id
ORDER BY avg_grade DESC;
```

### HAVING (filter on aggregate)
> WHERE filters rows before grouping; HAVING filters after.

```sql
SELECT city, COUNT(*) AS cnt
FROM students
GROUP BY city
HAVING COUNT(*) > 5;

-- combine WHERE + GROUP BY + HAVING
SELECT city, AVG(grade) AS avg_g
FROM students
WHERE age >= 16
GROUP BY city
HAVING AVG(grade) >= 4.0
ORDER BY avg_g DESC;
```

---

## JOINs ⭐

Tables for examples:
- `students(id, name, class_id)`
- `classes(id, name, teacher)`

```sql
-- INNER JOIN: only matching rows
SELECT s.name, c.name AS class
FROM students s
INNER JOIN classes c ON s.class_id = c.id;

-- LEFT JOIN: all students, NULL if no class
SELECT s.name, c.name AS class
FROM students s
LEFT JOIN classes c ON s.class_id = c.id;

-- RIGHT JOIN: all classes, NULL if no students
SELECT s.name, c.name
FROM students s
RIGHT JOIN classes c ON s.class_id = c.id;

-- multiple joins
SELECT s.name, c.name, t.name AS teacher
FROM students s
JOIN classes c ON s.class_id = c.id
JOIN teachers t ON c.teacher_id = t.id;
```

### JOIN + aggregate (classic exam question)

```sql
-- how many students in each class
SELECT c.name, COUNT(s.id) AS student_count
FROM classes c
LEFT JOIN students s ON s.class_id = c.id
GROUP BY c.id, c.name
ORDER BY student_count DESC;
```

---

## Subqueries

```sql
-- students older than average
SELECT name, age
FROM students
WHERE age > (SELECT AVG(age) FROM students);

-- students in the largest class
SELECT name FROM students
WHERE class_id = (
    SELECT class_id FROM students
    GROUP BY class_id
    ORDER BY COUNT(*) DESC
    LIMIT 1
);

-- IN with subquery
SELECT name FROM students
WHERE class_id IN (SELECT id FROM classes WHERE teacher = 'Kovács');

-- EXISTS
SELECT name FROM students s
WHERE EXISTS (
    SELECT 1 FROM grades g WHERE g.student_id = s.id AND g.value = 5
);
```

---

## Computed columns + functions

```sql
SELECT name, price, price * 1.27 AS price_with_vat FROM products;
SELECT name, UPPER(name) AS upper_name FROM students;
SELECT name, LENGTH(name) AS len FROM students;
SELECT CONCAT(first_name, ' ', last_name) AS full FROM users;

-- NULL handling
SELECT IFNULL(grade, 0) FROM students;       -- MySQL
SELECT ISNULL(grade, 0) FROM students;       -- MS SQL
SELECT COALESCE(grade, 0) FROM students;     -- universal
```

### Dates (MySQL)
```sql
SELECT YEAR(birth_date), MONTH(birth_date) FROM students;
SELECT * FROM orders WHERE order_date >= '2024-01-01';
SELECT DATEDIFF(NOW(), birth_date) / 365 AS age FROM students;
```

---

## UPDATE ⭐ (always use WHERE!)

```sql
-- single row
UPDATE students SET grade = 5 WHERE id = 7;

-- multiple columns
UPDATE students
SET grade = 4, city = 'Budapest'
WHERE id = 7;

-- conditional update
UPDATE products
SET price = price * 1.1
WHERE category = 'electronics';

-- update with subquery
UPDATE students
SET class_id = (SELECT id FROM classes WHERE name = '12.A')
WHERE name = 'Anna Kovács';
```

> ⚠️ **Without WHERE, UPDATE changes every row.** Always double-check.

---

## DELETE ⭐ (always use WHERE!)

```sql
DELETE FROM students WHERE id = 7;
DELETE FROM students WHERE grade IS NULL;
DELETE FROM students WHERE age < 14;

-- delete with subquery
DELETE FROM students
WHERE class_id IN (SELECT id FROM classes WHERE name LIKE 'Old%');
```

> ⚠️ **`DELETE FROM students;` deletes everything.** Use WHERE.

---

## INSERT (in case it's there)

```sql
INSERT INTO students (name, age, city)
VALUES ('Anna', 17, 'Pécs');

-- multiple rows
INSERT INTO students (name, age) VALUES
    ('Anna', 17),
    ('Béla', 18),
    ('Cili', 16);
```

---

## Order of execution / writing

When writing a complex query, follow this order:

```sql
SELECT   columns                  -- 5
FROM     table1                   -- 1
JOIN     table2 ON ...            -- 2
WHERE    row_filter               -- 3
GROUP BY column                   -- 4
HAVING   group_filter             -- 6
ORDER BY column                   -- 7
LIMIT    n;                       -- 8
```

---

## Common exam patterns

### "How many X per Y, sorted descending"
```sql
SELECT category, COUNT(*) AS cnt
FROM products
GROUP BY category
ORDER BY cnt DESC;
```

### "Find the X with the highest Y"
```sql
SELECT * FROM products
ORDER BY price DESC
LIMIT 1;
```

### "List names and their related Y"
```sql
SELECT s.name, c.name AS class_name
FROM students s
JOIN classes c ON s.class_id = c.id;
```

### "Who has no related Y"
```sql
SELECT s.name FROM students s
LEFT JOIN grades g ON g.student_id = s.id
WHERE g.id IS NULL;
```

### "Average per group, only groups above threshold"
```sql
SELECT class_id, AVG(grade) AS avg_g
FROM students
GROUP BY class_id
HAVING AVG(grade) >= 4.0;
```

### "Top N in each group" (a bit advanced)
```sql
-- MySQL 8+ / SQL Server / PostgreSQL
SELECT * FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY class_id ORDER BY grade DESC) AS rn
    FROM students
) t
WHERE rn <= 3;
```

---

## Quick syntax differences

| | MySQL | MS SQL Server | SQLite |
|---|---|---|---|
| Limit | `LIMIT 10` | `TOP 10` | `LIMIT 10` |
| String concat | `CONCAT(a,b)` | `a + b` | `a \|\| b` |
| Null default | `IFNULL` | `ISNULL` | `IFNULL` |
| Auto increment | `AUTO_INCREMENT` | `IDENTITY` | `AUTOINCREMENT` |
| String quote | `'text'` | `'text'` | `'text'` |
