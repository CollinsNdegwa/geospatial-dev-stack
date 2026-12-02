# SQLBolt Lessons 7–12 Notes

## Joins & NULLs (Lessons 7–8)
* Use `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, or `FULL JOIN` with `ON table1.col = table2.col` to combine related tables.
* Check missing values with `WHERE column IS NULL` or `WHERE column IS NOT NULL`.

## Expressions & Aliases (`AS`) (Lesson 9)
* Use `AS` to give temporary output column names, expression names, or short table nicknames inside a single query:
  ```sql
  SELECT col_expression AS alias_name
  FROM some_table AS t
  INNER JOIN other_table AS o
    ON t.id = o.ref_id;
