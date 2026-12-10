---
title: "Theory · Summaries, joins and subqueries"
weight: 20
bookToc: true
---

# Unit 4 · Advanced queries: joins, summaries and subqueries

## Unit summary

In the first part of the unit you learnt to query **one** table. But a well-designed database spreads the information over many tables: the student's name is in `STUDENT`, their mark in `ENROLMENT` and the module's name in `MODULE`. Almost no real question at the school can be answered with a single table. This part teaches you to **put back together** what the design separated (joins), to **summarise** many rows into a few (aggregate functions and `GROUP BY`) and to **chain queries** one inside another (subqueries).

The path is cumulative. First a single table is summarised, because grouping is easier to understand without joins in the way. Then tables are combined, first internally (only the rows that match) and then externally (also keeping those that do not match: the group without a tutor, the programme without groups). Next, subqueries are used for questions that need two steps ("who is above the average of their module"). Finally, query **optimisation** is studied with the execution plan.

This is the part that turns SQL into a professional tool: when you finish it you will be able to answer practically any question that the school office, the head of studies or the teaching staff might ask EduGest. In unit 5 you will reuse almost everything from here, because `UPDATE` and `DELETE` accept subqueries.

All the examples run on the **EDUGEST** reference schema with the data for the **2025-26** year loaded with the [project scripts](/guia/proyecto-edugest#4-downloadable-scripts): 5 departments, 12 teachers, 4 programmes, 24 modules, 6 groups, 32 students, 143 enrolments, 24 teaching assignments and 46 absences.

{{< ra "RA4:a,c,d,e,f,g" >}}

### Learning objectives

By the end of this part you will be able to:

- Summarise the contents of a table with aggregate functions, reasoning about how null values affect them.
- Form groups with `GROUP BY` and filter them with `HAVING`, distinguishing their role from that of `WHERE`.
- Combine several tables with inner joins following the path of the foreign keys.
- Decide when a question requires an outer join and write it without cancelling it with a misplaced filter.
- Solve with self-joins the questions in which a table is related to itself.
- Write single-row, multi-row, correlated and `EXISTS` subqueries.
- Obtain and interpret a query's execution plan and apply optimisation criteria.

### Schedule

This part of the unit takes **14 classroom hours** (7 of theory and 7 of practice). Joins
and subqueries are the core of RA4: it is best not to move on until you can write each query
without looking at the notes.

{{< sesiones unidad="T4" horas="14" parte="Summaries, joins and subqueries" >}}
items:
  - {h: 2, tipo: T, t: "Aggregate functions, GROUP BY and HAVING", ref: "§1 and §2 · grouping lab"}
  - {h: 1, tipo: P, t: "Summary queries", ref: "Practical 4.6"}
  - {h: 2, tipo: T, t: "Inner joins: INNER JOIN and several tables", ref: "§3 · joins lab"}
  - {h: 2, tipo: P, t: "Joins step by step", ref: "Practical 4.7"}
  - {h: 1, tipo: T, t: "Outer joins and self-joins", ref: "§4 and §5"}
  - {h: 1, tipo: P, t: "Reports for the head of studies", ref: "Practical 4.8"}
  - {h: 1, tipo: T, t: "Subqueries and EXISTS", ref: "§6"}
  - {h: 1, tipo: P, t: "Subqueries", ref: "Practical 4.9"}
  - {h: 1, tipo: T, t: "Query optimisation: the execution plan", ref: "§7"}
  - {h: 1, tipo: P, t: "Optimisation: measuring before and after", ref: "Practical 4.10"}
  - {h: 1, tipo: P, t: "EduGest reports", ref: "EduGest-4 project"}
autonomo:
  - "Practicals 4.8 and 4.9 (finish at home whatever there is no time for)"
  - "Practical 4.11 (challenge: the dashboard)"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}

> [!IMPORTANT]
> Study this part with the database open and with a fixed method for each query:
>
> 1. Write down in plain English the question you want to answer.
> 2. Decide **which tables** contain it and **through which keys** they are linked.
> 3. **Predict** how many rows it should return and of what kind.
> 4. Run it and compare with your prediction. If it does not match, the error is in your mental model, not in Oracle: find out where.
>
> If a query returns many more rows than expected, a join condition is almost always missing. If it returns fewer, there is almost always an extra filter or a missing outer join.

---


{{< sesion n="1" h="2" tipo="t" >}}Aggregate functions, GROUP BY and HAVING{{< /sesion >}}

## 1. Aggregate Functions

### 1.1 What problem they solve

The row functions from the first part (`UPPER`, `ROUND`, `TO_CHAR`…) return **one value for each row**: 143 rows go in and 143 come out. But many questions do not ask for rows, they ask for **a number that summarises** the rows: "how many enrolments are there?", "what is the average mark?", "what is the highest mark?".

That is what **aggregate functions** (also called group or column functions) are for: they receive a set of rows and return **a single value**.

```mermaid
flowchart LR
    A[143 rows of ENROLMENT] -->|AVG final_mark| B[1 row: 6.36]
```

{{< sgbd "Oracle 26ai" >}}

| Function | Returns | Accepts `DISTINCT` | Types accepted |
|---|---|---|---|
| `COUNT(*)` | Number of **rows** in the group | No | — |
| `COUNT(expr)` | Number of rows in which `expr` **is not null** | Yes | any |
| `SUM(expr)` | Sum | Yes | numeric |
| `AVG(expr)` | Arithmetic mean | Yes | numeric |
| `MIN(expr)` / `MAX(expr)` | Smallest / largest value | No (adds nothing) | numeric, text, dates |
| `STDDEV(expr)` / `VARIANCE(expr)` | Standard deviation / variance | Yes | numeric |
| `MEDIAN(expr)` | Median | No | numeric, dates |
| `LISTAGG(expr, sep)` | Concatenates the group's values into a string | Yes | text |

> [!NOTE]
> `COUNT`, `SUM`, `AVG`, `MIN` and `MAX` are standard SQL and exist in every DBMS. `STDDEV`, `VARIANCE`, `MEDIAN` and `LISTAGG` are Oracle extensions (some also exist in PostgreSQL under another name). `MEDIAN` and `LISTAGG` are treated as extension material: what is assessed in RA4.c is the first five.

### 1.2 A simple example: counting

```sql
SELECT COUNT(*)                     AS enrolments,
       COUNT(final_mark)            AS marked,
       COUNT(*) - COUNT(final_mark) AS not_marked,
       COUNT(DISTINCT student_id)   AS distinct_students,
       COUNT(DISTINCT module_id)    AS distinct_modules
FROM   enrolment;
```

| ENROLMENTS | MARKED | NOT_MARKED | DISTINCT_STUDENTS | DISTINCT_MODULES |
|---|---|---|---|---|
| 143 | 137 | 6 | 29 | 24 |

*1 row*

Element by element:

| Element | Meaning |
|---|---|
| `COUNT(*)` | Counts **rows**, without looking at their contents: 143 enrolments |
| `COUNT(final_mark)` | Counts the rows in which `final_mark` **has a value**: 137 |
| `COUNT(*) - COUNT(final_mark)` | The 6 enrolments not yet marked |
| `COUNT(DISTINCT student_id)` | Distinct values of `student_id`: 29 students have an enrolment (out of 32) |

> [!IMPORTANT]
> **All aggregate functions except `COUNT(*)` ignore nulls.** They do not count them, add them or take them into account in the average. This is the number one cause of "strange" results in summary queries, and the reason why `COUNT(*)` and `COUNT(column)` give different numbers.

### 1.3 An applied example: mark statistics

```sql
SELECT COUNT(final_mark)            AS marked,
       ROUND(AVG(final_mark), 2)    AS average,
       MIN(final_mark)              AS lowest,
       MAX(final_mark)              AS highest,
       SUM(final_mark)              AS total,
       ROUND(SUM(final_mark) / COUNT(*), 2) AS wrong_average
FROM   enrolment;
```

| MARKED | AVERAGE | LOWEST | HIGHEST | TOTAL | WRONG_AVERAGE |
|---|---|---|---|---|---|
| 137 | 6.36 | 1.5 | 10 | 871 | 6.09 |

*1 row*

The last column is deliberately wrong and it is worth understanding it well:

- `AVG(final_mark)` calculates 871 / **137** = 6.36: it divides by the **marked** enrolments.
- `SUM(final_mark) / COUNT(*)` calculates 871 / **143** = 6.09: it divides by **all** the enrolments, including the six without a mark, as if they were zeros.

> [!WARNING]
> The two figures answer different questions and **neither is more correct than the other in the abstract**: it depends on what you are asked. "Average mark of the marked students" is 6.36. "Average mark counting those who did not sit as zero" is 6.09, and then it is best to write it explicitly with `AVG(NVL(final_mark, 0))` so the reader sees the decision. What must never happen is taking one for the other without realising.

### 1.4 MIN and MAX are not just for numbers

`MIN` and `MAX` work with text (alphabetical order according to `NLS_SORT`) and with dates, where `MIN` is the oldest:

```sql
SELECT MIN(birth_date) AS oldest,
       MAX(birth_date) AS youngest,
       MIN(surnames)   AS first_alphabetically
FROM   student;
```

| OLDEST | YOUNGEST | FIRST_ALPHABETICALLY |
|---|---|---|
| 07/08/2000 | 25/12/2006 | Agulló Cerdá |

*1 row*

### 1.5 Counting conditions: SUM with CASE

A very common technique in reports is to count how many rows meet a condition **within** the same summary, instead of running one query per condition:

```sql
SELECT COUNT(*)                                            AS enrolments,
       SUM(CASE WHEN final_mark >= 5 THEN 1 ELSE 0 END)     AS passed,
       SUM(CASE WHEN final_mark <  5 THEN 1 ELSE 0 END)     AS failed,
       COUNT(*) - COUNT(final_mark)                         AS not_marked,
       ROUND(100 * SUM(CASE WHEN final_mark >= 5 THEN 1 ELSE 0 END)
             / COUNT(final_mark), 1)                        AS pct_passed
FROM   enrolment;
```

| ENROLMENTS | PASSED | FAILED | NOT_MARKED | PCT_PASSED |
|---|---|---|---|---|
| 143 | 110 | 27 | 6 | 80.3 |

*1 row*

Look at the denominator of the percentage: `COUNT(final_mark)`, not `COUNT(*)`. The pass percentage is calculated over those **marked**.

> [!TIP]
> Instead of `SUM(CASE WHEN … THEN 1 ELSE 0 END)`, `COUNT(CASE WHEN … THEN 1 END)` also works: since `COUNT` ignores nulls and a `CASE` without `ELSE` returns `NULL` when it is not met, the effect is the same. Use whichever form you find more readable, but **be consistent** within the same report.

### 1.6 Common mistakes with aggregates

```sql
-- (a) Mixing a normal column with an aggregate without GROUP BY
SELECT town, COUNT(*) FROM student;
-- ORA-00937: not a single-group group function

-- (b) Using an aggregate in the WHERE
SELECT town FROM student WHERE COUNT(*) > 3 GROUP BY town;
-- ORA-00934: group function is not allowed here

-- (c) Nesting aggregates without an intermediate GROUP BY
SELECT MAX(AVG(final_mark)) FROM enrolment;
-- ORA-00978: nested group function without GROUP BY
```

Error (a) is the most frequent: if you ask for a normal column together with an aggregate, Oracle does not know **which** town to put next to a count of 32 students. The solution is the `GROUP BY` in the next section.

---

## 2. Grouping: GROUP BY and HAVING

### 2.1 How groups are formed

`GROUP BY` divides the rows into **groups** that share the same value in the given columns, and then applies the aggregate functions **to each group separately**. The result has **one row per group**.

```sql
SELECT group_code, COUNT(*) AS students
FROM   student
GROUP  BY group_code
ORDER  BY group_code;
```

| GROUP_CODE | STUDENTS |
|---|---|
| 1ASIR | 5 |
| 1DAM | 7 |
| 1DAW | 6 |
| 2DAM | 6 |
| 2DAW | 5 |
| (null) | 3 |

*6 rows*

Important observations:

- There are **six** rows because there are five distinct values of `group_code` plus the group of nulls.
- `GROUP BY` **gathers all nulls into a single group** (unlike the `=` operator, which never considers two nulls equal). Those are the 3 students with no group assigned.
- The sum of the counts is 32: no row is lost and none is counted twice.
- The `NULL`s appear last because `ORDER BY … ASC` puts them last in Oracle.

> [!NOTE]
> `GROUP BY` **does not guarantee the order** of the result, even if it sometimes looks like it. If order matters, write `ORDER BY`. Relying on the groups coming out sorted is a classic mistake.

### 2.2 What can appear in the SELECT

This is the rule that causes the most errors in the unit:

> [!IMPORTANT]
> In a query with `GROUP BY`, the `SELECT` can only contain:
>
> 1. the **columns or expressions that appear in the `GROUP BY`**,
> 2. **aggregate functions**,
> 3. constants and expressions calculated from 1 and 2.
>
> Any other column causes `ORA-00979: not a GROUP BY expression`.

```sql
-- Wrong: name is not in the GROUP BY and is not an aggregate
SELECT town, name, COUNT(*)
FROM   student
GROUP  BY town;
-- ORA-00979: not a GROUP BY expression
```

The query makes no sense: the "Alicante" group contains 13 students with 13 different names; which one should it show? You have three possible ways out, depending on what you really want:

| What you want | Solution |
|---|---|
| One row per town, without the name | Remove `name` from the `SELECT` |
| One row per town **and** name | Add `name` to the `GROUP BY` |
| One row per town with **one** representative name | `MIN(name)` or `MAX(name)` |
| One row per town with **all** the names in one cell | `LISTAGG(name, ', ') WITHIN GROUP (ORDER BY name)` |

```sql
SELECT town,
       COUNT(*) AS students,
       MIN(surnames) AS first_one,
       LISTAGG(name, ', ') WITHIN GROUP (ORDER BY name) AS names
FROM   student
WHERE  town IN ('Elche', 'El Campello')
GROUP  BY town
ORDER  BY town;
```

| TOWN | STUDENTS | FIRST_ONE | NAMES |
|---|---|---|---|
| El Campello | 3 | Alemany Pérez | Daniel, Elena, Jorge |
| Elche | 3 | Iborra Ferri | Rubén, Sofía, Víctor |

*2 rows*

{{% paso-a-paso titulo="Logical order of execution of a complete SELECT" %}}
{{% etapa titulo="1. FROM and JOIN" %}}
The starting set of rows is built by joining the given tables.
{{% /etapa %}}
{{% etapa titulo="2. WHERE" %}}
Filters rows **before** grouping. It cannot use aggregate functions.
{{% /etapa %}}
{{% etapa titulo="3. GROUP BY" %}}
Forms the groups with the remaining rows.
{{% /etapa %}}
{{% etapa titulo="4. HAVING" %}}
Filters groups **after** grouping. Here you can use `COUNT`, `AVG`…
{{% /etapa %}}
{{% etapa titulo="5. SELECT" %}}
Calculates the expressions and aliases of the result.
{{% /etapa %}}
{{% etapa titulo="6. ORDER BY" %}}
Sorts. It is the only phase that sees the SELECT's aliases.
{{% /etapa %}}
{{% etapa titulo="7. FETCH FIRST" %}}
Limits the number of rows returned.
{{% /etapa %}}
{{% /paso-a-paso %}}

### 2.3 Order of evaluation: WHERE versus HAVING

You already know the logical order of the clauses; now it is completed with `GROUP BY` and `HAVING`:

```text
FROM  →  WHERE  →  GROUP BY  →  HAVING  →  SELECT  →  ORDER BY
  1        2          3            4         5           6
```

```mermaid
flowchart LR
    F["1 · FROM<br/>143 rows"] --> W["2 · WHERE<br/>filters ROWS"]
    W --> G["3 · GROUP BY<br/>forms groups"]
    G --> H["4 · HAVING<br/>filters GROUPS"]
    H --> S["5 · SELECT<br/>calculates columns"]
    S --> O["6 · ORDER BY<br/>sorts"]
```

All the practical rules follow from this order:

| Question | Answer | Because… |
|---|---|---|
| Can I use an aggregate in the `WHERE`? | **No** (ORA-00934) | The `WHERE` is evaluated before the groups are formed |
| Can I use an aggregate in the `HAVING`? | **Yes** | The `HAVING` is evaluated after grouping |
| Can I use a `SELECT` alias in the `HAVING`? | **No** in Oracle | The `SELECT` is evaluated after the `HAVING` |
| Can I use a `SELECT` alias in the `ORDER BY`? | **Yes** | The `ORDER BY` comes last |
| Do I filter by `final_mark < 5` in `WHERE` or in `HAVING`? | In the **`WHERE`** | It is a condition on rows, not on groups |

The two clauses are often combined, and each does a different job:

```sql
-- Modules with 3 or more fails: who has failed is decided row by row
-- (WHERE); how many fails the group has is decided afterwards (HAVING).
SELECT module_id,
       COUNT(*)                  AS fails,
       ROUND(AVG(final_mark), 2) AS average_of_fails
FROM   enrolment
WHERE  final_mark < 5
GROUP  BY module_id
HAVING COUNT(*) >= 3
ORDER  BY fails DESC, module_id;
```

| MODULE_ID | FAILS | AVERAGE_OF_FAILS |
|---|---|---|
| 3 | 4 | 3.81 |
| 18 | 3 | 3 |

*2 rows*

{{% details title="What would happen if we moved the condition `final_mark < 5` to the HAVING?" %}}
It cannot be written as it is: `HAVING final_mark < 5` gives `ORA-00979`, because `final_mark` is not in the `GROUP BY`. If you write it as `HAVING MIN(final_mark) < 5`, the query is valid but answers **another** question: "modules in which there is at least one fail", and `COUNT(*)` would count **all** the module's enrolments, not just the failed ones.

Practical rule: **if the condition can be decided by looking at a single row, it goes in the `WHERE`**. If it needs to see the whole group, it goes in the `HAVING`. Filtering in the `WHERE` is also more efficient, because rows are discarded before grouping.
{{% /details %}}

### 2.4 Grouping by several columns and by expressions

The `GROUP BY` can contain several columns: then a group is formed for each **combination** of values present in the data (combinations that do not exist are never invented).

```sql
SELECT academic_year, attempt,
       COUNT(*)                  AS enrolments,
       COUNT(final_mark)         AS marked,
       ROUND(AVG(final_mark), 2) AS average
FROM   enrolment
GROUP  BY academic_year, attempt
ORDER  BY academic_year, attempt;
```

| ACADEMIC_YEAR | ATTEMPT | ENROLMENTS | MARKED | AVERAGE |
|---|---|---|---|---|
| 2025-26 | 1 | 140 | 134 | 6.38 |
| 2025-26 | 2 | 3 | 3 | 5.25 |

*2 rows*

You can also group by an **expression**, as long as the same expression appears in the `GROUP BY`:

```sql
SELECT CASE WHEN final_mark IS NULL THEN 'Not marked'
            WHEN final_mark < 5     THEN 'Fail'
            WHEN final_mark < 7     THEN 'Pass / Good'
            WHEN final_mark < 9     THEN 'Very good'
            ELSE                         'Outstanding'
       END      AS band,
       COUNT(*) AS enrolments
FROM   enrolment
GROUP  BY CASE WHEN final_mark IS NULL THEN 'Not marked'
               WHEN final_mark < 5     THEN 'Fail'
               WHEN final_mark < 7     THEN 'Pass / Good'
               WHEN final_mark < 9     THEN 'Very good'
               ELSE                         'Outstanding'
          END
ORDER  BY enrolments DESC;
```

| BAND | ENROLMENTS |
|---|---|
| Pass / Good | 52 |
| Very good | 49 |
| Fail | 27 |
| Outstanding | 9 |
| Not marked | 6 |

*5 rows*

> [!TIP]
> Repeating the whole `CASE` is awkward and error-prone. In Oracle you **cannot** write `GROUP BY band` using the alias, but you can name the calculation with a **subquery in the `FROM`**:
>
> ```sql
> SELECT band, COUNT(*) AS enrolments
> FROM  (SELECT CASE WHEN final_mark IS NULL THEN 'Not marked'
>                    WHEN final_mark < 5     THEN 'Fail'
>                    ELSE                         'Passed'
>               END AS band
>        FROM   enrolment)
> GROUP  BY band
> ORDER  BY enrolments DESC;
> ```

### 2.5 Grouping lab

In the following lab you work with the **143 real enrolments** of EduGest (6 marks are missing, two of them in module 0490). Choose the grouping column, the aggregate function and, if you like, a `HAVING` condition, and watch three things at once: which rows form each group, what the aggregate returns and what SQL you are really building.

Pay particular attention to two experiments:

1. Group by `id_modulo` and compare `COUNT(*)` with `COUNT(nota_final)` in module 0490: there are two enrolments without a mark.
2. Tick the box **"add `id_alumno` to the SELECT"**: you will see the error `ORA-00979`, which is the one that appears most often in the unit's first exercises.

{{< group-lab >}}

{{< quiz >}}
- q: "The `ENROLMENT` table has 143 rows and 6 have `final_mark` set to `NULL`. What does `SELECT COUNT(*), COUNT(final_mark) FROM enrolment` return?"
  options: ["143 and 143", "143 and 137", "137 and 137", "137 and 143"]
  answer: 1
  explain: "`COUNT(*)` counts rows (143) and `COUNT(column)` counts non-null values (137). All aggregate functions except `COUNT(*)` ignore nulls."
- q: "Why does `SELECT town, name, COUNT(*) FROM student GROUP BY town` fail?"
  options: ["Because `COUNT(*)` does not accept `GROUP BY`", "Because `name` is neither in the `GROUP BY` nor an aggregate: ORA-00979", "Because `ORDER BY` is missing", "Because `town` allows nulls"]
  answer: 1
  explain: "Each group contains several different names and Oracle cannot choose one. You would have to add `name` to the `GROUP BY`, remove it from the `SELECT` or summarise it with `MIN`, `MAX` or `LISTAGG`."
- q: "You want the modules whose average mark is above 6, calculated only with first-attempt enrolments. Where does each condition go?"
  options: ["Both in the `WHERE`", "Both in the `HAVING`", "`attempt = 1` in the `WHERE` and `AVG(final_mark) > 6` in the `HAVING`", "`attempt = 1` in the `HAVING` and `AVG(final_mark) > 6` in the `WHERE`"]
  answer: 2
  explain: "The attempt is decided by looking at a single row, so it filters in the `WHERE` (and also reduces the rows before grouping). The average only exists once the group is formed: it goes in the `HAVING`."
{{< /quiz >}}

---


{{< sesion n="3" h="2" tipo="t" >}}Inner joins: INNER JOIN and several tables{{< /sesion >}}

## 3. Inner Joins: INNER JOIN

### 3.1 What problem they solve

Normalisation (Unit 2) spreads the information so as not to repeat it: `ENROLMENT` does not store the student's name, but their `student_id`. It is the correct design, but it leaves a practical problem: the assessment record needs the **name**, not the identifier.

A **join** is the operation that puts that information back together: it combines rows from two or more tables by pairing them according to a condition, usually the equality between a foreign key and the primary key it points to.

```mermaid
flowchart LR
    M["ENROLMENT<br/>student_id = 3<br/>mark = 8"] -->|student_id| A["STUDENT<br/>student_id = 3<br/>Noelia Verdú Espí"]
    M -->|module_id| MO["MODULE<br/>module_id = 2<br/>Bases de datos"]
```

{{% curiosidad titulo="The cost of a Cartesian product" %}}
A `FROM a, b` without a join condition combines every row of `a` with every row of `b`. With two tables of 1,000 rows you get **1,000,000** rows, and with three of 1,000 rows, a billion. That is why forgetting the `JOIN` condition is one of the mistakes that takes longest to run.
{{% /curiosidad %}}

### 3.2 The starting point: the Cartesian product

If you write two tables in the `FROM` **without a condition**, Oracle combines **every** row of the first with **every** row of the second. That is the **Cartesian product**, and in modern SQL it is written `CROSS JOIN`:

```sql
SELECT (SELECT COUNT(*) FROM student_group) AS num_groups,
       (SELECT COUNT(*) FROM programme)     AS num_programmes,
       (SELECT COUNT(*) FROM student_group g CROSS JOIN programme c) AS product
FROM   dual;
```

| NUM_GROUPS | NUM_PROGRAMMES | PRODUCT |
|---|---|---|
| 6 | 4 | 24 |

*1 row*

The Cartesian product of `STUDENT_GROUP` and `PROGRAMME` has **24 rows**: 6 × 4. Predicting this number is exactly what you need to learn to do. The first rows, sorted, show the problem:

```sql
SELECT g.group_code, g.programme_code AS group_programme, c.programme_code AS table_programme
FROM   student_group g CROSS JOIN programme c
ORDER  BY g.group_code, c.programme_code
FETCH FIRST 8 ROWS ONLY;
```

| GROUP_CODE | GROUP_PROGRAMME | TABLE_PROGRAMME |
|---|---|---|
| 1ASIR | ASIR | ASIR |
| 1ASIR | ASIR | DAM |
| 1ASIR | ASIR | DAW |
| 1ASIR | ASIR | SMR |
| 1DAM | DAM | ASIR |
| 1DAM | DAM | DAM |
| 1DAM | DAM | DAW |
| 1DAM | DAM | SMR |

*8 rows*

Of the four rows for each group, **only one makes sense**: the one that pairs the group with *its* programme. An inner join is exactly the Cartesian product **plus the condition** that selects those meaningful rows.

> [!CAUTION]
> The Cartesian product grows by multiplication. With EduGest's 143 enrolments and 46 absences it is 6,578 rows; with two tables of a million rows it would be a trillion. If a query takes ages or returns an absurd number of rows, the first thing to suspect is **a forgotten join condition**.

### 3.3 `JOIN … ON` syntax

{{< sgbd "Standard SQL" >}}

```text
SELECT columns
FROM   table1 alias1
       [INNER] JOIN table2 alias2 ON matching_condition
       [INNER] JOIN table3 alias3 ON matching_condition
WHERE  filter_conditions
```

| Element | Meaning |
|---|---|
| `JOIN table2` | Table added to the join |
| `ON condition` | How the rows are paired; it is **mandatory** with `JOIN` |
| `INNER` | Optional: a plain `JOIN` is always an **inner** join |
| `alias` | Short name for the table; essential for qualifying the columns |

A simple example, each module with the full name of its programme:

```sql
SELECT mo.code, mo.name AS module, c.name AS programme, mo.course_year, mo.hours
FROM   module mo
       JOIN programme c ON c.programme_code = mo.programme_code
WHERE  mo.programme_code = 'ASIR'
ORDER  BY mo.code;
```

| CODE | MODULE | PROGRAMME | COURSE_YEAR | HOURS |
|---|---|---|---|---|
| 0369 | Implantación de sistemas operativos | Administración de Sistemas Informáticos en Red | 1 | 224 |
| 0370 | Planificación y administración de redes | Administración de Sistemas Informáticos en Red | 1 | 192 |
| 0371 | Fundamentos de hardware | Administración de Sistemas Informáticos en Red | 1 | 96 |
| 0372 | Gestión de bases de datos | Administración de Sistemas Informáticos en Red | 1 | 160 |
| 0373 | Lenguajes de marcas y sistemas de gestión de información | Administración de Sistemas Informáticos en Red | 1 | 96 |

*5 rows*

Expected result: **5 rows**, the same as the number of ASIR modules. A join through a foreign key to a primary key **cannot multiply rows**: each module has exactly one programme. This is the most useful check in the unit.

> [!IMPORTANT]
> **Always use table aliases and qualify every column.** It is not a question of looks:
>
> - `MODULE` and `PROGRAMME` both have a `name` column. Unqualified, `SELECT name` would give `ORA-00918: column ambiguously defined`.
> - When you read the query months later, `c.name` tells you where the data comes from; `name` does not.
> - If someone adds a column to a table, an unqualified query can suddenly become ambiguous and stop compiling.

### 3.4 Joining three and four tables

Joins are chained. The method is always the same: **trace the path of foreign keys** from the table that has the data you are searching on to the one that has the data you want to show.

```mermaid
flowchart LR
    F[ABSENCE] -->|enrolment_id| M[ENROLMENT]
    M -->|student_id| A[STUDENT]
    M -->|module_id| MO[MODULE]
    MO -->|programme_code| C[PROGRAMME]
    A -->|group_code| G[STUDENT_GROUP]
```

Three tables: the 2DAM students with their group and the name of the programme.

```sql
SELECT a.surnames || ', ' || a.name AS student,
       g.group_code, g.shift, c.name AS programme
FROM   student a
       JOIN student_group g ON g.group_code = a.group_code
       JOIN programme c     ON c.programme_code = g.programme_code
WHERE  g.group_code = '2DAM'
ORDER  BY a.surnames;
```

| STUDENT | GROUP_CODE | SHIFT | PROGRAMME |
|---|---|---|---|
| Alemany Vidal, Martina | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |
| Belda Quiles, Lucía | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |
| Brotons Iborra, Hugo | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |
| Cerdá Tomás, Nerea | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |
| Domènech Quiles, María | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |
| Ripoll Agulló, Iván | 2DAM | M | Desarrollo de Aplicaciones Multiplataforma |

*6 rows*

Four tables: the teaching assignment for 2DAM, which crosses `TEACHES` with `MODULE`, `STUDENT_GROUP` and `TEACHER`.

```sql
SELECT g.group_code, mo.code, mo.name AS module,
       p.surnames AS teacher, i.weekly_hours
FROM   teaches i
       JOIN module mo         ON mo.module_id  = i.module_id
       JOIN student_group g   ON g.group_code  = i.group_code
       JOIN teacher p         ON p.teacher_id  = i.teacher_id
WHERE  i.group_code = '2DAM'
ORDER  BY mo.code;
```

| GROUP_CODE | CODE | MODULE | TEACHER | WEEKLY_HOURS |
|---|---|---|---|---|
| 2DAM | 0486 | Acceso a datos | Ferrándiz Mora | 4 |
| 2DAM | 0488 | Desarrollo de interfaces | Navarro Ruiz | 4 |
| 2DAM | 0489 | Programación multimedia y dispositivos móviles | Cano Vidal | 3 |
| 2DAM | 0490 | Programación de servicios y procesos | Ferrándiz Mora | 2 |
| 2DAM | 0491 | Sistemas de gestión empresarial | Pastor Gil | 3 |

*5 rows*

> [!TIP]
> **Build joins one at a time.** Add a table, run `SELECT COUNT(*)`, check that the number is the one you expect and move on to the next. That way, when the number gets out of hand, you will know exactly which `JOIN` caused it. Practical 4.7 is built on this technique.

### 3.5 Joins and grouping together

The usual thing in a report is to join and then summarise. The logical order does not change: first `FROM` (with its joins), then `WHERE`, then `GROUP BY`.

```sql
SELECT c.programme_code, c.name AS programme,
       COUNT(m.enrolment_id)       AS enrolments,
       COUNT(m.final_mark)         AS marked,
       ROUND(AVG(m.final_mark), 2) AS average
FROM   programme c
       JOIN module mo     ON mo.programme_code = c.programme_code
       JOIN enrolment m   ON m.module_id       = mo.module_id
GROUP  BY c.programme_code, c.name
ORDER  BY c.programme_code;
```

| PROGRAMME_CODE | PROGRAMME | ENROLMENTS | MARKED | AVERAGE |
|---|---|---|---|---|
| ASIR | Administración de Sistemas Informáticos en Red | 25 | 24 | 7.07 |
| DAM | Desarrollo de Aplicaciones Multiplataforma | 68 | 65 | 6.29 |
| DAW | Desarrollo de Aplicaciones Web | 50 | 48 | 6.09 |

*3 rows*

One of the four programmes is missing: **SMR does not appear** because it has no modules and, therefore, no row survives the inner join. That is exactly the problem section 4 solves.

> [!NOTE]
> Both `c.programme_code` **and** `c.name` have been put in the `GROUP BY`, even though the name depends functionally on the code. Oracle requires every non-aggregated column of the `SELECT` in the `GROUP BY`. When you group by an entity, include its primary key in the `GROUP BY`: it guarantees that two entities with the same name are not merged.

### 3.6 Old syntax and other forms of join

#### Comma syntax (legacy)

Before the SQL-92 standard, the join condition was written in the `WHERE`:

```sql
-- Old syntax: do NOT use it in new code
SELECT mo.code, c.name
FROM   module mo, programme c
WHERE  c.programme_code = mo.programme_code
AND    mo.course_year = 2;
```

It returns exactly the same as the `JOIN … ON` version, but it has two serious problems that explain why the professional norm is not to use it:

1. It **mixes** join conditions with filter conditions: in a query with six tables and ten conditions it is impossible to see at a glance whether a pairing is missing.
2. If you **forget** a condition, there is no error: you silently get a partial Cartesian product with wrong results.

You need to be able to read it because it appears in a huge amount of legacy code and old Oracle documentation, but always write `JOIN … ON`.

#### `USING`

When the columns being paired have **the same name** in both tables, `USING` shortens it:

```sql
SELECT code, programme_code, programme_name
FROM   (SELECT mo.code, programme_code, c.name AS programme_name
        FROM   module mo JOIN programme c USING (programme_code))
FETCH FIRST 3 ROWS ONLY;
```

> [!WARNING]
> `USING` has a surprising peculiarity: the common column **no longer belongs to a specific table** and cannot be qualified. `SELECT mo.programme_code … USING (programme_code)` gives `ORA-25154: column part of USING clause cannot have qualifier`. You have to write `programme_code` without an alias.

#### `NATURAL JOIN`

`NATURAL JOIN` automatically pairs on **all** the columns that have the same name in both tables. It sounds convenient and it is dangerous:

```sql
SELECT COUNT(*) FROM module NATURAL JOIN programme;
```

| COUNT(*) |
|---|
| 0 |

*1 row*

Zero rows. `MODULE` and `PROGRAMME` share **two** column names: `programme_code` **and** `name`. The `NATURAL JOIN` requires both to match, and no module has the same name as its programme.

> [!CAUTION]
> **Do not use `NATURAL JOIN` in real code.** The join depends on the column names, so adding a column called `name`, `start_date` or `notes` to a table can silently change the result of queries that had been working for years. Always write the condition explicitly in the `ON`.

#### Conditions in the `ON` or in the `WHERE`

In an **inner** join it makes no difference whether you put a filter condition in the `ON` or in the `WHERE`: the result is identical, and Oracle's optimiser rearranges it in the same way.

```sql
-- Equivalent (inner join)
FROM module mo JOIN programme c ON c.programme_code = mo.programme_code AND mo.course_year = 2
FROM module mo JOIN programme c ON c.programme_code = mo.programme_code WHERE mo.course_year = 2
```

In an **outer** join they are **not** equivalent, and the difference is one of the most repeated traps in the module: it is analysed in section 4.4. Recommended convention: in the `ON`, only what pairs; in the `WHERE`, what filters.

### 3.7 Joins lab

The following lab joins two real EduGest tables: the 6 **groups** (one of them, 2ASIR, without a tutor assigned) and 7 **teachers** (two of whom are not tutors of any group). Change the type of join and watch three things: the SQL generated, which rows are kept and how many rows come out.

Before you touch anything, predict the numbers: how many rows should each type of join return? Then check. Also use the two boxes at the bottom, which reproduce the unit's two classic mistakes: the filter in the `WHERE` that cancels an outer join and the difference between putting a condition in the `ON` or in the `WHERE`.

{{< join-lab >}}

{{< quiz >}}
- q: "`ABSENCE` has 46 rows and `ENROLMENT` 143. How many rows does `SELECT * FROM absence f JOIN enrolment m ON m.enrolment_id = f.enrolment_id` return?"
  options: ["46", "143", "189", "6578"]
  answer: 0
  explain: "Each absence points to exactly one enrolment through a mandatory foreign key, so no row is duplicated or lost: 46. The 6578 rows (46 × 143) would be the Cartesian product, which is what you would get if you forgot the `ON`."
- q: "Why does `SELECT name FROM module mo JOIN programme c ON c.programme_code = mo.programme_code` give ORA-00918?"
  options: ["Because `INNER` is missing", "Because `name` exists in both tables and has not been qualified", "Because `programme_code` allows nulls", "Because you have to use `USING`"]
  answer: 1
  explain: "ORA-00918 is *column ambiguously defined*. You have to write `mo.name` or `c.name`. That is why every column is always qualified."
- q: "A query that joins `STUDENT` with `ENROLMENT` returns 143 rows instead of 32. What is going on?"
  options: ["There is an error: it should return 32", "It is correct: a student has several enrolments, so their row is repeated once per enrolment", "A `DISTINCT` is missing", "An outer join is missing"]
  answer: 1
  explain: "When you join through the \"many\" side of a 1:N relationship, the row on the \"one\" side appears repeated. It is the expected behaviour; if you want one row per student you will have to group."
{{< /quiz >}}

---


{{< sesion n="5" h="1" tipo="t" >}}Outer joins and self-joins{{< /sesion >}}

## 4. Outer Joins: LEFT, RIGHT and FULL JOIN

### 4.1 What problem they solve

An inner join only returns the rows that **match**. That silently makes information disappear that is often the most important in the report:

| EduGest question | What the inner join hides |
|---|---|
| How many groups does each programme have? | SMR, which has none |
| Who is the tutor of each group? | 2ASIR, which does not have a tutor yet |
| How many students does each group have? | 2ASIR, with no students enrolled |
| Which teachers are in each department? | Mathematics, with no teachers assigned |
| Which students have an enrolment? | The 3 students with no group or enrolment |

In all these cases, the row "without a partner" is exactly the one that needs to be detected and resolved. An **outer join** keeps the rows of one table even if they find no partner in the other, filling the missing columns with `NULL`.

| Type | Keeps | When to use it |
|---|---|---|
| `A LEFT [OUTER] JOIN B` | **All** the rows of `A` | "All the groups, with their tutor if they have one" |
| `A RIGHT [OUTER] JOIN B` | **All** the rows of `B` | The same the other way round; rarely used in practice |
| `A FULL [OUTER] JOIN B` | All of `A` **and** all of `B` | Reconciling two lists: detecting orphans on both sides |

The word `OUTER` is optional: `LEFT JOIN` and `LEFT OUTER JOIN` are the same.

### 4.2 `LEFT JOIN`: the usual case

```sql
SELECT g.group_code, g.programme_code, g.shift, g.tutor_id,
       p.surnames || ', ' || p.name AS tutor
FROM   student_group g
       LEFT JOIN teacher p ON p.teacher_id = g.tutor_id
ORDER  BY g.group_code;
```

| GROUP_CODE | PROGRAMME_CODE | SHIFT | TUTOR_ID | TUTOR |
|---|---|---|---|---|
| 1ASIR | ASIR | M | 105 | Brotons Sala, Elena |
| 1DAM | DAM | M | 103 | Ferrándiz Mora, Lucía |
| 1DAW | DAW | T | 106 | Cano Vidal, Raúl |
| 2ASIR | ASIR | M | (null) | (null) |
| 2DAM | DAM | M | 104 | Navarro Ruiz, Andrés |
| 2DAW | DAW | T | 107 | Gómez Pérez, Nuria |

*6 rows*

Expected result: **the 6 rows of `STUDENT_GROUP`**, because `STUDENT_GROUP` is on the left. The 2ASIR row is kept with all the `TEACHER` columns set to `NULL`. To present it, it is combined with the functions from the first part of the unit:

```sql
SELECT g.group_code,
       NVL(p.surnames || ', ' || p.name, '(no tutor assigned)') AS tutor
FROM   student_group g
       LEFT JOIN teacher p ON p.teacher_id = g.tutor_id
ORDER  BY g.group_code;
```

Another classic case, with the join in the 1:N direction. All the programmes, with their groups:

```sql
SELECT c.programme_code, c.name AS programme, g.group_code, g.shift
FROM   programme c
       LEFT JOIN student_group g ON g.programme_code = c.programme_code
ORDER  BY c.programme_code, g.group_code;
```

| PROGRAMME_CODE | PROGRAMME | GROUP_CODE | SHIFT |
|---|---|---|---|
| ASIR | Administración de Sistemas Informáticos en Red | 1ASIR | M |
| ASIR | Administración de Sistemas Informáticos en Red | 2ASIR | M |
| DAM | Desarrollo de Aplicaciones Multiplataforma | 1DAM | M |
| DAM | Desarrollo de Aplicaciones Multiplataforma | 2DAM | M |
| DAW | Desarrollo de Aplicaciones Web | 1DAW | T |
| DAW | Desarrollo de Aplicaciones Web | 2DAW | T |
| SMR | Sistemas Microinformáticos y Redes | (null) | (null) |

*7 rows*

Seven rows: the six real pairs plus SMR, which appears **once** with the group columns null.

### 4.3 COUNT in an outer join: COUNT(*) versus COUNT(column)

Here the two concepts of the unit cross and produce its most subtle mistake:

```sql
SELECT g.group_code,
       COUNT(*)            AS group_rows,
       COUNT(a.student_id) AS students
FROM   student_group g
       LEFT JOIN student a ON a.group_code = g.group_code
GROUP  BY g.group_code
ORDER  BY g.group_code;
```

| GROUP_CODE | GROUP_ROWS | STUDENTS |
|---|---|---|
| 1ASIR | 5 | 5 |
| 1DAM | 7 | 7 |
| 1DAW | 6 | 6 |
| 2ASIR | **1** | **0** |
| 2DAM | 6 | 6 |
| 2DAW | 5 | 5 |

*6 rows*

> [!IMPORTANT]
> In an outer join, the row without a partner **exists** (that is why `COUNT(*)` is 1 for 2ASIR) but **has no data** from the optional table (that is why `COUNT(a.student_id)` is 0). In a `LEFT JOIN`, always count a **column of the optional table**, never `COUNT(*)`, if what you want is "how many children each parent has". The same applies to `SUM`, which will return `NULL` instead of 0: wrap it in `NVL(SUM(...), 0)`.

### 4.4 The WHERE trap: how to cancel an outer join

```sql
-- (a) WRONG: the WHERE discards the null row the LEFT JOIN has just created
SELECT g.group_code, p.surnames AS tutor
FROM   student_group g LEFT JOIN teacher p ON p.teacher_id = g.tutor_id
WHERE  p.department_id = 1;
-- 5 rows: 2ASIR disappears

-- (b) CORRECT: the condition on the optional table goes in the ON
SELECT g.group_code, p.surnames AS tutor
FROM   student_group g LEFT JOIN teacher p
       ON p.teacher_id = g.tutor_id AND p.department_id = 1;
-- 6 rows: 2ASIR appears with a null tutor
```

The explanation lies in the order of evaluation: the `LEFT JOIN` creates the 2ASIR row with `p.department_id` set to `NULL`; then the `WHERE` evaluates `NULL = 1`, which is `UNKNOWN`, and discards the row. A `WHERE` on a column of the optional table **turns a `LEFT JOIN` into an `INNER JOIN`**.

> [!WARNING]
> **Rule to remember:** in an outer join, conditions on the **optional table** go in the `ON`; conditions on the **preserved table** can go in the `WHERE`.
>
> There is one deliberate exception: `WHERE optional_column IS NULL`, which is exactly the opposite, as the next section shows.

### 4.5 Anti-join: finding what does NOT exist

If what you want is precisely the rows **without a partner**, the pattern is outer join + `IS NULL` on a column of the optional table. It is called an *anti-join*:

```sql
-- Students without any enrolment
SELECT a.student_id, a.name, a.surnames, a.group_code
FROM   student a
       LEFT JOIN enrolment m ON m.student_id = a.student_id
WHERE  m.enrolment_id IS NULL
ORDER  BY a.student_id;
```

| STUDENT_ID | NAME | SURNAMES | GROUP_CODE |
|---|---|---|---|
| 30 | Zoe | Iborra Valero | (null) |
| 31 | Lucas | Agulló Cerdá | (null) |
| 32 | Irene | Belda Iborra | (null) |

*3 rows*

They are the three students who have neither a group nor an enrolment: a data quality issue the school office must review before closing enrolment.

> [!TIP]
> For the `IS NULL`, choose a column of the optional table **that does not allow nulls** in its table (usually its primary key). If you chose a column that does allow nulls, you could not tell "there is no partner" from "there is a partner with that value null".

### 4.6 `FULL OUTER JOIN`

It keeps the rows of both tables. It is the tool for **reconciling** two lists:

```sql
-- Group ↔ tutor reconciliation: groups without a tutor and teachers who do not tutor
SELECT g.group_code, p.teacher_id, p.surnames
FROM   student_group g
       FULL OUTER JOIN teacher p ON p.teacher_id = g.tutor_id
WHERE  g.group_code IS NULL OR p.teacher_id IS NULL
ORDER  BY g.group_code, p.teacher_id;
```

| GROUP_CODE | TEACHER_ID | SURNAMES |
|---|---|---|
| 2ASIR | (null) | (null) |
| (null) | 101 | Soler Ivars |
| (null) | 102 | Pastor Gil |
| (null) | 108 | Lillo Martí |
| (null) | 109 | Ortiz Llorca |
| (null) | 110 | Ramos Climent |
| (null) | 111 | Vicent Ribes |
| (null) | 112 | Esteve Juan |

*8 rows*

One group without a tutor and seven teachers who are not tutors of any group. Without the `WHERE`, the join would return 13 rows: 5 pairs + 1 + 7.

## 5. Self-Joins and Other Joins

### 5.1 Self-join

A table can also be joined **with itself**. This happens whenever a relationship is established between rows of the same table: an employee's manager, a module's prerequisite, the teacher who heads a department they belong to.

The technical key is that **two different aliases are needed** so that Oracle (and the reader) knows which "copy" of the table is meant.

In EduGest, each teacher belongs to a department and each department has a head who is, in turn, a teacher. To put the name of their head of department next to each teacher, `TEACHER` appears **twice**:

```sql
SELECT p.surnames || ', ' || p.name AS teacher,
       d.name                       AS department,
       NVL(j.surnames || ', ' || j.name, '(vacant)') AS head_of_department,
       CASE WHEN j.teacher_id = p.teacher_id THEN 'Yes' ELSE 'No' END AS is_head
FROM   teacher p
       JOIN department d   ON d.department_id = p.department_id
       LEFT JOIN teacher j ON j.teacher_id    = d.head_id
WHERE  d.department_id IN (2, 3, 5)
ORDER  BY d.name, p.surnames;
```

| TEACHER | DEPARTMENT | HEAD_OF_DEPARTMENT | IS_HEAD |
|---|---|---|---|
| Esteve Juan, David | Administración y Gestión | Esteve Juan, David | Yes |
| Ortiz Llorca, Carmen | Formación y Orientación Laboral | Ortiz Llorca, Carmen | Yes |
| Ramos Climent, Sergio | Formación y Orientación Laboral | Ortiz Llorca, Carmen | No |
| Vicent Ribes, Laura | Inglés | Vicent Ribes, Laura | Yes |

*4 rows*

Look at the two aliases of `TEACHER`: `p` is "the teacher" and `j` is "their head of department". The `LEFT JOIN` is needed because a department may have the head post vacant.

> [!IMPORTANT]
> In a self-join, aliases are not optional: without them, `WHERE head_id = teacher_id` would be ambiguous and Oracle would give `ORA-00918`. Choose aliases that say **the role** each copy plays (`p`/`j`, `employee`/`manager`, `module`/`prerequisite`), not `t1`/`t2`.

### 5.2 Self-join to compare rows with each other

The other use of the self-join is to compare rows of the same table: duplicates, pairs, matches.

```sql
-- Pairs of students in the same group who live in the same town
SELECT a.group_code, a.town,
       a.surnames AS student_1, b.surnames AS student_2
FROM   student a
       JOIN student b ON b.group_code = a.group_code
                     AND b.town       = a.town
                     AND b.student_id > a.student_id
WHERE  a.group_code = '1DAM'
ORDER  BY a.town, a.surnames, b.surnames;
```

| GROUP_CODE | TOWN | STUDENT_1 | STUDENT_2 |
|---|---|---|---|
| 1DAM | Alicante | Brotons Soriano | Cerdá Pérez |
| 1DAM | Alicante | Ferri Baeza | Brotons Soriano |
| 1DAM | Alicante | Ferri Baeza | Brotons Soriano |
| 1DAM | Alicante | Ferri Baeza | Cerdá Pérez |
| 1DAM | Alicante | Ferri Baeza | Cerdá Pérez |
| 1DAM | Alicante | Ferri Baeza | Ferri Baeza |
| 1DAM | Sant Joan d'Alacant | Verdú Espí | Quiles Marco |

*7 rows*

Two essential details:

- The condition `b.student_id > a.student_id` stops a student from being paired **with themselves** and each pair from appearing **twice** (A-B and B-A). If you remove it, the 7 rows become 22.
- In 1DAM there are two different students with the surnames "Ferri Baeza" (Adrián and Paula), which explains the apparently repeated rows: they are different pairs with the same surnames. It is a good reminder that **surnames do not identify a person**: that is why the primary key is `student_id`.

{{< sesion n="7" h="1" tipo="t" >}}Subqueries and EXISTS{{< /sesion >}}

## 6. Subqueries

### 6.1 What problem they solve

Some questions cannot be answered in one go because they need **a value that itself has to be calculated**: "the modules with more hours than the average" requires calculating the average first. A **subquery** is a `SELECT` query written inside another, in brackets, whose result the outer query uses.

Depending on **where** it is written and **how many rows** it returns, it behaves differently:

| Position | Name | Must return | Example use |
|---|---|---|---|
| In the `WHERE` / `HAVING` | **Single-row** subquery | 1 row, 1 column | `hours > (SELECT AVG(hours) …)` |
| In the `WHERE` / `HAVING` | **Multi-row** subquery | N rows, 1 column | `student_id IN (SELECT …)` |
| In the `FROM` | Inline table | N rows, N columns | Summarising before joining |
| In the `SELECT` | **Scalar** subquery | 1 row, 1 column | A calculated value per row |
| With `EXISTS` | **Existence** subquery | Anything | "is there any row that…?" |

### 6.2 Single-row subqueries

They are used with the normal comparison operators (`=`, `<>`, `>`, `<`, `>=`, `<=`). The subquery must return **exactly one row and one column**; usually an aggregate function without `GROUP BY` guarantees it.

```sql
-- Average hours of the DAM modules: 132
SELECT code, name, hours
FROM   module
WHERE  programme_code = 'DAM'
AND    hours > (SELECT AVG(hours) FROM module WHERE programme_code = 'DAM')
ORDER  BY hours DESC, code;
```

| CODE | NAME | HOURS |
|---|---|---|
| 0485 | Programación | 256 |
| 0483 | Sistemas informáticos | 160 |
| 0484 | Bases de datos | 160 |

*3 rows*

> [!WARNING]
> If a single-row subquery returns **more than one**, Oracle raises `ORA-01427: single-row subquery returns more than one row`. It is the typical error of `WHERE hours > (SELECT hours FROM module WHERE programme_code = 'DAM')`: there are 10 DAM modules, so there are 10 values. The solution is either to summarise (`AVG`, `MAX`…) or to use a multi-row operator (`ANY`, `ALL`, `IN`).

Subqueries also work in the `HAVING`, when the condition on the group is compared with a global value:

```sql
-- Modules whose average mark is above the school's overall average (6.36)
SELECT module_id, COUNT(final_mark) AS marked, ROUND(AVG(final_mark), 2) AS average
FROM   enrolment
GROUP  BY module_id
HAVING AVG(final_mark) > (SELECT AVG(final_mark) FROM enrolment)
ORDER  BY average DESC
FETCH FIRST 5 ROWS ONLY;
```

| MODULE_ID | MARKED | AVERAGE |
|---|---|---|
| 21 | 4 | 8 |
| 20 | 5 | 7.4 |
| 5 | 7 | 7.21 |
| 24 | 5 | 6.85 |
| 22 | 5 | 6.8 |

*5 rows*

### 6.3 Multi-row subqueries: IN, ANY and ALL

| Operator | Meaning | Equivalent |
|---|---|---|
| `IN (subquery)` | Equal to **one** of the values | `= ANY` |
| `NOT IN (subquery)` | Different from **all** the values | `<> ALL` |
| `> ANY (subquery)` | Greater than **at least one**: greater than the **minimum** | `> MIN(…)` |
| `> ALL (subquery)` | Greater than **all**: greater than the **maximum** | `> MAX(…)` |
| `< ANY` / `< ALL` | Less than the maximum / less than the minimum | |

```sql
-- Students enrolled in Databases (code 0484, in any programme)
SELECT a.student_id, a.surnames || ', ' || a.name AS student, a.group_code
FROM   student a
WHERE  a.student_id IN (SELECT m.student_id
                        FROM   enrolment m
                               JOIN module mo ON mo.module_id = m.module_id
                        WHERE  mo.code = '0484')
ORDER  BY a.group_code, a.surnames;
```

| STUDENT_ID | STUDENT | GROUP_CODE |
|---|---|---|
| 5 | Brotons Soriano, Andrea | 1DAM |
| 6 | Cerdá Pérez, Tomás | 1DAM |
| 1 | Ferri Baeza, Adrián | 1DAM |
| 4 | Ferri Baeza, Paula | 1DAM |
| 2 | Iborra Ferri, Rubén | 1DAM |
| 7 | Quiles Marco, Valeria | 1DAM |
| 3 | Verdú Espí, Noelia | 1DAM |
| 18 | Alemany Pérez, Daniel | 1DAW |
| 16 | Espí Marco, Julia | 1DAW |
| 17 | Iborra Alemany, Jorge | 1DAW |
| 15 | Soriano Domènech, Manuel | 1DAW |
| 19 | Torregrosa Planelles, Alba | 1DAW |
| 14 | Valero Cerdá, Carla | 1DAW |

*13 rows*

```sql
-- DAW modules with more hours than the shortest ASIR module (96 h)
SELECT code, name, hours
FROM   module
WHERE  programme_code = 'DAW'
AND    hours > ANY (SELECT hours FROM module WHERE programme_code = 'ASIR')
ORDER  BY hours, code;
```

| CODE | NAME | HOURS |
|---|---|---|
| 0615 | Diseño de interfaces web | 120 |
| 0373 | Lenguajes de marcas y sistemas de gestión de información | 128 |
| 0612 | Desarrollo web en entorno cliente | 140 |
| 0483 | Sistemas informáticos | 160 |
| 0484 | Bases de datos | 160 |
| 0613 | Desarrollo web en entorno servidor | 160 |
| 0485 | Programación | 256 |

*7 rows*

> [!TIP]
> `ANY` and `ALL` are hard to read. Always translate them into the aggregate form before writing them: `> ANY` is `> (SELECT MIN(...))` and `> ALL` is `> (SELECT MAX(...))`. If in doubt, write the `MIN`/`MAX` version: it is equivalent and much clearer. The only practical difference appears with empty subqueries.

### 6.4 The NOT IN trap with nulls

```sql
-- Teachers who are NOT the tutor of any group
SELECT COUNT(*) AS num_rows
FROM   teacher
WHERE  teacher_id NOT IN (SELECT tutor_id FROM student_group);
```

| NUM_ROWS |
|---|
| 0 |

*1 row*

Zero rows, when we know there are seven teachers without a tutor group. **It is not an Oracle error**: it is the three-valued logic from the first part of the unit. The subquery returns six values, and one of them is `NULL` (2ASIR has no tutor). So:

```text
teacher_id NOT IN (105, 103, 106, NULL, 104, 107)
   ≡  teacher_id <> 105 AND … AND teacher_id <> NULL
   ≡  TRUE AND … AND UNKNOWN
   ≡  UNKNOWN   →  the WHERE lets no row through
```

There are two correct ways to write it:

```sql
-- (a) Exclude nulls from the subquery
SELECT teacher_id, surnames
FROM   teacher
WHERE  teacher_id NOT IN (SELECT tutor_id FROM student_group WHERE tutor_id IS NOT NULL)
ORDER  BY teacher_id;

-- (b) NOT EXISTS: immune to nulls (recommended)
SELECT p.teacher_id, p.surnames || ', ' || p.name AS teacher
FROM   teacher p
WHERE  NOT EXISTS (SELECT 1 FROM student_group g WHERE g.tutor_id = p.teacher_id)
ORDER  BY p.teacher_id;
```

| TEACHER_ID | TEACHER |
|---|---|
| 101 | Soler Ivars, Marta |
| 102 | Pastor Gil, Javier |
| 108 | Lillo Martí, Pablo |
| 109 | Ortiz Llorca, Carmen |
| 110 | Ramos Climent, Sergio |
| 111 | Vicent Ribes, Laura |
| 112 | Esteve Juan, David |

*7 rows*

> [!CAUTION]
> **`NOT IN` on a subquery that can return `NULL` is a design error waiting to happen.** The day someone leaves a foreign key null, the query will stop returning rows without giving any error. Use `NOT EXISTS` or add `IS NOT NULL` in the subquery. `IN` (the positive form) does not suffer from this problem: with nulls it simply does not match.

### 6.5 Correlated subqueries and EXISTS

A subquery is **correlated** when it refers to a column of the outer query. Conceptually it is evaluated **once for each row** of the outer query, with that row's value.

```sql
-- 2DAW enrolments whose mark is above the average of THEIR module
SELECT a.surnames || ', ' || a.name AS student, mo.code, m.final_mark,
       (SELECT ROUND(AVG(m2.final_mark), 2)
        FROM   enrolment m2
        WHERE  m2.module_id = m.module_id) AS module_average
FROM   enrolment m
       JOIN student a ON a.student_id = m.student_id
       JOIN module mo ON mo.module_id = m.module_id
WHERE  a.group_code = '2DAW'
AND    m.final_mark > (SELECT AVG(m2.final_mark)
                       FROM   enrolment m2
                       WHERE  m2.module_id = m.module_id)
ORDER  BY mo.code, m.final_mark DESC;
```

| STUDENT | CODE | FINAL_MARK | MODULE_AVERAGE |
|---|---|---|---|
| Carbonell Soriano, Elena | 0612 | 8.75 | 6.38 |
| Sala Brotons, Mateo | 0612 | 6.5 | 6.38 |
| Carbonell Soriano, Elena | 0613 | 7.25 | 5.8 |
| Amorós Guillem, Sara | 0613 | 6 | 5.8 |
| Verdú Castelló, Nicolás | 0614 | 8 | 4.9 |
| Sala Brotons, Mateo | 0614 | 7.5 | 4.9 |
| Sala Brotons, Mateo | 0615 | 9.25 | 6.75 |
| Amorós Guillem, Sara | 0615 | 7.25 | 6.75 |
| Planelles Marco, Sofía | 0615 | 7 | 6.75 |

*9 rows*

The correlation is in `m2.module_id = m.module_id`: `m` is the outer row and `m2` goes through all the enrolments of **that** module. Without the correlation, the average would be the school's overall average and the result different.

**`EXISTS`** is an operator that only asks whether the subquery returns **at least one row**; it does not look at the values. That is why `SELECT 1` (or `SELECT *`) is written inside: it makes no difference.

```sql
-- Students with at least one unjustified absence
SELECT a.student_id, a.surnames || ', ' || a.name AS student, a.group_code
FROM   student a
WHERE  EXISTS (SELECT 1
               FROM   absence f
                      JOIN enrolment m ON m.enrolment_id = f.enrolment_id
               WHERE  m.student_id = a.student_id
               AND    f.justified  = 'N')
ORDER  BY a.group_code, a.surnames
FETCH FIRST 6 ROWS ONLY;
```

| STUDENT_ID | STUDENT | GROUP_CODE |
|---|---|---|
| 25 | Iborra Torregrosa, Diego | 1ASIR |
| 27 | Tomás Vidal, Álex | 1ASIR |
| 6 | Cerdá Pérez, Tomás | 1DAM |
| 1 | Ferri Baeza, Adrián | 1DAM |
| 7 | Quiles Marco, Valeria | 1DAM |
| 3 | Verdú Espí, Noelia | 1DAM |

*6 rows*

| Technique | When to prefer it |
|---|---|
| `JOIN` | You need to **show** columns from the other table |
| `IN (subquery)` | You only filter, the subquery is small and returns no nulls |
| `EXISTS` | You only filter, the subquery is large or correlated; or there are nulls |
| `NOT EXISTS` | "There is none that…": always preferable to `NOT IN` |
| `LEFT JOIN … IS NULL` | Same as `NOT EXISTS`; choose whichever your team reads better |

> [!NOTE]
> A join can **duplicate** rows if the other table has several matches; `EXISTS` never does, because it only asks whether there is any. If a query with `JOIN` returns repeated rows and all you wanted was to filter, change it to `EXISTS` instead of adding a `DISTINCT`.

{{< sesion n="9" h="1" tipo="t" >}}Query optimisation: the execution plan{{< /sesion >}}

## 7. Query Optimisation and the Execution Plan

### 7.1 What optimising means

Criterion RA4.g asks you to apply optimisation criteria. Optimising is **not** writing the shortest query: it is getting the DBMS to read **less data** to answer the same question, and checking it with measurements.

In Oracle, what decides **how** a query is executed is the **cost-based optimiser** (CBO). You write *what* you want (SQL is declarative) and it chooses the plan: which table to read first, whether to use an index and which join algorithm to apply. Its decisions are based on the table **statistics** (number of rows, distinct values, distribution). If the statistics are out of date, the plan can be terrible.

### 7.2 Getting the execution plan

{{< sgbd "Oracle 26ai" >}}

```sql
-- Option 1: EXPLAIN PLAN (does not run the query, it only analyses it)
EXPLAIN PLAN FOR
SELECT a.group_code, COUNT(*) AS enrolments
FROM   enrolment m JOIN student a ON a.student_id = m.student_id
GROUP  BY a.group_code;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

```sql
-- Option 2: AUTOTRACE in SQLcl or SQL*Plus (runs it and shows plan + real statistics)
SET AUTOTRACE ON EXPLAIN STATISTICS
SET TIMING ON
SELECT ... ;
SET AUTOTRACE OFF
```

| Tool | How | What it gives |
|---|---|---|
| **SQL Developer / VS Code** | *Explain plan* (`F10`) | Estimated plan, as a tree |
| **SQL Developer** | *Autotrace* (`F6`) | **Real** plan plus reads and sorts |
| **SQLcl / SQL\*Plus** | `EXPLAIN PLAN` + `DBMS_XPLAN.DISPLAY` | Text plan, easy to save as evidence |
| **Any** | `DBMS_XPLAN.DISPLAY_CURSOR` | Plan actually used in the last execution |

### 7.3 Reading a plan

A plan looks like this (the exact values of `Rows`, `Bytes`, `Cost` and `Time` depend on the statistics, the version and the machine, so **yours will not be identical**):

```text
-------------------------------------------------------------------------------
| Id | Operation            | Name      | Rows | Bytes | Cost (%CPU)| Time     |
-------------------------------------------------------------------------------
|  0 | SELECT STATEMENT     |           |    5 |    65 |     7  (15)| 00:00:01 |
|  1 |  HASH GROUP BY       |           |    5 |    65 |     7  (15)| 00:00:01 |
|* 2 |   HASH JOIN          |           |  143 |  1859 |     6   (0)| 00:00:01 |
|  3 |    TABLE ACCESS FULL | STUDENT   |   32 |   288 |     3   (0)| 00:00:01 |
|  4 |    TABLE ACCESS FULL | ENROLMENT |  143 |   572 |     3   (0)| 00:00:01 |
-------------------------------------------------------------------------------
```

How to read it:

- **From the inside out and from top to bottom**: first the most indented operations (3 and 4), then the one that uses them (2), and so on up to 0.
- **`Rows`** is the **estimated cardinality**: how many rows the optimiser thinks that step will return. If the estimate is far from reality, the statistics are bad and the plan will be bad.
- **`Cost`** is a **relative** estimate of the effort (disk reads and CPU). It is used to compare two plans for the **same** query; it is not a time and cannot be compared between different queries.

Operations you should recognise:

| Operation | What it does | When it is a good sign |
|---|---|---|
| `TABLE ACCESS FULL` | Reads the **whole** table | Small tables, or when a large part of the rows is needed |
| `INDEX UNIQUE SCAN` | Locates **one** row through a unique index | Search by primary key: optimal |
| `INDEX RANGE SCAN` | Goes through a stretch of the index | Selective filter: almost always what you want |
| `TABLE ACCESS BY INDEX ROWID` | Goes to the table for the rows the index pointed to | Normal after a `RANGE SCAN` |
| `INDEX FAST FULL SCAN` | Reads the whole index instead of the table | When the index already has all the requested columns |
| `NESTED LOOPS` | For each row of A, searches in B (usually through an index) | A returns few rows and B is indexed |
| `HASH JOIN` | Builds a *hash* table with the small table and scans the large one | Joining large tables: normal and efficient |
| `MERGE JOIN` | Sorts both inputs and goes through them in parallel | When they are already sorted |
| `SORT ORDER BY` / `HASH GROUP BY` | Sorts / groups | Normal; watch whether it uses a lot of memory |

> [!NOTE]
> In EduGest, with 32 students and 143 enrolments, **the right thing is for `TABLE ACCESS FULL` to appear**. Reading a whole 143-row table costs a single block read; using an index would cost more. The optimiser ignoring your indexes on tiny tables is not a fault: it is the right decision. To see measurable differences you need volume, and that is what **practical 4.11** builds with a 500,000-row table.

### 7.4 Indexes and joins

Oracle creates indexes automatically for `PRIMARY KEY` and `UNIQUE`, but **not** for foreign keys. Since foreign keys are precisely the columns tables are joined on, indexing them is the first optimisation measure for any schema. EduGest already does so in script 01:

```sql
CREATE INDEX ix_enrolment_module ON enrolment (module_id);
CREATE INDEX ix_student_group    ON student (group_code);
CREATE INDEX ix_teaches_teacher  ON teaches (teacher_id);
```

| Worth indexing | Not worth indexing |
|---|---|
| Foreign keys used in joins | Very small tables |
| Very selective columns in the `WHERE` | Columns with few distinct values (`shift`, `justified`) |
| `ORDER BY` columns over large results | Columns that are constantly updated |
| Sets of columns of a critical query (covering index) | "Just in case": every index slows down `INSERT`s |

### 7.5 How to ruin an index without realising

An index on `column` can only be used if the `WHERE` compares **the column as it is**. If you apply a function or an operation to it, the index becomes useless because Oracle would have to evaluate the function on every row to know which ones match:

```sql
-- (a) CANNOT use an index on enrolment_date: there is a function on top
SELECT * FROM enrolment WHERE TRUNC(enrolment_date) = DATE '2025-09-15';

-- (b) CAN: the column appears unmodified, the range is equivalent
SELECT * FROM enrolment
WHERE  enrolment_date >= DATE '2025-09-15'
AND    enrolment_date <  DATE '2025-09-16';
```

```sql
-- (c) Implicit conversion: student_number is CHAR(8) and is compared with a number
SELECT * FROM student WHERE student_number = 10450037;    -- does not use the index
SELECT * FROM student WHERE student_number = '10450037';  -- uses it
```

Other common index destroyers:

| Pattern | Why it does not use the index | Alternative |
|---|---|---|
| `UPPER(email) = 'A@B.ES'` | Function on the column | Function-based index: `CREATE INDEX … ON student (UPPER(email))` |
| `LIKE '%web%'` | The leading wildcard prevents traversing the tree | Text search (`Oracle Text`) or rethinking the data |
| `final_mark + 1 > 6` | Operation on the column | `final_mark > 5` |
| `group_code <> '1DAM'` | Not very selective: returns almost everything | A full scan is usually correct |
| `WHERE col IS NULL` | B\*Tree indexes do not index rows whose columns are all null | Composite or function-based index |

> [!IMPORTANT]
> A condition that can use an index is called **"sargable"**. The rule of thumb is: **leave the column alone on one side of the operator** and move all the calculations to the other side.

### 7.6 Statistics

```sql
-- Recalculate the statistics of a table (necessary after a bulk load)
EXEC DBMS_STATS.GATHER_TABLE_STATS(USER, 'ENROLMENT');

-- The whole schema
EXEC DBMS_STATS.GATHER_SCHEMA_STATS(USER);

-- Check when they were gathered and what Oracle thinks is in the table
SELECT table_name, num_rows, blocks, last_analyzed
FROM   user_tables
ORDER  BY table_name;
```

Oracle gathers statistics automatically in a nightly maintenance window, but **after loading or deleting many rows you have to gather them by hand**: if the optimiser thinks the table has 0 rows and it actually has half a million, it will choose a catastrophic `NESTED LOOPS`.

### 7.7 Before and after: a measurable example

This is the experiment from practical 4.11, summarised. On a `PORTAL_ACCESS` table with **500,000 generated rows**, the query `SELECT COUNT(*) FROM portal_access WHERE student_id = 1234` returns **100 rows**, that is, 0.02% of the table: a very selective filter.

| Situation | Plan operation | Blocks read | Interpretation |
|---|---|---|---|
| **Without an index** | `TABLE ACCESS FULL PORTAL_ACCESS` | The whole table | Reads 500,000 rows to keep 100 |
| **With the index** `ix_access_student (student_id)` | `INDEX RANGE SCAN ix_access_student` | A few index blocks | It only goes through the stretch of the index; since `COUNT(*)` is requested, it does not even visit the table |

The estimated cost drops by two orders of magnitude, and so does the time. But the same index does **not** help with `WHERE section = 'MARKS'`, which returns 20% of the rows: there the optimiser prefers the full scan, and rightly so, because going back and forth to the index 100,000 times is more expensive than reading the table in one pass.

> [!WARNING]
> Always measure each query **two or three times** and keep the last ones: the first execution loads the blocks into Oracle's cache and is artificially slow. And remember that `Cost` is an **estimate**, not a time: the definitive test is the response time and the number of blocks read (`SET AUTOTRACE ON STATISTICS`).

### Chart: block reads with and without an index

{{< grafico tipo="barras" titulo="Blocks read to locate one row (simplified model)" datos="No index · 1 million rows=10000;With index · 1 million=4;No index · 100 million=1000000;With index · 100 million=5" unidad="blocks" log="true" nota="Model: 100 rows per block and a B-tree with about 200 keys per node. Press the button to switch to a logarithmic scale." >}}

Try the model with other sizes:

{{< coste-busqueda >}}

### 7.8 Checklist before accepting a query

- [ ] It returns the number of rows you predicted.
- [ ] Every table in the `FROM` has its matching condition: no accidental Cartesian product.
- [ ] Outer joins are not cancelled out by a filter in the `WHERE`.
- [ ] `COUNT`s and `SUM`s over optional tables use a column of that table and are protected with `NVL` where appropriate.
- [ ] Only the necessary columns are requested; no `SELECT *` in a report.
- [ ] Filters are applied as early as possible (in the `WHERE`, not in the `HAVING`).
- [ ] The `WHERE` conditions leave the column alone: there are no functions or implicit conversions on indexed columns.
- [ ] There are indexes on the foreign keys involved in the joins.
- [ ] The execution plan has been looked at and every operation is understood.
- [ ] The query carries a comment with the question it answers and the expected number of rows.

---

## 8. Common Errors

| Symptom | Cause | Solution |
|---|---|---|
| `ORA-00979: not a GROUP BY expression` | A column in the `SELECT` is neither in the `GROUP BY` nor an aggregate | Add it to the `GROUP BY`, remove it from the `SELECT` or summarise it with `MIN`, `MAX` or `LISTAGG` |
| `ORA-00937: not a single-group group function` | A normal column is mixed with an aggregate **without** `GROUP BY` | Add the `GROUP BY` or remove the column |
| `ORA-00934: group function is not allowed here` | An aggregate in the `WHERE`, in the `GROUP BY` or in a constraint | Conditions on aggregates go in the `HAVING` |
| `ORA-00918: column ambiguously defined` | A column with the same name in two joined tables, unqualified | Use table aliases and qualify **all** the columns |
| `ORA-00904: invalid identifier` | `SELECT` alias used in the `WHERE` or the `HAVING`, or a misspelt column | Repeat the expression, or name it with a subquery in the `FROM` |
| `ORA-01427: single-row subquery returns more than one row` | Subquery compared with `=`, `>`… that returns several rows | Summarise with `AVG`/`MAX`, or use `IN`, `ANY` or `ALL` |
| `ORA-25154: column part of USING clause cannot have qualifier` | The common column of a `USING` has been qualified | Write it without an alias, or switch to `JOIN … ON` |
| The query returns **far more** rows than expected | A join condition is missing (Cartesian product) | Check that there are N−1 `ON` conditions for N tables |
| An outer join "does not work" | A filter in the `WHERE` on the optional table has turned it into an inner join | Move the condition to the `ON` |
| A `COUNT` is 1 where it should be 0 | `COUNT(*)` in a `LEFT JOIN` counts the row without a match | Count a column of the optional table |
| `NOT IN` returns nothing and gives no error | The subquery contains a `NULL` | Use `NOT EXISTS` or add `IS NOT NULL` to the subquery |

---

## 9. Good Practices

- **Write the question before the SQL.** A query without a clear question behind it cannot be checked or reviewed.
- **Predict the number of rows** before running it and compare afterwards. It is the most cost-effective check there is.
- **Build joins one at a time**, checking the count at each step.
- **Always use `JOIN … ON`**, never the comma syntax or `(+)`, and never `NATURAL JOIN`.
- **Short, meaningful table aliases**, and every column qualified.
- **In the `ON`, what matches; in the `WHERE`, what filters.** In outer joins this separation is not a matter of style: it changes the result.
- **Filter as early as possible:** in the `WHERE`, not in the `HAVING`; and do not filter in the application what the DBMS can filter.
- **Beware of nulls in aggregates.** Decide and document whether a no-show counts as zero or does not count.
- **Prefer `NOT EXISTS` to `NOT IN`** when the subquery may return nulls.
- **Name calculated columns** with understandable aliases: that is what whoever reads the report will see.
- **Look at the execution plan** of any query that will be run regularly, and save it as evidence when you optimise.
- **Comment the queries you hand in**: what they answer, what decisions you made and how many rows they return.

---

{{< tarjetas titulo="Review the terms of unit 4" >}}
- t: "INNER JOIN"
  d: "Returns only the rows that have a match in both tables."
- t: "LEFT JOIN"
  d: "Keeps all the rows of the left table, with NULL if there is no match."
- t: "HAVING"
  d: "Filter applied to groups, after GROUP BY."
- t: "Correlated subquery"
  d: "Subquery that uses columns from the outer query and is evaluated row by row."
{{< /tarjetas >}}

## 10. Summary

| Concept | Key idea | Essential syntax |
|---|---|---|
| Aggregate functions | Turn many rows into one value; **ignore nulls** except `COUNT(*)` | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` |
| `GROUP BY` | One row per group; in the `SELECT`, only what is grouped or aggregated | `GROUP BY col1, col2` |
| `HAVING` | Filters **groups**; `WHERE` filters **rows** | `HAVING COUNT(*) >= 3` |
| Logical order | `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY` | — |
| Cartesian product | All combinations; accidental = error, deliberate = grid | `CROSS JOIN` |
| Inner join | Only the rows that match | `JOIN t ON cond` |
| Outer join | Keeps rows without a match, with `NULL` | `LEFT` / `RIGHT` / `FULL OUTER JOIN` |
| Anti-join | Finding what does not exist | `LEFT JOIN … WHERE t.pk IS NULL` |
| Self-join | A table with itself, with **two aliases** | `FROM teacher p JOIN teacher j ON …` |
| Subquery | A `SELECT` inside another; single-row, multi-row or correlated | `IN`, `ANY`, `ALL`, `EXISTS` |
| Optimisation | Read less data; measure it with the plan | `EXPLAIN PLAN FOR` + `DBMS_XPLAN.DISPLAY` |

Ideas worth remembering:

1. If a query returns more rows than expected, **a join condition is missing**.
2. If it returns fewer, **there is a filter too many** or **an outer join is missing**.
3. `COUNT(*)` and `COUNT(column)` are not the same, and in a `LEFT JOIN` the difference is exactly what you want.
4. `NULL` is still the cause of half the surprises: in `AVG`, in `NOT IN` and in outer joins.

---

## 11. Self-Assessment

{{< quiz >}}
- q: "`ENROLMENT` has 143 rows, 6 with a null `final_mark`. Which pair of values does `SELECT AVG(final_mark), SUM(final_mark)/COUNT(*) FROM enrolment` return?"
  options: ["Both the same value", "6.36 and 6.09: `AVG` divides by 137 and the expression by 143", "6.09 and 6.36", "`AVG` gives an error because there are nulls"]
  answer: 1
  explain: "`AVG` ignores nulls and divides by the 137 marked enrolments; `COUNT(*)` counts the 143 rows, so the second expression treats no-shows as zeros. They answer different questions."
- q: "Which of these queries is correct in Oracle?"
  options: ["`SELECT group_code, name, COUNT(*) FROM student GROUP BY group_code`", "`SELECT group_code, COUNT(*) FROM student WHERE COUNT(*) > 3 GROUP BY group_code`", "`SELECT group_code, COUNT(*) AS n FROM student GROUP BY group_code HAVING COUNT(*) > 3 ORDER BY n`", "`SELECT group_code, COUNT(*) AS n FROM student GROUP BY group_code HAVING n > 3`"]
  answer: 2
  explain: "The first gives ORA-00979 (`name` is not grouped); the second, ORA-00934 (aggregate in the `WHERE`); the fourth fails because the alias `n` does not exist yet when the `HAVING` is evaluated. In the `ORDER BY`, which comes last, it can be used."
- q: "`PROGRAMME` has 4 rows and `STUDENT_GROUP` 6, and the 6 groups belong to 3 of the programmes. How many rows does `SELECT * FROM programme c LEFT JOIN student_group g ON g.programme_code = c.programme_code` return?"
  options: ["4", "6", "7", "24"]
  answer: 2
  explain: "The 6 real pairs plus one row for SMR, which has no groups, with the `STUDENT_GROUP` columns set to `NULL`: 7. The 24 rows would be the Cartesian product (4 × 6)."
- q: "Why does `SELECT g.group_code, p.surnames FROM student_group g LEFT JOIN teacher p ON p.teacher_id = g.tutor_id WHERE p.department_id = 1` lose the group without a tutor?"
  options: ["Because `LEFT JOIN` does not keep rows without a match", "Because the `WHERE` condition is evaluated after the join and `NULL = 1` is `UNKNOWN`", "Because `OUTER` is missing", "Because `department_id` is a foreign key"]
  answer: 1
  explain: "The `LEFT JOIN` creates the row with the `TEACHER` columns set to `NULL`, and the `WHERE` discards it because the condition is not `TRUE`. To keep it, the condition on the optional table must go in the `ON`."
- q: "In `GROUP BY g.group_code` over a `STUDENT_GROUP LEFT JOIN STUDENT`, what does `COUNT(*)` return for a group without students?"
  options: ["0", "1, because the row exists even though it has no STUDENT data", "NULL", "It depends on the Oracle version"]
  answer: 1
  explain: "The outer join generates a row for that group, so `COUNT(*)` is 1. To get 0 you have to count a column of the optional table: `COUNT(a.student_id)`."
- q: "When is `EXISTS` preferable to a `JOIN`?"
  options: ["Always: `EXISTS` is faster", "When you only want to filter and not show columns from the other table, especially if it could duplicate rows", "When the other table has a composite primary key", "Never: `EXISTS` is old syntax"]
  answer: 1
  explain: "`EXISTS` only checks whether there is any matching row, so it does not duplicate rows or force you to add `DISTINCT`. If you need to **show** data from the other table, you need a `JOIN`."
- q: "A query on a 500,000-row table uses `WHERE TRUNC(access_time) = DATE '2024-03-15'` and the plan shows `TABLE ACCESS FULL` even though there is an index on `access_time`. Why?"
  options: ["Because the index is damaged", "Because the `TRUNC` function is applied to the column and the index indexes the unmodified column", "Because statistics are missing", "Because `DATE` cannot be indexed"]
  answer: 1
  explain: "A function on the column prevents the index from being used: it would have to be evaluated on every row. It is fixed with a date range (`>= … AND < …`) or by creating an index based on the function `TRUNC(access_time)`."
{{< /quiz >}}

## References

- [Oracle AI Database 26ai: SQL Language Reference, *SELECT*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SELECT.html): full syntax of `JOIN`, `GROUP BY`, `HAVING`, subqueries and set operators.
- [Oracle AI Database 26ai: SQL Language Reference, *Aggregate Functions*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Aggregate-Functions.html).
- [Oracle AI Database 26ai: SQL Language Reference, *Analytic Functions*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Analytic-Functions.html).
- [Oracle AI Database 26ai: SQL Language Reference, *CREATE VIEW*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/CREATE-VIEW.html).
- [Oracle AI Database 26ai: SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/tgsql/): optimiser, execution plans, indexes and statistics.
- [Oracle AI Database 26ai: Database PL/SQL Packages and Types Reference, *DBMS_XPLAN*](https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/DBMS_XPLAN.html).
- [Royal Decree 1629/2009, of 30 October](https://www.boe.es/eli/es/rd/2009/10/30/1629) (Spanish): minimum teaching content for module 0372 Database Management (RA4 and RA3).
