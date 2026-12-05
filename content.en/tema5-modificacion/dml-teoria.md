---
title: "Theory · Data modification and transactions"
weight: 10
bookToc: true
---

# Unit 5 · Data Manipulation, Transactions and Concurrency

## Unit summary

So far we have **designed** (Unit 2), **implemented** the structure (Unit 3) and **queried** the data (Unit 4). In this unit we learn to **modify** the contents of the database: adding, changing and deleting rows, loading the result of a query into a table and merging data that arrives from an external file.

A badly written query returns a wrong result: you fix it and run it again. A badly written modification **destroys real information**, and the DBMS does not ask for confirmation. That is why the second half of the unit is not about new statements, but about the safety net that surrounds them: the **transaction**. A transaction lets you group several modifications so that **all or none** of them are applied, undo them if something goes wrong and isolate our work from that of the other people using the database at the same moment.

The unit makes heavy use of what you learnt in Unit 4: inside an `UPDATE` or a `DELETE` we will write the same joins and subqueries we used in the `SELECT`. And it prepares the second part of the unit, where modifications are grouped into repeatable **scripts**.

All the examples run on the **EDUGEST** reference schema loaded with the [project scripts](/guia/proyecto-edugest#4-downloadable-scripts) and on its data for the 2025-26 academic year (32 students, 143 enrolments, 46 absences). Each example states the number of affected rows you should get.

{{< ra "RA2:g" "RA5:a,b,c,d,f,g,h" >}}

### Learning objectives

By the end of this unit you will be able to:

- Identify the tools and statements that modify the contents of a database.
- Insert, update and delete rows with SQL, always checking the number of affected rows.
- Write modifications whose conditions and values come from other tables using subqueries.
- Load the result of a query into a table and merge external data with `MERGE`.
- Explain what a transaction is and the four ACID properties on a real case.
- Commit and undo, fully or partially, the changes of a transaction with `COMMIT`, `ROLLBACK` and `SAVEPOINT`.
- Recognise the problems of concurrent access and the effects of Oracle's locking policies.
- Diagnose and prevent lock waits and deadlocks.

### Schedule

This part of the unit takes **18 classroom hours** (9 of theory and 9 of practice). It is the basis of RA5 (the one with the greatest weight in the module): make the most of the practical sessions,
which require **two Oracle sessions open at the same time**.

{{< sesiones unidad="T5" horas="18" parte="Data modification and transactions" >}}
items:
  - {h: 2, tipo: T, t: "Modifying data: tools, INSERT", ref: "§1 and §2"}
  - {h: 2, tipo: P, t: "Additions, changes and removals in EduGest", ref: "Practical 5.1"}
  - {h: 2, tipo: T, t: "UPDATE, DELETE and TRUNCATE", ref: "§3 and §4"}
  - {h: 2, tipo: P, t: "Modifications with subqueries", ref: "Practical 5.3"}
  - {h: 2, tipo: T, t: "INSERT … SELECT, CTAS and MERGE", ref: "§5"}
  - {h: 1, tipo: P, t: "Copies, history tables and loading marks with MERGE", ref: "Practicals 5.2 and 5.6"}
  - {h: 1, tipo: T, t: "Transactions, ACID, COMMIT, ROLLBACK and SAVEPOINT", ref: "§6 and §7 · transactions lab"}
  - {h: 1, tipo: P, t: "Transactions lab", ref: "Practical 5.4"}
  - {h: 1, tipo: T, t: "Concurrency, locks and deadlocks", ref: "§8 and §9"}
  - {h: 1, tipo: P, t: "Two sessions, one piece of data: concurrency and locks", ref: "Practical 5.5"}
  - {h: 1, tipo: T, t: "Referential integrity and deferred constraints", ref: "§10"}
  - {h: 2, tipo: P, t: "Modifications in EduGest", ref: "EduGest-5 project"}
autonomo:
  - "Finish at home the modifications in practical 5.3 there was no time for"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}

> [!IMPORTANT]
> Study this unit with **two Oracle sessions open**. Half of the concepts (locks, waits, deadlocks, read consistency) can only be understood by seeing how one session affects the other. And from today, acquire a professional reflex: **before every `UPDATE` or `DELETE`, run the `SELECT` with the same `WHERE`**. If the `SELECT` does not return exactly what you expect, neither will the modification.

---


{{< sesion n="1" h="2" tipo="t" >}}Modifying data: tools, INSERT{{< /sesion >}}

## 1. Modifying Data: Tools and Responsibility

### 1.1 The data manipulation language

**DML** (*Data Manipulation Language*) is the part of SQL that works with the **contents** of tables, not with their structure:

| Statement | What it does | Section |
|---|---|---|
| `SELECT` | Queries rows (does not modify them) | Unit 4 |
| `INSERT` | Adds new rows | §2, §5 |
| `UPDATE` | Changes values in existing rows | §3 |
| `DELETE` | Removes rows | §4 |
| `MERGE` | Inserts, updates or deletes depending on whether the row exists | §5 |

Alongside it is **TCL** (*Transaction Control Language*): `COMMIT`, `ROLLBACK`, `SAVEPOINT` and `SET TRANSACTION`, which decide **when** the changes become permanent (§6 and §7).

### 1.2 Why a modification is more dangerous than a query

Compare these two statements, which differ by a single word:

```sql
SELECT * FROM enrolment WHERE student_id = 7;   -- 5 rows: information
DELETE FROM enrolment WHERE student_id = 7;     -- 5 rows: less information
```

A mistaken `SELECT` **leaves no trace**. A mistaken `DELETE`:

- does not ask for confirmation: Oracle runs exactly what you ask it to;
- can drag along rows from other tables through `ON DELETE CASCADE` foreign keys (§4.5);
- if someone else runs a `COMMIT` from their graphical tool, it becomes **irreversible**;
- and on a large table it can take long enough to block the whole application (§8).

The most expensive mistake of all is also the easiest to make: **forgetting the `WHERE`**.

```sql
UPDATE enrolment SET final_mark = 5;   -- 143 rows: every mark in the school set to 5
```

> [!CAUTION]
> `UPDATE` and `DELETE` **without `WHERE`** affect **all** the rows in the table. It is not a syntax error, so Oracle gives no warning: it is perfectly valid SQL. On a production server, this oversight is an incident that gets reported to management.

### 1.3 The professional rule: SELECT first

Before writing a modification, write the query that **selects the same rows** and check that they are the ones you think:

```sql
-- 1. Which rows am I going to delete? (prior check)
SELECT absence_id, enrolment_id, absence_date, hours, justified
FROM   absence
WHERE  justified = 'S'
AND    absence_date < DATE '2025-11-01'
ORDER  BY absence_id;
```

{{< sgbd "Oracle 26ai" >}}

| ABSENCE_ID | ENROLMENT_ID | ABSENCE_DATE | HOURS | JUSTIFIED |
|---|---|---|---|---|
| 1 | 10060 | 31/10/2025 | 2 | S |
| 17 | 10136 | 10/10/2025 | 1 | S |
| 31 | 10143 | 29/10/2025 | 1 | S |
| 36 | 10129 | 29/09/2025 | 1 | S |
| 39 | 10099 | 18/09/2025 | 1 | S |

*5 rows*

```sql
-- 2. The modification, with the SAME WHERE
DELETE FROM absence
WHERE  justified = 'S'
AND    absence_date < DATE '2025-11-01';
-- 5 rows deleted

-- 3. Check afterwards
SELECT COUNT(*) FROM absence;   -- 41 (there were 46)
```

If the number of affected rows **does not match** the prior check, do not commit: run `ROLLBACK` and review the condition.

> [!TIP]
> Turn a `SELECT` into a `DELETE` without rewriting anything: first write the `SELECT ... FROM ... WHERE ...`, test it and then replace only `SELECT list FROM` with `DELETE FROM`. For an `UPDATE`, keep the `WHERE` intact and add the `SET`. It is the most reliable way not to get the condition wrong.

### 1.4 Tools

Criterion RA5.a asks you to identify the **tools and statements** for modifying data. In Oracle the usual ones are:

| Tool | How data is modified | What to watch |
|---|---|---|
| **SQL worksheet** (SQL Developer, VS Code with the *Oracle SQL Developer Extension*) | Writing DML and running it with `Ctrl+Enter` | The *auto-commit* setting and the affected-rows counter |
| **The *Data* tab** of a table (grid editing) | Typing directly over the cells, as in a spreadsheet; `F11` commits, `F12` rolls back | That the tool generates DML for you: review it in the *Statement Log* |
| **Import wizard** (*Import Data* from CSV or Excel) | Generates `INSERT`s or a batch load | The type of each column and the rejected rows |
| **SQLcl / SQL\*Plus** | `.sql` scripts run with `@file` | `WHENEVER SQLERROR`, `SPOOL` and the explicit `COMMIT` |
| **Data Pump** (`expdp`, `impdp`) | Bulk loading and unloading of whole schemas | It is an administration operation, not for daily use |

Grid editing is convenient for fixing a single value, but it is **not traceable**: nobody can review it, repeat it on another server or put it under version control. Any change that is part of a school procedure must be in a `.sql` script (second part of the unit).

> [!WARNING]
> **Turn off auto-commit.** In SQL Developer: *Tools → Preferences → Database → Worksheet → Autocommit*. With auto-commit on, every statement commits itself and **`ROLLBACK` is no longer any use**: you lose the safety net exactly when you need it most. In SQLcl you check it with `SHOW AUTOCOMMIT` and turn it off with `SET AUTOCOMMIT OFF`.

### 1.5 Test environment and prior backup

| Before modifying… | Ask yourself |
|---|---|
| Which database am I connected to? | `SELECT sys_context('USERENV','DB_NAME'), user FROM dual;` |
| Do I have a copy of the rows I am going to touch? | `CREATE TABLE bak_enrolment AS SELECT * FROM enrolment;` (§5.2) |
| Have I tested the script in a test environment? | Never run a script for the first time in production |
| Can I undo it? | As long as there is no `COMMIT`, yes; afterwards, only with the copy or with *Flashback* |
| Has someone else reviewed it? | For bulk changes, peer review prevents incidents |

{{% details title="What if I have already committed by mistake?" %}}
Oracle offers **Flashback Query**, which queries the past state of a table as long as the *undo* information is still available:

```sql
SELECT * FROM enrolment AS OF TIMESTAMP SYSTIMESTAMP - INTERVAL '10' MINUTE
WHERE  student_id = 7;
```

With that query the lost rows can be reinserted. There is also `FLASHBACK TABLE enrolment TO TIMESTAMP ...`, which requires `ROW MOVEMENT` enabled. **It is not a backup**: it depends on the size and retention of the *undo* tablespace and, once that time has passed, the data can no longer be recovered (§7.5).
{{% /details %}}

---

## 2. Inserting Rows: `INSERT`

### 2.1 Purpose and syntax

`INSERT` adds rows to a table. It has two forms: one row with literal values (`VALUES`) or as many rows as a query returns (`SELECT`, §5.1).

```text
INSERT INTO table [(column1, column2, ...)]
VALUES (value1, value2, ...);
```

| Component | Meaning |
|---|---|
| `INSERT INTO table` | Table that receives the row |
| `(column1, ...)` | **List of columns** to be filled in, in any order you like |
| `VALUES (...)` | One value for each column in the list, in the same order and of the right type |
| omitted columns | Take their `DEFAULT` if they have one and `NULL` otherwise |

### 2.2 Simple example: with a column list

{{< sgbd "Oracle 26ai" >}}

```sql
INSERT INTO student (student_number, id_card, name, surnames, birth_date,
                     email, town, group_code)
VALUES ('10452001', '48123456J', 'Marina', 'López Ortega', DATE '2007-03-14',
        'marinalopez@alu.edugest.es', 'Alicante', '1DAM');
-- 1 row created

SELECT student_id, student_number, name, surnames, phone, group_code
FROM   student
WHERE  student_number = '10452001';
```

| STUDENT_ID | STUDENT_NUMBER | NAME | SURNAMES | PHONE | GROUP_CODE |
|---|---|---|---|---|---|
| 1001 | 10452001 | Marina | López Ortega | *(null)* | 1DAM |

*1 row*

Notice two things:

1. **We have not specified `student_id`** and yet the row has the value `1001`. It is EduGest's **identity column**, declared in Unit 3 as `GENERATED BY DEFAULT ON NULL AS IDENTITY (START WITH 1001)`: Oracle generates the identifier. The sample data uses the numbers 1 to 32 because it was loaded with explicit identifiers, and the internal sequence is still at 1001.
2. **`phone` has been left `NULL`**, because it does not appear in the column list and has no default value.

> [!IMPORTANT]
> In professional code the **column list is mandatory**, even though SQL lets you omit it. Without it, the `INSERT` depends on the physical order of the columns: the day someone adds a column with `ALTER TABLE`, every insert in the application will stop working or, worse, will store the values in the wrong columns.

### 2.3 Without a column list

```sql
-- Valid, but fragile: you have to give a value for ALL the columns, in their exact order
INSERT INTO programme VALUES ('COME', 'Comercio Internacional', 'SUPERIOR', 2000);
-- 1 row created
```

It is only acceptable in automatically generated initial load scripts, where the order is guaranteed.

### 2.4 Default values, `DEFAULT` and `NULL`

EduGest's `ENROLMENT` table has three columns with their own behaviour: `enrolment_id` (identity from 20001), `enrolment_date` (`DEFAULT SYSDATE`) and `attempt` (`DEFAULT 1`).

```sql
INSERT INTO enrolment (student_id, module_id, academic_year)
VALUES (1001, 2, '2026-27');
-- 1 row created: enrolment_id = 20001, enrolment_date = today,
--                attempt = 1, final_mark = NULL
```

| How you write it | Result |
|---|---|
| Omitting the column | The `DEFAULT` is applied; if there is none, `NULL` |
| `DEFAULT` as the value | The `DEFAULT` is applied explicitly: `VALUES (..., DEFAULT, ...)` |
| `NULL` as the value | `NULL` is stored **even if the column has a `DEFAULT`**… |
| …except with `DEFAULT ON NULL` | Then an explicit `NULL` also triggers the default value |

```sql
-- attempt explicitly null: ORA-01400, because the column is NOT NULL
INSERT INTO enrolment (student_id, module_id, academic_year, attempt)
VALUES (1001, 3, '2026-27', NULL);
-- ORA-01400: cannot insert NULL into ("EDUGEST"."ENROLMENT"."ATTEMPT")

-- The correct way to ask for the default value
INSERT INTO enrolment (student_id, module_id, academic_year, attempt)
VALUES (1001, 3, '2026-27', DEFAULT);
-- 1 row created: attempt = 1
```

> [!WARNING]
> `DEFAULT` and `NULL` are not equivalent. `DEFAULT SYSDATE` only takes effect if the column **does not appear** in the `INSERT`. If you write `NULL`, Oracle stores the null and, if the column is `NOT NULL`, the statement fails with **ORA-01400**. Remember too that in Oracle the empty string `''` **is** `NULL` (Unit 3): `VALUES (..., '')` in a mandatory column produces the same ORA-01400.

### 2.5 Looking up the foreign key with a subquery

Writing `module_id = 2` works, but it forces you to know the artificial identifiers by heart. It is more robust to get them from the data:

```sql
INSERT INTO enrolment (student_id, module_id, academic_year, enrolment_date)
VALUES ((SELECT student_id FROM student WHERE student_number = '10452001'),
        (SELECT module_id FROM module WHERE code = '0484' AND programme_code = 'DAM'),
        '2026-27', DATE '2026-09-10');
-- 1 row created
```

Both subqueries are **scalar**: they must return exactly one row and one column. If they returned several, Oracle would give `ORA-01427: single-row subquery returns more than one row`. That is why it matters that `(code, programme_code)` is a `UNIQUE` alternate key in the design (Unit 3).

### 2.6 Inserting several rows at once: `INSERT ALL`

Standard SQL allows `INSERT INTO t (...) VALUES (...), (...), (...)`, but **Oracle does not accept that syntax**. Its equivalent is `INSERT ALL`:

{{< sgbd "Oracle 26ai" >}}

```sql
-- Three absences in a single statement
INSERT ALL
    INTO absence (enrolment_id, absence_date, hours)
         VALUES (10110, DATE '2026-03-02', 2)
    INTO absence (enrolment_id, absence_date, hours)
         VALUES (10110, DATE '2026-03-09', 1)
    INTO absence (enrolment_id, absence_date, hours)
         VALUES (10109, DATE '2026-03-10', 3)
SELECT * FROM dual;
-- 3 rows created
```

The `SELECT * FROM dual` clause is mandatory: `INSERT ALL` is really a **multi-table insert** fed by a query, and `DUAL` provides the single row it needs. Since it is **a single statement**, if one of the three rows breaks a constraint, **none** is inserted (§6.3).

> [!NOTE]
> In MySQL and PostgreSQL the equivalent is `INSERT INTO t (c1, c2) VALUES (1, 'a'), (2, 'b');`. It is one of the dialect differences to bear in mind when porting a script.

### 2.7 Getting the generated key back: `RETURNING … INTO`

When Oracle generates the primary key, the application needs to know it to insert the child rows. The `RETURNING` clause returns values from the row just inserted; it requires a PL/SQL context (a variable to store them in), so it is used from a block or from a client bind variable:

{{< sgbd "Oracle 26ai" >}}

```sql
VARIABLE v_id NUMBER

BEGIN
    INSERT INTO student (student_number, name, surnames, birth_date, group_code)
    VALUES ('10452002', 'Hugo', 'Server Lledó', DATE '2007-01-09', '1DAW')
    RETURNING student_id INTO :v_id;
END;
/

PRINT v_id
-- V_ID
-- ----
-- 1002

-- Now you can enrol the student without querying the table again
INSERT INTO enrolment (student_id, module_id, academic_year)
VALUES (:v_id, 12, '2026-27');
```

The home-made alternative (`SELECT MAX(student_id) FROM student`) **is wrong** as soon as there are two sessions inserting at the same time: the other session may have inserted its row between your `INSERT` and your `SELECT`. In the second part of the unit you will see the same idea inside a script.

### 2.8 Common `INSERT` errors

| Oracle error | Meaning | Typical cause in EduGest |
|---|---|---|
| `ORA-00001: unique constraint (EDUGEST.UQ_ENROLMENT) violated` | Repeated primary or unique key | Enrolling the same student twice in the same module and year |
| `ORA-01400: cannot insert NULL into (...)` | A mandatory value is missing | Forgetting `student_number`, `birth_date` or writing `''` |
| `ORA-02291: integrity constraint (EDUGEST.FK_ENROLMENT_MODULE) violated - parent key not found` | The parent row does not exist | `module_id = 99`, or inserting the enrolment before the student |
| `ORA-02290: check constraint (EDUGEST.CK_ENROLMENT_YEAR) violated` | Breaks a `CHECK` | `academic_year = '2026/27'` instead of `'2026-27'` |
| `ORA-12899: value too large for column "EDUGEST"."STUDENT"."STUDENT_NUMBER" (actual: 9, maximum: 8)` | Text longer than the column | A 9-digit student number in a `CHAR(8)` column |
| `ORA-01438: value larger than specified precision allowed for this column` | Number with too many integer digits | `final_mark = 100` in `NUMBER(4,2)` |
| `ORA-00947: not enough values` / `ORA-00913: too many values` | The column list and the value list do not match | Adding a column and forgetting its value |
| `ORA-01858: a non-numeric character was found where a numeric was expected` | Failed implicit date conversion | `'14/03/2007'` with a different `NLS_DATE_FORMAT`; use `DATE '2007-03-14'` |

{{< quiz >}}
- q: "What value will `attempt` have after `INSERT INTO enrolment (student_id, module_id, academic_year) VALUES (1001, 2, '2026-27')`?"
  options: ["`NULL`, because it is not specified", "1, because of the column's `DEFAULT 1`", "0, because it is numeric", "Error ORA-01400"]
  answer: 1
  explain: "When the column is omitted its `DEFAULT` is applied. If instead of omitting it we wrote `NULL` explicitly we would get ORA-01400, because the column is `NOT NULL` and its `DEFAULT` is not `ON NULL`."
- q: "Why is `INSERT INTO student VALUES ('10452003', ...)` bad practice even though it works?"
  options: ["Because Oracle does not accept it", "Because it depends on the physical order of the columns and breaks when the table changes", "Because it does not allow dates to be inserted", "Because it always generates ORA-00947"]
  answer: 1
  explain: "Without a column list the `INSERT` is tied to the order of the `CREATE TABLE`. A later `ALTER TABLE ... ADD` breaks it or, much worse, stores the data in the wrong columns without any error."
{{< /quiz >}}

---

{{< sesion n="3" h="2" tipo="t" >}}UPDATE, DELETE and TRUNCATE{{< /sesion >}}

## 3. Modifying Rows: `UPDATE`

### 3.1 Purpose and syntax

`UPDATE` changes the values of one or more columns in the rows that meet a condition.

```text
UPDATE table
SET    column1 = expression1,
       column2 = expression2, ...
[WHERE condition];
```

| Component | Meaning |
|---|---|
| `SET column = expression` | New value. The expression can use columns of **the row itself**, functions and subqueries |
| `WHERE condition` | Rows that are modified. **If it is missing, all of them are modified** |
| affected rows | The client reports: *"n rows updated"*. Always check it |

### 3.2 Simple example and several columns at once

{{< sgbd "Oracle 26ai" >}}

```sql
-- One column of one row
UPDATE student
SET    phone = '612345678'
WHERE  student_id = 1001;
-- 1 row updated

-- Several columns in a single statement (better than two UPDATEs in a row)
UPDATE student
SET    town       = 'Elche',
       email      = 'marinalopez@alu.edugest.es',
       group_code = '1DAW'
WHERE  student_number = '10452001';
-- 1 row updated
```

The assignments in the `SET` are **all evaluated on the previous values** of the row: the order you write them in does not matter and they do not "see" each other.

### 3.3 Expressions that use the previous value

This is the essential difference between deciding the value **inside** or **outside** the database (we will come back to it in §8.4):

```sql
-- Prior check
SELECT module_id, code, name, hours
FROM   module
WHERE  programme_code = 'DAW' AND course_year = 2
ORDER  BY module_id;
```

| MODULE_ID | CODE | NAME | HOURS |
|---|---|---|---|
| 16 | 0612 | Desarrollo web en entorno cliente | 140 |
| 17 | 0613 | Desarrollo web en entorno servidor | 160 |
| 18 | 0614 | Despliegue de aplicaciones web | 80 |
| 19 | 0615 | Diseño de interfaces web | 120 |

*4 rows*

```sql
-- A 10% increase in hours, rounded to the nearest integer
UPDATE module
SET    hours = ROUND(hours * 1.1)
WHERE  programme_code = 'DAW' AND course_year = 2;
-- 4 rows updated
```

| MODULE_ID | CODE | HOURS |
|---|---|---|
| 16 | 0612 | 154 |
| 17 | 0613 | 176 |
| 18 | 0614 | 88 |
| 19 | 0615 | 132 |

*4 rows*

```sql
-- Another example: add 0.25 to the marks of DAW module 0615
UPDATE enrolment
SET    final_mark = final_mark + 0.25
WHERE  module_id = 19;
-- 5 rows updated
```

| ENROLMENT_ID | BEFORE | AFTER |
|---|---|---|
| 10102 | 9.25 | 9.5 |
| 10106 | 4.25 | 4.5 |
| 10110 | 7 | 7.25 |
| 10114 | 7.25 | 7.5 |
| 10118 | 6 | 6.25 |

*5 rows*

> [!WARNING]
> If any row had `final_mark` set to `NULL`, `NULL + 0.25` would be `NULL` (Unit 4): the row would be "updated" to null without an error. Protect yourself with `WHERE final_mark IS NOT NULL` or with `NVL`. And remember that `final_mark + 0.25` cannot exceed 10: the `CK_ENROLMENT_MARK` constraint would reject it with ORA-02290.

### 3.4 `UPDATE` with a subquery in the `SET`

The expression in a `SET` can be a **scalar subquery**. That way values are brought from other tables without typing identifiers by hand:

```sql
-- Make the only IT teacher who does not teach any class the tutor of 2ASIR
UPDATE student_group
SET    tutor_id = (SELECT p.teacher_id
                   FROM   teacher p
                   WHERE  p.department_id = 1
                   AND    NOT EXISTS (SELECT 1 FROM teaches i
                                      WHERE  i.teacher_id = p.teacher_id))
WHERE  group_code = '2ASIR';
-- 1 row updated

SELECT g.group_code, p.name || ' ' || p.surnames AS tutor
FROM   student_group g JOIN teacher p ON p.teacher_id = g.tutor_id
WHERE  g.group_code = '2ASIR';
```

| GROUP_CODE | TUTOR |
|---|---|
| 2ASIR | Pablo Lillo Martí |

*1 row*

> [!CAUTION]
> If the subquery in the `SET` **returns no rows**, it does not give an error: it returns `NULL` and the column is set to null. It is a silent way of deleting data. Always add a condition to the `WHERE` that guarantees the subquery finds something, for example `WHERE EXISTS (…)`.

The **correlated** form copies, row by row, a value from another table. It is the pattern for restoring from a copy:

```sql
UPDATE enrolment m
SET    final_mark = (SELECT b.final_mark FROM bak_enrolment b
                     WHERE  b.enrolment_id = m.enrolment_id)
WHERE  EXISTS        (SELECT 1 FROM bak_enrolment b
                      WHERE  b.enrolment_id = m.enrolment_id);
-- 143 rows updated
```

Oracle also lets you update **several columns with a single subquery**:

```sql
UPDATE enrolment m
SET   (final_mark, attempt) = (SELECT b.final_mark, b.attempt
                               FROM   bak_enrolment b
                               WHERE  b.enrolment_id = m.enrolment_id)
WHERE  m.academic_year = '2025-26';
```

### 3.5 `UPDATE` with a subquery in the `WHERE`

The condition can also depend on other tables. Here the syntax is the same one you already know from Unit 4:

```sql
-- Raise to 5 the Databases marks in DAM that fall within [4.5, 5)
SELECT enrolment_id, student_id, final_mark          -- prior check
FROM   enrolment
WHERE  final_mark >= 4.5 AND final_mark < 5
AND    module_id = (SELECT module_id FROM module
                    WHERE  code = '0484' AND programme_code = 'DAM');
```

| ENROLMENT_ID | STUDENT_ID | FINAL_MARK |
|---|---|---|
| 10002 | 1 | 4.75 |
| 10007 | 2 | 4.75 |

*2 rows*

```sql
UPDATE enrolment
SET    final_mark = 5
WHERE  final_mark >= 4.5 AND final_mark < 5
AND    module_id = (SELECT module_id FROM module
                    WHERE  code = '0484' AND programme_code = 'DAM');
-- 2 rows updated
```

With `IN` or `EXISTS` you can reach tables further away. Absences do not store the student: you have to go through the enrolment.

```sql
-- Justify all the absences of Martina Alemany Vidal
UPDATE absence
SET    justified = 'S'
WHERE  enrolment_id IN (SELECT m.enrolment_id
                        FROM   enrolment m JOIN student a ON a.student_id = m.student_id
                        WHERE  a.surnames = 'Alemany Vidal' AND a.name = 'Martina');
-- 3 rows updated
```

| ABSENCE_ID | ENROLMENT_ID | ABSENCE_DATE | JUSTIFIED (before) | JUSTIFIED (after) |
|---|---|---|---|---|
| 2 | 10045 | 25/02/2026 | N | S |
| 12 | 10044 | 29/04/2026 | N | S |
| 33 | 10044 | 11/03/2026 | S | S |

*3 rows*

{{% details title="Why 3 rows and not 2, if one was already justified?" %}}
Because the `WHERE` does not exclude those already justified: Oracle updates all three and counts three affected rows, even though in one of them the new value is the same as the old one. If you add `AND justified = 'N'`, **2 rows** are updated and the final result is identical.

The version with `AND justified = 'N'` is preferable for three reasons: the count reflects the real work, less information is written to the *redo* log and fewer rows are locked (§8.3). It is the same criterion we will apply to `MERGE` in §5.4.
{{% /details %}}

### 3.6 Common `UPDATE` errors

```sql
-- Setting a mandatory column to NULL
UPDATE student SET student_number = NULL WHERE student_id = 1001;
-- ORA-01407: cannot update ("EDUGEST"."STUDENT"."STUDENT_NUMBER") to NULL

-- Changing a primary key that has child rows
UPDATE student_group SET group_code = '1DAM-A' WHERE group_code = '1DAM';
-- ORA-02292: integrity constraint (EDUGEST.FK_STUDENT_GROUP) violated
--            - child record found
```

| Error | Meaning |
|---|---|
| `ORA-01407` | An `UPDATE` that sets a `NOT NULL` column to `NULL` |
| `ORA-02290` | The new value breaks a `CHECK` (`final_mark = 11`) |
| `ORA-02291` | The new value of a foreign key does not exist in the parent table |
| `ORA-02292` | A referenced key that has child rows is modified |
| `ORA-01438` / `ORA-12899` | The new value does not fit the column's type |
| `ORA-01722: invalid number` | Comparison or assignment between text and a number |

> [!IMPORTANT]
> **Oracle does not implement `ON UPDATE CASCADE`.** In a foreign key definition it only accepts `ON DELETE CASCADE` and `ON DELETE SET NULL`. If you need to change the value of a referenced primary key you have three options:
>
> 1. **Not needing it**: use artificial, immutable primary keys (that is what EduGest does with `student_id`, `module_id` or `enrolment_id`). An identifier that never changes does not need propagating.
> 2. Doing it **in a transaction** with the constraint declared `DEFERRABLE INITIALLY DEFERRED` (§10): the parent is updated, the children are updated and the check is postponed until the `COMMIT`.
> 3. Disabling the constraint (`ALTER TABLE ... DISABLE CONSTRAINT`), updating and enabling it again. It is the least advisable option: during that interval the database accepts inconsistent data, and the `ENABLE` will fail if any orphan row is left.

---

## 4. Deleting Rows: `DELETE` and `TRUNCATE`

### 4.1 `DELETE`

```text
DELETE FROM table [WHERE condition];
```

`DELETE` removes **whole** rows: you cannot "delete a column" of a row (that is an `UPDATE` that sets `NULL`).

```sql
-- Removing a teacher who teaches no class and is neither a tutor nor a head of department
SELECT teacher_id, name, surnames FROM teacher WHERE teacher_id = 108;
DELETE FROM teacher WHERE teacher_id = 108;
-- 1 row deleted
```

### 4.2 `DELETE` conditioned by a subquery

```sql
-- Delete the absences of a particular student
DELETE FROM absence
WHERE  enrolment_id IN (SELECT m.enrolment_id
                        FROM   enrolment m JOIN student a ON a.student_id = m.student_id
                        WHERE  a.student_number = '10450333');
-- 3 rows deleted
```

```sql
-- Delete the enrolments in modules no longer offered in the programme
DELETE FROM enrolment m
WHERE  NOT EXISTS (SELECT 1 FROM teaches i
                   WHERE  i.module_id = m.module_id
                   AND    i.academic_year = m.academic_year);
```

> [!TIP]
> `NOT EXISTS` is safer than `NOT IN` when the subquery can return `NULL`: `x NOT IN (1, NULL)` is never true and the statement **deletes nothing** without warning (Unit 4, three-valued logic). If a delete statement affects 0 rows when you expected several, that is the first suspect.

### 4.3 `DELETE` versus `TRUNCATE`

| | `DELETE FROM table` | `TRUNCATE TABLE table` |
|---|---|---|
| Sublanguage | **DML** | **DDL** |
| Rows it deletes | Those in the `WHERE`, or all | **Always all** |
| Transactional | Yes: `ROLLBACK` undoes it | **No**: it carries an implicit `COMMIT` |
| Space freed | Keeps the space allocated to the table | Frees the extents and lowers the *high-water mark* |
| Speed on large tables | Slow: writes *undo* and *redo* row by row | Very fast: does not log row by row |
| Foreign keys | Respects `ON DELETE CASCADE` | **Fails** if there are enabled FKs pointing at the table |
| Resets an identity to zero | No | Only with `TRUNCATE TABLE t ... ` and `ALTER TABLE t MODIFY (id GENERATED ... START WITH 1)` |

```sql
TRUNCATE TABLE enrolment;
-- ORA-02266: unique/primary keys in table referenced by enabled foreign keys
```

The error appears because `ABSENCE` has an enabled foreign key to `ENROLMENT`. To empty it you would have to truncate the child table first, or disable the constraint:

```sql
TRUNCATE TABLE absence;     -- the child first
TRUNCATE TABLE enrolment;   -- now it works
```

> [!CAUTION]
> `TRUNCATE` **cannot be undone**: it is DDL and commits the current transaction. Use it only to empty work, load or test tables, never "because it is faster" on a table with real data. And remember that, being DDL, it also commits any `INSERT` or `UPDATE` you had pending (§6.4).

### 4.4 Differences from `DROP`

| Statement | Rows | Structure | Reversible? |
|---|---|---|---|
| `DELETE FROM t WHERE ...` | Some | Kept | Yes, with `ROLLBACK` |
| `DELETE FROM t` | All | Kept | Yes, with `ROLLBACK` |
| `TRUNCATE TABLE t` | All | Kept | No |
| `DROP TABLE t` | All | Disappears | Only from the recycle bin (`FLASHBACK TABLE ... TO BEFORE DROP`) |
| `DROP TABLE t PURGE` | All | Disappears | No |

### 4.5 Cascade delete in EduGest

In Unit 3 we declared two foreign keys with `ON DELETE CASCADE` and one with `ON DELETE SET NULL`:

```sql
-- enrolment
CONSTRAINT fk_enrolment_student FOREIGN KEY (student_id)
    REFERENCES student (student_id) ON DELETE CASCADE
-- absence
CONSTRAINT fk_absence_enrolment FOREIGN KEY (enrolment_id)
    REFERENCES enrolment (enrolment_id) ON DELETE CASCADE
-- student_group
CONSTRAINT fk_group_tutor FOREIGN KEY (tutor_id)
    REFERENCES teacher (teacher_id) ON DELETE SET NULL
```

This turns a single-row `DELETE` into a **two-level** deletion:

```mermaid
flowchart LR
    A["DELETE FROM student<br/>WHERE student_id = 1"] --> B["1 row of STUDENT"]
    B -->|ON DELETE CASCADE| C["5 rows of ENROLMENT"]
    C -->|ON DELETE CASCADE| D["3 rows of ABSENCE"]
```

```sql
-- Prior check: how many rows will disappear from each table?
SELECT 'enrolment' AS table_name, COUNT(*) AS num_rows FROM enrolment WHERE student_id = 1
UNION ALL
SELECT 'absence', COUNT(*)
FROM   absence f JOIN enrolment m ON m.enrolment_id = f.enrolment_id
WHERE  m.student_id = 1;
```

| TABLE_NAME | NUM_ROWS |
|---|---|
| enrolment | 5 |
| absence | 3 |

*2 rows*

```sql
DELETE FROM student WHERE student_id = 1;
-- 1 row deleted   (but 1 + 5 + 3 = 9 rows have disappeared)

SELECT COUNT(*) FROM enrolment;   -- 138 (there were 143)
SELECT COUNT(*) FROM absence;     --  43 (there were 46)
```

> [!CAUTION]
> The client's counter says **"1 row deleted"** because it only counts the rows of the table you targeted. The 8 rows deleted in cascade **are not counted and you are not warned**. Before deleting a parent row, always query `USER_CONSTRAINTS` to find out which cascades exist:
>
> ```sql
> SELECT table_name, constraint_name, delete_rule
> FROM   user_constraints
> WHERE  r_constraint_name = 'PK_STUDENT';
> ```

The `ON DELETE SET NULL` case is different: no rows are lost, a reference is lost.

```sql
DELETE FROM teacher WHERE teacher_id = 105;
-- ORA-02292: integrity constraint (EDUGEST.FK_TEACHES_TEACHER) violated
--            - child record found
```

The foreign key of `TEACHES` has **no** delete rule, so it protects the teacher: their three teaching assignments have to be reassigned first. If we did that and then deleted them, the row of the `1ASIR` group they are tutor of **would not be deleted**: its `tutor_id` would become `NULL`.

> [!IMPORTANT]
> **Professional criterion:** in an academic management system students are not deleted. A student record is a document with administrative value and legal retention periods. The right approach is **logical deletion**: add a `withdrawal_date` column and filter by it in the queries. `DELETE` is reserved for correcting recent data-entry errors.

{{< quiz >}}
- q: "`DELETE FROM student WHERE student_id = 1;` is run and the client reports \"1 row deleted\". How many rows have really disappeared from the database?"
  options: ["1", "6", "9, because of the cascades on ENROLMENT and ABSENCE", "None until the COMMIT"]
  answer: 2
  explain: "`ON DELETE CASCADE` propagates the deletion over two levels: 1 student + 5 enrolments + 3 absences. The counter only counts the table named in the `DELETE`. The changes exist from the `DELETE` onwards, although they are reversible until the `COMMIT`."
- q: "Which of these statements about `TRUNCATE` is correct in Oracle?"
  options: ["It can be undone with `ROLLBACK` because it deletes rows", "It accepts a `WHERE` clause", "It is DDL: it commits the current transaction and cannot be undone", "It can only delete one row at a time"]
  answer: 2
  explain: "`TRUNCATE` is DDL: it carries an implicit `COMMIT` and does not accept `WHERE`. That is precisely why it is fast and why it is dangerous."
{{< /quiz >}}

---


{{< sesion n="5" h="2" tipo="t" >}}INSERT … SELECT, CTAS and MERGE{{< /sesion >}}

## 5. Inserting from Queries and `MERGE`

Criterion RA5.c asks you to **put into a table the information resulting from running a query**. It is an everyday operation: backups, history tables, summary tables for reports and loads of data that arrive from another system.

### 5.1 `INSERT … SELECT`

```text
INSERT INTO target_table (columns)
SELECT  expressions
FROM    ...;
```

The query can be as complex as you like (joins, groupings, subqueries), but it must return **as many columns as there are in the list, in the same order and with compatible types**. The target table **must exist**.

{{< sgbd "Oracle 26ai" >}}

```sql
-- History table, with its own denormalised design for fast querying
CREATE TABLE mark_history (
    academic_year    CHAR(7),
    student_number   CHAR(8),
    student          VARCHAR2(130),
    programme_code   VARCHAR2(5),
    module_code      CHAR(4),
    final_mark       NUMBER(4,2),
    archive_date     DATE DEFAULT SYSDATE,
    CONSTRAINT pk_mark_history PRIMARY KEY (academic_year, student_number, programme_code, module_code)
);

INSERT INTO mark_history (academic_year, student_number, student, programme_code, module_code, final_mark)
SELECT m.academic_year,
       a.student_number,
       a.surnames || ', ' || a.name,
       mo.programme_code,
       mo.code,
       m.final_mark
FROM   enrolment m
       JOIN student a ON a.student_id = m.student_id
       JOIN module mo ON mo.module_id = m.module_id
WHERE  m.academic_year = '2025-26';
-- 143 rows created

COMMIT;
```

The history table's primary key makes the process **safe against repetition**: if someone runs the archiving twice, the second run fails with `ORA-00001` instead of duplicating the whole year. It includes `programme_code` because module `0484` exists in both DAM and DAW: without it, two different rows would have the same key.

### 5.2 `CREATE TABLE … AS SELECT` (CTAS)

When the target table **does not exist yet**, Oracle can create it and fill it in a single statement:

```sql
-- Quick backup before a delicate change
CREATE TABLE bak_enrolment AS SELECT * FROM enrolment;
SELECT COUNT(*) FROM bak_enrolment;   -- 143
```

| What CTAS copies | What it does **not** copy |
|---|---|
| Column names, types and sizes | Primary key, `UNIQUE`, foreign keys and `CHECK` |
| `NOT NULL` constraints | `DEFAULT` values |
| The data returned by the `SELECT` | Indexes and comments |

```sql
CREATE TABLE bak_enrolment_empty AS SELECT * FROM enrolment WHERE 1 = 0;  -- structure only
```

> [!WARNING]
> `CREATE TABLE ... AS SELECT` is **DDL**: it implicitly commits the current transaction. That is why it must **never** appear in the middle of a transactional script: make the copies **before** opening the transaction (second part of the unit). A CTAS copy is not a system backup either: it lives in the same database and disappears with it. That is what backups are for (Unit 6).

### 5.3 Summary tables

```sql
CREATE TABLE module_summary (
    module_id     NUMBER(5)  CONSTRAINT pk_module_summary PRIMARY KEY,
    enrolments    NUMBER(5)  CONSTRAINT nn_summary_enrolments NOT NULL,
    passed        NUMBER(5),
    average       NUMBER(4,2),
    calculated_on DATE DEFAULT SYSDATE,
    CONSTRAINT fk_summary_module FOREIGN KEY (module_id) REFERENCES module (module_id)
);

INSERT INTO module_summary (module_id, enrolments, passed, average)
SELECT module_id,
       COUNT(*),
       COUNT(CASE WHEN final_mark >= 5 THEN 1 END),
       ROUND(AVG(final_mark), 2)
FROM   enrolment
GROUP  BY module_id;
-- 24 rows created

SELECT * FROM module_summary WHERE module_id BETWEEN 16 AND 19 ORDER BY module_id;
```

| MODULE_ID | ENROLMENTS | PASSED | AVERAGE |
|---|---|---|---|
| 16 | 5 | 4 | 6.38 |
| 17 | 5 | 5 | 5.8 |
| 18 | 5 | 2 | 4.9 |
| 19 | 5 | 4 | 6.75 |

*4 rows*

> [!NOTE]
> Module 16 has 5 enrolments but its average is calculated with **4 marks**: `AVG` ignores nulls, whereas `COUNT(*)` counts them (Unit 4). The exact average is 6.375 and `ROUND(..., 2)` leaves it at **6.38**, because Oracle rounds 5 upwards in absolute value. Always document in the data dictionary what each column of a summary means:
> `COMMENT ON COLUMN module_summary.average IS 'Average of the non-null marks';`

### 5.4 `MERGE`: insert, update or delete in a single statement

`MERGE` (standard SQL since SQL:2003) solves the **"insert if it does not exist, update if it does"** problem, known as an *upsert*. It is the natural statement for **loading data that arrives from outside**: a CSV of marks, an enrolment file from the regional education ministry, an export from another application.

```text
MERGE INTO target_table alias
USING  source source_alias            -- table or subquery
ON    (matching condition)
WHEN MATCHED THEN
     UPDATE SET column = value, ...
     [DELETE WHERE condition]
WHEN NOT MATCHED THEN
     INSERT (columns) VALUES (values);
```

| Clause | What it does |
|---|---|
| `USING` | Where the new data comes from. It is usually a subquery |
| `ON (...)` | How it is decided whether a source row **already exists** in the target. Its columns **cannot be modified** |
| `WHEN MATCHED` | What to do with those that exist: `UPDATE` (optionally with its own `WHERE`) |
| `DELETE WHERE` | Deletes, **after** applying the `UPDATE`, the rows that meet the condition |
| `WHEN NOT MATCHED` | What to do with those that do not exist: `INSERT` |

Both `WHEN` clauses are optional, but at least one must appear.

#### A real case: loading marks from a file

The DAW Databases teachers hand in the marks in a CSV. We import it into a **staging table** (a temporary work table, without constraints, whose only purpose is to receive the file) and merge it.

```sql
CREATE TABLE marks_load (
    student_number  CHAR(8),
    mark            NUMBER(4,2)
);
-- It is filled with SQL Developer's "Import Data" wizard or with SQL*Loader
```

| STUDENT_NUMBER | MARK (in the file) | Current mark in EduGest | Effect of the `MERGE` |
|---|---|---|---|
| 10450518 | 5.5 | 5 | updated |
| 10450555 | 6 | 6 | no change |
| 10450592 | 7.25 | 5.5 | updated |
| 10450629 | 6 | 6 | no change |
| 10450666 | 8 | 7.25 | updated |
| 10450777 | 5 | *(not enrolled)* | incident |

*6 rows in the file*

```sql
MERGE INTO enrolment m
USING (SELECT mt.enrolment_id, c.mark
       FROM   marks_load c
              JOIN student a    ON a.student_number = c.student_number
              JOIN enrolment mt ON mt.student_id    = a.student_id
              JOIN module mo    ON mo.module_id     = mt.module_id
       WHERE  mo.code = '0484'
       AND    mo.programme_code = 'DAW'
       AND    mt.academic_year = '2025-26') o
ON (m.enrolment_id = o.enrolment_id)
WHEN MATCHED THEN
     UPDATE SET m.final_mark = o.mark
     WHERE  m.final_mark IS NULL OR m.final_mark <> o.mark;
-- 3 rows merged
```

Results:

- **3 rows merged**, not 5: the `WHERE` of the `UPDATE` clause discards the two marks that have not changed. Without that `WHERE` it would be 5 rows, with the same final result but more work, more *redo* and more locked rows.
- **Running the `MERGE` a second time merges 0 rows.** This property is called **idempotence** and it is what lets you relaunch an interrupted load without fear (second part of the unit).
- Student number `10450777` (Elena Carbonell, from 2DAW) **does not appear in the source**: the join with `ENROLMENT` discards it, because she is not enrolled in that module. The `MERGE` neither inserts it nor warns you, so the incident has to be looked for separately:

```sql
-- Marks in the file that could not be applied
SELECT c.student_number, c.mark
FROM   marks_load c
WHERE  NOT EXISTS (SELECT 1
                   FROM   student a
                          JOIN enrolment mt ON mt.student_id = a.student_id
                          JOIN module mo    ON mo.module_id  = mt.module_id
                   WHERE  a.student_number = c.student_number
                   AND    mo.code = '0484' AND mo.programme_code = 'DAW'
                   AND    mt.academic_year = '2025-26');
```

| STUDENT_NUMBER | MARK |
|---|---|
| 10450777 | 5 |

*1 row*

> [!IMPORTANT]
> A load of external data **does not end when the `MERGE` finishes without an error**. It ends when you have checked three numbers: rows in the file, rows merged and rows rejected. If they do not add up, some information has been lost silently. Leave that check written in the script itself.

#### A full `MERGE` with `INSERT` and `DELETE`

On a target that can grow, both `WHEN` clauses are used together. This is how the previous summary table is refreshed without creating it again:

```sql
MERGE INTO module_summary r
USING (SELECT module_id,
              COUNT(*)                                    AS enrolments,
              COUNT(CASE WHEN final_mark >= 5 THEN 1 END) AS passed,
              ROUND(AVG(final_mark), 2)                   AS average
       FROM   enrolment
       GROUP  BY module_id) o
ON (r.module_id = o.module_id)
WHEN MATCHED THEN
     UPDATE SET r.enrolments    = o.enrolments,
                r.passed        = o.passed,
                r.average       = o.average,
                r.calculated_on = SYSDATE
     DELETE WHERE o.enrolments = 0
WHEN NOT MATCHED THEN
     INSERT (r.module_id, r.enrolments, r.passed, r.average)
     VALUES (o.module_id, o.enrolments, o.passed, o.average);
-- 24 rows merged
```

`DELETE WHERE` acts **on the rows already matched and after the `UPDATE`**: here it would remove from the summary the modules left without enrolments. It cannot delete rows that the `ON` clause has not matched.

#### When `MERGE` is better than two statements

| Situation | Recommended solution |
|---|---|
| You have to decide row by row whether it exists or not | `MERGE`: a single pass, a single transaction, a single scan of the source |
| You only have to update what exists | `UPDATE` with a subquery: more readable |
| You only have to add what is missing | `INSERT … SELECT … WHERE NOT EXISTS` |
| The source may have **repeated keys** | Neither of the two: the source must be deduplicated first |

```sql
-- If the CSV has two different marks for the same student number:
-- ORA-30926: unable to get a stable set of rows in the source tables
```

> [!WARNING]
> `ORA-30926` is the most common `MERGE` error and it means that the source contains **more than one row for the same target row**. Oracle cannot decide which one wins, so it applies none. The solution lies in the source: group (`GROUP BY` with `MAX`), filter by modification date or reject the file and ask for a correct one. If instead you try to modify a column that appears in the `ON`, the error will be `ORA-38104: Columns referenced in the ON Clause cannot be updated`.

{{< quiz >}}
- q: "The marks-loading `MERGE` is run a second time without changing anything. How many rows are merged?"
  options: ["The same 3", "0, because no mark differs from the one in the file", "6, one per row in the file", "Error ORA-00001"]
  answer: 1
  explain: "The `WHERE` of the `UPDATE` clause requires the mark to be different. After the first run they already match, so nothing is modified: the `MERGE` is **idempotent**. That property is what lets you relaunch an interrupted load."
- q: "Which constraints of the original table does `CREATE TABLE bak AS SELECT * FROM enrolment` keep?"
  options: ["All of them", "None", "Only the `NOT NULL` ones", "Only the primary key"]
  answer: 2
  explain: "CTAS copies the types and the `NOT NULL` constraints, but not the primary key, `UNIQUE`, foreign keys, `CHECK`s or `DEFAULT`s. A CTAS copy accepts data that the original table would reject."
{{< /quiz >}}

---


{{< sesion n="7" h="1" tipo="t" >}}Transactions, ACID, COMMIT, ROLLBACK and SAVEPOINT{{< /sesion >}}

## 6. Transactions and ACID Properties

### 6.1 What problem a transaction solves

Imagine that enrolling a student requires two modifications: inserting the enrolment and taking one place off the group. Suppose we create the table that keeps count of the places:

{{< sgbd "Oracle 26ai" >}}

```sql
CREATE TABLE group_places (
    group_code      VARCHAR2(10) CONSTRAINT pk_group_places PRIMARY KEY,
    total_places    NUMBER(3)    CONSTRAINT nn_places_total NOT NULL,
    free_places     NUMBER(3)    CONSTRAINT nn_places_free NOT NULL,
    CONSTRAINT ck_places_free CHECK (free_places BETWEEN 0 AND total_places),
    CONSTRAINT fk_places_group FOREIGN KEY (group_code) REFERENCES student_group (group_code)
);

INSERT INTO group_places (group_code, total_places, free_places)
SELECT g.group_code, 30, 30 - COUNT(a.student_id)
FROM   student_group g LEFT JOIN student a ON a.group_code = g.group_code
GROUP  BY g.group_code;
-- 6 rows created
COMMIT;

SELECT * FROM group_places ORDER BY group_code;
```

| GROUP_CODE | TOTAL_PLACES | FREE_PLACES |
|---|---|---|
| 1ASIR | 30 | 25 |
| 1DAM | 30 | 23 |
| 1DAW | 30 | 24 |
| 2ASIR | 30 | 30 |
| 2DAM | 30 | 24 |
| 2DAW | 30 | 25 |

*6 rows*

Enrolling is now a **compound** operation:

```sql
INSERT INTO student (student_number, name, surnames, birth_date, group_code)
VALUES ('10452010', 'Lucía', 'Server Mas', DATE '2007-05-02', '1DAM');

UPDATE group_places SET free_places = free_places - 1 WHERE group_code = '1DAM';
```

What happens if, between the two statements, the network drops, the server crashes or the second one fails because there were no places left? The database is left **inconsistent**: there is a student in the group whom nobody has taken off the counter. Nobody will be able to tell afterwards which of the two figures is correct.

A **transaction** is a **logical unit of work**: a set of statements that are applied **all or none**. As long as it is not committed, the changes are provisional; when it is committed, they become a permanent part of the database.

{{% curiosidad titulo="Where the acronym ACID comes from" %}}
The acronym **ACID** was coined by Theo Härder and Andreas Reuter in 1983. Transaction theory is largely due to Jim Gray, who received the Turing Award in 1998 for this work.
{{% /curiosidad %}}

### 6.2 The four ACID properties

| Property | What it guarantees | In the enrolment case |
|---|---|---|
| **A** · Atomicity | The transaction is indivisible: it is applied in full or discarded in full | The student cannot be left without the place being taken off |
| **C** · Consistency | When it ends, the database meets **all** its constraints | `free_places` is never negative, and there are no enrolments without a student |
| **I** · Isolation | Concurrent transactions do not interfere; the result is as if they had run one after another | Another session does not see a half-done enrolment |
| **D** · Durability | Once committed, the change survives a power cut | After the `COMMIT`, the enrolment is guaranteed even if the server shuts down |

The classic case, the **bank transfer**, is exactly the same:

```sql
UPDATE account SET balance = balance - 500 WHERE account_id = 'A';   -- debit
UPDATE account SET balance = balance + 500 WHERE account_id = 'B';   -- credit
COMMIT;                                                              -- or ROLLBACK
```

Without atomicity, the money could leave A and never reach B. Without durability, it could disappear when the server restarts. Without isolation, a balance report run in the middle would add up wrongly.

> [!NOTE]
> In Oracle, **durability** is achieved with the *redo log*. When committing, Oracle writes the recovery information to the *redo* files **before** answering "committed", and only later (at another moment) saves the data blocks to disk. If the server crashes, on startup it reapplies the *redo* of the committed transactions and undoes the uncommitted ones with the *undo* information. That is why a `COMMIT` takes as long as a disk access: it is buying a guarantee.

### 6.3 Statement-level atomicity

Oracle guarantees atomicity at **two levels**, and it is important not to confuse them:

- **Transaction atomicity**: `ROLLBACK` undoes everything done since the start of the transaction.
- **Statement atomicity**: if a statement fails halfway, **it alone** is undone; the rest of the transaction remains.

```sql
UPDATE enrolment SET final_mark = final_mark + 1;
-- ORA-02290: check constraint (EDUGEST.CK_ENROLMENT_MARK) violated
SELECT COUNT(*) FROM enrolment WHERE final_mark > 10;   -- 0: nothing has been applied
```

Although the statement had started modifying rows, when it reaches a mark of 10 it fails and Oracle **undoes its own changes**. The transaction, however, is still open: if you had previously run another correct `UPDATE`, **it is still pending commit**.

> [!WARNING]
> Statement atomicity is the trap behind half the inconsistencies in badly written applications: they run three statements, one fails, they **do not check the error** and they issue `COMMIT`. The result is a half-done transaction that has been committed. Every application must check the result of each statement and decide on `COMMIT` or `ROLLBACK` accordingly (practical 5.4).

### 6.4 When a transaction starts and ends in Oracle

Oracle **has no** `BEGIN TRANSACTION` statement: the transaction is implicit.

```mermaid
flowchart LR
    I([Session connected<br/>no transaction]) -->|first DML statement| T[Open transaction]
    T -->|COMMIT| OK([Permanent changes])
    T -->|ROLLBACK| KO([Discarded changes])
    T -->|DDL: CREATE, ALTER, DROP, TRUNCATE| OK
    T -->|orderly session close| OK
    T -->|session or server crash| KO
    OK --> I
    KO --> I
```

| The transaction… | …starts with | …ends with |
|---|---|---|
| Implicitly | The first `INSERT`, `UPDATE`, `DELETE`, `MERGE` or `SELECT … FOR UPDATE` statement | — |
| Explicitly | `SET TRANSACTION` (to set the isolation) | `COMMIT` or `ROLLBACK` |
| By surprise | — | **Any DDL statement**, which carries an implicit `COMMIT` |
| By orderly disconnection | — | `COMMIT` (in SQL\*Plus and SQLcl with `EXIT`) |
| By crash | — | Automatic `ROLLBACK` on recovery |

> [!CAUTION]
> **Every DDL statement runs an implicit `COMMIT`** (Unit 3). Therefore:
>
> ```sql
> UPDATE enrolment SET final_mark = 10;      -- 143 rows, pending
> CREATE TABLE test (x NUMBER);              -- implicit COMMIT: it is already committed!
> ROLLBACK;                                  -- undoes nothing
> ```
>
> A `CREATE TABLE`, a `TRUNCATE` or even a `COMMENT ON` in the middle of a data script makes permanent what you thought was provisional. **Never mix DDL and DML in the same transaction.**

And one last mechanism worth knowing: the **tool's auto-commit**. It is not an Oracle feature, but a client one: if it is on, the client issues a `COMMIT` after every statement. Turn it off (§1.4).

---

{{% paso-a-paso titulo="Bank transfer: what happens step by step" %}}
{{% etapa titulo="0. Initial state" %}}
Account A: **€1,000**. Account B: **€500**. We want to move €100 from A to B.
{{% /etapa %}}
{{% etapa titulo="1. `UPDATE` account A" %}}
`UPDATE account SET balance = balance - 100 WHERE id = 'A';` Inside the transaction A is worth €900, but **other sessions still see €1,000** (isolation).
{{% /etapa %}}
{{% etapa titulo="2. Failure" %}}
Before the second `UPDATE` the connection drops or an error is raised. Without transactions, €100 would have been lost.
{{% /etapa %}}
{{% etapa titulo="3. `ROLLBACK`" %}}
The DBMS undoes the first `UPDATE`. A goes back to **€1,000** and B is still at **€500**: the total does not change (atomicity and consistency).
{{% /etapa %}}
{{% etapa titulo="4. The happy path" %}}
If the second `UPDATE` (B = €600) works, `COMMIT` is run: both changes are committed at once and are **permanent** (durability).
{{% /etapa %}}
{{% /paso-a-paso %}}

## 7. Transaction Control: `COMMIT`, `ROLLBACK` and `SAVEPOINT`

### 7.1 `COMMIT` and `ROLLBACK`

| Statement | Effect |
|---|---|
| `COMMIT;` | Makes all the transaction's changes **permanent**, makes them visible to other sessions and **releases the locks** |
| `ROLLBACK;` | **Discards** all the transaction's changes and releases the locks |
| `SAVEPOINT name;` | Marks an intermediate point you can go back to |
| `ROLLBACK TO SAVEPOINT name;` | Undoes **only** what came after that point; the transaction **stays open** |

```sql
UPDATE group_places SET free_places = free_places - 1 WHERE group_code = '1DAM';
SELECT free_places FROM group_places WHERE group_code = '1DAM';   -- 22 (only I can see it)
ROLLBACK;
SELECT free_places FROM group_places WHERE group_code = '1DAM';   -- 23 again
```

### 7.2 `SAVEPOINT` and `ROLLBACK TO SAVEPOINT`

A savepoint lets you go back **partially**, without losing the earlier work. It is what a long script needs when it must be able to abandon an optional step:

```sql
-- Step 1: enrolment (essential)
INSERT INTO enrolment (student_id, module_id, academic_year)
VALUES (1001, 2, '2026-27');

SAVEPOINT after_enrolment;

-- Step 2: adjusting places (optional, may fail if there are none left)
UPDATE group_places SET free_places = free_places - 1 WHERE group_code = '1DAM';

-- We picked the wrong group: undo ONLY step 2
ROLLBACK TO SAVEPOINT after_enrolment;

-- The enrolment is still pending and is committed
COMMIT;
```

Rules for savepoints:

- They are **local to the session** and disappear when the transaction ends.
- Going back to a savepoint **does not destroy it**: you can go back to it several times. Savepoints created **after it** are discarded.
- If you reuse a name, the new savepoint replaces the old one.
- `ROLLBACK TO SAVEPOINT s1` with a name that does not exist gives `ORA-01086: savepoint 's1' never established in this session or is invalid`.
- Oracle **releases the locks acquired after** the savepoint and **keeps the earlier ones**. But a session that was already waiting for one of those locks **keeps waiting** until the transaction ends with `COMMIT` or `ROLLBACK`.

#### Transactions and concurrency lab

This simulator reproduces **two Oracle sessions** (A and B) working on two real EduGest enrolments: `10110` (mark 7) and `10109` (mark 4.5). Run the statements in turns and keep an eye on three different things at all times: the **committed value** in the database, what **each session sees** and **who has each row locked**.

Start with the **"SAVEPOINT y ROLLBACK parcial"** scenario and continue with **"Lectura consistente"**. The locking and deadlock scenarios are explained in §8 and §9.

{{< tx-lab >}}

{{% details title="Why does session B still see 7 while A has already written 9?" %}}
Because A's `UPDATE` **is not committed**. Oracle does not show anyone another transaction's uncommitted data: it rebuilds for B the last committed version from the *undo* information. This is **multiversion read consistency** (§8.2). The practical consequence is twofold: B gets a consistent result **without waiting**, and it can never make decisions based on a change that is later undone.
{{% /details %}}

### 7.3 `SET TRANSACTION`

Before the first statement of a transaction you can set its behaviour:

```sql
SET TRANSACTION READ ONLY;                 -- consistent report, without modifying anything
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SET TRANSACTION READ WRITE;                -- the default value
SET TRANSACTION NAME 'promotion_2026_27';  -- name visible in V$TRANSACTION
```

A `READ ONLY` transaction sees the database **frozen at the instant it started**: all its queries return the same state, even if other sessions are committing changes. It is the correct way to produce a report whose totals must agree with each other.

```sql
SET TRANSACTION READ ONLY;
SELECT COUNT(*) FROM enrolment;                            -- 143
SELECT COUNT(*) FROM enrolment WHERE final_mark >= 5;      -- 110
SELECT COUNT(*) FROM enrolment WHERE final_mark <  5;      --  27
SELECT COUNT(*) FROM enrolment WHERE final_mark IS NULL;   --   6
COMMIT;   -- closes the read-only transaction
```

The four counts add up (110 + 27 + 6 = 143) **even if the school office is enrolling students at the same time**. Without `READ ONLY`, each query would see a different state and the report might not add up.

### 7.4 Long transactions: why they are a problem

A transaction should be **as short as possible**. Keeping it open for a long time (for example, because the application waits for a person to fill in a form) causes:

| Consequence | Why |
|---|---|
| Prolonged locks | The modified rows stay locked until the `COMMIT` and other sessions wait (§8.3) |
| Growth of the *undo* | Oracle must keep the old versions of the data while the transaction lives |
| `ORA-01555` in other sessions | Long queries may not find the old version they need |
| Higher probability of deadlock | More time holding locks = more chances of crossing paths with another session (§9) |
| Lost work on a crash | A session that ends abnormally rolls everything back |

> [!IMPORTANT]
> **Professional rule:** a transaction starts when you have **all** the necessary data and ends immediately afterwards. You never open a transaction and wait for a person's interaction. If the application needs nobody to touch a piece of data while the user edits it, you do not use a database lock: you use **optimistic locking** with a version column (§8.5).

### 7.5 `ORA-01555: snapshot too old`

It is the most visible consequence of mixing long transactions with a lot of write activity:

```text
ORA-01555: snapshot too old: rollback segment number 7 with name "_SYSSMU7_..." too small
```

A query that has been running for minutes needs to see the data **as it was when it started**. To do so, Oracle rebuilds the old versions with the *undo* information. If in the meantime other sessions have written so much that this information has been reused, the old version no longer exists and the query **cannot return a consistent result**: rather than return mixed data, Oracle prefers to fail.

| Cause | Measure |
|---|---|
| Very long query or report | Reduce its duration; run it at times of low activity |
| Insufficient *undo* retention | Increase `UNDO_RETENTION` and the size of the *undo* tablespace (administration) |

{{< quiz >}}
- q: "A session runs `UPDATE`, then `SAVEPOINT s1`, then another `UPDATE` and finally `ROLLBACK TO SAVEPOINT s1`. What is left pending commit?"
  options: ["Nothing: the transaction has been closed", "The first `UPDATE`, and the transaction is still open", "Both `UPDATE`s", "Only the second `UPDATE`"]
  answer: 1
  explain: "`ROLLBACK TO SAVEPOINT` undoes only what came after the savepoint and **does not close the transaction**: the first `UPDATE` is still pending and you have to decide on `COMMIT` or `ROLLBACK`."
- q: "After `UPDATE enrolment SET final_mark = 10;`, `CREATE INDEX ix_tmp ON student (town);` is run, followed by `ROLLBACK;`. What marks are left in the database?"
  options: ["The original ones: the `ROLLBACK` undoes the `UPDATE`", "All 10: the DDL committed the transaction", "Error: an index cannot be created with pending changes", "It depends on the client's auto-commit"]
  answer: 1
  explain: "`CREATE INDEX` is DDL and carries an implicit `COMMIT`. The `UPDATE` was committed before the index was created and the `ROLLBACK` comes too late. That is the reason never to mix DDL and DML in the same transaction."
{{< /quiz >}}

---


{{< sesion n="9" h="1" tipo="t" >}}Concurrency, locks and deadlocks{{< /sesion >}}

## 8. Concurrency and Locks

In EduGest the school office, teachers entering marks, tutors recording absences and the head of studies running reports all work at the same time. Criterion RA5.h asks you to **identify the effects of the different locking policies**; RA5.d, to **take measures to maintain integrity and consistency**. Both are learnt by causing the problems on purpose.

### 8.1 The four problems of concurrent access

| Problem | What it consists of | Example in EduGest |
|---|---|---|
| **Dirty read** | A transaction reads an **uncommitted** change from another, which is later undone | A report card prints a 9 that later goes back to being 7 |
| **Non-repeatable read** | The same query, within the same transaction, returns different values because another one committed a change | A report calculates the average twice and gets two results |
| **Phantom read** | A repeated query returns **new rows** that another transaction has inserted | A count of enrolled students grows halfway through a report |
| **Lost update** | Two sessions read the same data, calculate a new value and write: the second overwrites the first | Two teachers raise the mark of the same enrolment and only one change remains |

{{% curiosidad titulo="In Oracle, reading does not lock" %}}
Thanks to multiversion read consistency, in Oracle reads do not block writes and writes do not block reads: a query sees a consistent "snapshot" of the data from the instant it started.
{{% /curiosidad %}}

### 8.2 What Oracle allows: multiversion read consistency

Oracle solves these problems differently from other DBMSs: instead of blocking whoever reads, **it rebuilds the version that corresponds to them**. For each modified block it keeps, in the *undo* tablespace, the information needed to reproduce its previous state.

The two consequences are the foundation of everything that follows:

> [!IMPORTANT]
> 1. **Readers do not block writers and writers do not block readers.** A `SELECT` never waits, never locks and never sees uncommitted data.
> 2. **Writers do block each other** on the same row: only one transaction can have a row modified without committing.

In addition, consistency is guaranteed at two levels:

| Level | What the query sees | When it is used |
|---|---|---|
| **Statement** | The data committed at the instant **the statement** started | Always, by default (`READ COMMITTED`) |
| **Transaction** | The data committed at the instant **the transaction** started | With `SET TRANSACTION READ ONLY` or `ISOLATION LEVEL SERIALIZABLE` |

That is why a query that takes five minutes returns a **consistent** result, not a mixture of data from different instants.

### 8.3 Isolation levels

The SQL standard defines four levels. Oracle implements two, plus read-only mode:

| Level | Dirty read | Non-repeatable read | Phantom read | In Oracle? |
|---|---|---|---|---|
| `READ UNCOMMITTED` | Possible | Possible | Possible | **Does not exist**: Oracle never allows dirty reads |
| `READ COMMITTED` | Impossible | Possible | Possible | **Yes, by default** |
| `REPEATABLE READ` | Impossible | Impossible | Possible | Does not exist as such |
| `SERIALIZABLE` | Impossible | Impossible | Impossible | Yes |
| `READ ONLY` (Oracle) | Impossible | Impossible | Impossible | Yes, but it does not allow modifications |

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- ... statements ...
-- If another session committed a change to a row this transaction wants to modify:
-- ORA-08177: can't serialize access for this transaction
```

With `SERIALIZABLE`, Oracle does not make you wait: it **fails** and the application must retry the whole transaction. It is the price of maximum isolation, which is why it is only used when the calculation requires an absolutely stable snapshot.

> [!NOTE]
> No isolation level prevents the **lost update** if the application reads, calculates outside the database and writes an absolute value. `SERIALIZABLE` detects it (`ORA-08177`), but in `READ COMMITTED` (the normal mode) it has to be avoided explicitly (§8.5).

### 8.4 Automatic row locking

Every `INSERT`, `UPDATE`, `DELETE` or `MERGE` statement automatically acquires:

- an **exclusive row lock** (*TX row lock*) on each row it modifies, which is held **until the `COMMIT` or the `ROLLBACK`**;
- a **shared table lock** (*row exclusive* mode), which does not get in the way of other DML statements but **prevents DDL** on that table while the transaction lives.

Oracle does **not** escalate row locks to table locks, and there is no practical limit on the number of locked rows: the lock information is stored in the data block itself.

What happens when two sessions write the same row:

| t | Session A (school office) | Session B (tutor) |
|---|---|---|
| 1 | `UPDATE enrolment SET final_mark = final_mark + 1 WHERE enrolment_id = 10110;` | |
| 2 | | `SELECT final_mark FROM enrolment WHERE enrolment_id = 10110;` → **7**, without waiting |
| 3 | | `UPDATE enrolment SET final_mark = final_mark + 2 WHERE enrolment_id = 10110;` → **waits** |
| 4 | `COMMIT;` | → is released, **rereads 8** and writes 8 + 2 = **10** |
| 5 | | `COMMIT;` |

Note the essential point of step 4: when released, B does **not** apply its change to the 7 it saw before, but **reads** the current value **again**. That is why `SET final_mark = final_mark + 2` **does not lose** A's increment: the result is 10 and not 9. Check it in the §7.2 lab with the **"Sesión bloqueada"** scenario.

To see who is blocking whom you need a third administration session:

```sql
-- Blocked sessions and who is blocking them
SELECT sid, username, blocking_session, event, seconds_in_wait
FROM   v$session
WHERE  blocking_session IS NOT NULL;
```

| View | What it is for |
|---|---|
| `V$SESSION` | The `blocking_session` column and the `enq: TX - row lock contention` event |
| `V$LOCK` | Granted (`LMODE`) and requested (`REQUEST`) locks; type `TX` for transactions and `TM` for tables |
| `DBA_BLOCKERS` / `DBA_WAITERS` | Direct list of blocking and blocked sessions |
| `V$TRANSACTION` | Active transactions and the *undo* space they use |

### 8.5 Pessimistic locking: `SELECT … FOR UPDATE`

If the application needs to read data **with the intention of modifying it**, it can lock it at read time. This is **pessimistic locking**: conflict is assumed and prevented.

```sql
-- Locks the rows it returns, as if it had modified them
SELECT final_mark FROM enrolment WHERE enrolment_id = 10110 FOR UPDATE;
-- ... the application calculates ...
UPDATE enrolment SET final_mark = 8 WHERE enrolment_id = 10110;
COMMIT;                                   -- the lock is released here
```

| Variant | Behaviour if the row is already locked |
|---|---|
| `FOR UPDATE` | **Waits** indefinitely |
| `FOR UPDATE NOWAIT` | Fails instantly: `ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired` |
| `FOR UPDATE WAIT 5` | Waits 5 seconds and then fails: `ORA-30006: resource busy; acquire with WAIT timeout expired` |
| `FOR UPDATE SKIP LOCKED` | **Skips** the locked rows and returns the rest: the work-queue pattern |
| `FOR UPDATE OF m.final_mark` | In a query with several tables, locks only the rows of that column's table |

> [!TIP]
> In an interactive application, a plain `FOR UPDATE` is almost always a mistake: it leaves a hung window locking rows. Use `NOWAIT` or `WAIT n` and show the person an understandable message ("another user is editing this mark, try again in a few seconds") instead of a frozen screen.

### 8.6 Optimistic locking: version column

**Optimistic locking** locks nothing: it assumes conflict is rare and merely **detects** it when writing. It is the strategy of almost all web applications, because it does not keep transactions open between requests.

```sql
-- A version column is added to the table
ALTER TABLE enrolment ADD (version NUMBER(10) DEFAULT 0 NOT NULL);
```

1. The application **reads** the data and its version: `final_mark = 7`, `version = 3`.
2. The person edits and submits the form (minutes may pass; there is no open transaction).
3. The application **writes checking the version**:

```sql
UPDATE enrolment
SET    final_mark = 8,
       version    = version + 1
WHERE  enrolment_id = 10110
AND    version = 3;
```

- If it returns **1 row**, nobody else has touched the data: `COMMIT`.
- If it returns **0 rows**, someone else modified it between the read and the write. The application overwrites nothing: it warns, reads again and offers to retry.

```sql
-- Variant without a new column: check the value that was read
UPDATE enrolment SET final_mark = 8
WHERE  enrolment_id = 10110 AND final_mark = 7;   -- 0 rows = conflict
```

| Strategy | When it is suitable | Drawback |
|---|---|---|
| **Pessimistic** (`FOR UPDATE`) | Likely conflict, short edit, critical operations (booking the last place) | Blocks other sessions; does not work across web requests |
| **Optimistic** (version) | Unlikely conflict, long edit, web and mobile applications | The second user's work is lost and has to be repeated |
| **Calculation inside the DBMS** (`SET x = x + 1`) | Whenever the new value can be expressed in terms of the previous one | Not valid if the calculation needs external logic |

> [!IMPORTANT]
> The third option is the cheapest and the most forgotten. `UPDATE group_places SET free_places = free_places - 1 WHERE group_code = '1DAM' AND free_places > 0` solves locking, calculation and validation in one go: if it returns 0 rows, there were no places left. Whenever you can, **let the database read the value it is going to modify**.

{{< quiz >}}
- q: "Session A runs an `UPDATE` on enrolment 10110 and does not commit. What happens if session B runs `SELECT final_mark FROM enrolment WHERE enrolment_id = 10110;`?"
  options: ["It waits until A commits", "It returns A's new value", "It returns the last committed value, without waiting", "Error ORA-00054"]
  answer: 2
  explain: "Multiversion read consistency rebuilds for B the last committed version from the *undo* information. Readers do not wait and never see uncommitted data; waiting or reading the new value would be the behaviour of a DBMS with read locks."
- q: "Two teachers read `final_mark = 7` and write, one `SET final_mark = 8` and the other `SET final_mark = 9`, both committing. What problem has occurred?"
  options: ["Dirty read", "Phantom read", "Lost update", "Deadlock"]
  answer: 2
  explain: "It is the **lost update**: the second `UPDATE` overwrites the first because it calculated the new value from a read that was already out of date. No Oracle isolation level prevents it in `READ COMMITTED`: you have to use `FOR UPDATE`, a version column or express the calculation inside the `UPDATE`."
{{< /quiz >}}

---

## 9. Deadlocks

### 9.1 What a deadlock is

A **deadlock** occurs when two transactions wait for each other and neither can move forward. Each one has what the other needs.

| t | Session A | Session B |
|---|---|---|
| 1 | `UPDATE enrolment SET final_mark = final_mark + 1 WHERE enrolment_id = 10110;` | |
| 2 | | `UPDATE enrolment SET final_mark = final_mark + 1 WHERE enrolment_id = 10109;` |
| 3 | `UPDATE ... WHERE enrolment_id = 10109;` → **waits for B** | |
| 4 | | `UPDATE ... WHERE enrolment_id = 10110;` → waits for A: **cycle** |
| 5 | `ORA-00060: deadlock detected while waiting for resource` | still waiting |

```mermaid
flowchart LR
    A[Session A<br/>holds 10110] -->|waits for 10109| B[Session B<br/>holds 10109]
    B -->|waits for 10110| A
```

Unlike a normal wait, a deadlock **does not resolve itself over time**. That is why Oracle detects it automatically (within a few seconds) and breaks it.

### 9.2 What Oracle does exactly

> [!IMPORTANT]
> Oracle undoes **the statement** of one of the two sessions, **not its whole transaction**. The chosen session receives `ORA-00060`, still has its transaction open and **keeps the locks it had already acquired**. The other session **keeps waiting** until the first one does `COMMIT` or `ROLLBACK`.

This has a very important practical consequence: **receiving `ORA-00060` does not leave you in a clean state**. If the application ignores the error and carries on, it may commit half an operation. The correct handling is:

1. Catch the error.
2. `ROLLBACK` the whole transaction (this releases the other session).
3. Retry the operation from the beginning, once or twice, with a short wait.
4. If it fails again, report and log the incident.

Oracle also writes a **trace file** in the diagnostic directory with the wait graph, the statements involved and the rows in conflict. It is the first source to look at when a deadlock repeats itself in production.

### 9.3 How to prevent it

| Measure | Why it works |
|---|---|
| **Access resources in the same order** throughout the application | If every transaction locks 10109 first and then 10110, a cycle cannot form |
| **Short transactions** | Less time holding locks means less chance of crossing paths |
| Group the modifications into **a single statement** | A statement with a `WHERE` that covers all the rows acquires the locks at once |
| **Index the foreign keys** (Unit 3) | Without an index, deleting a parent row locks the whole child table and multiplies conflicts |
| Avoid human interaction inside the transaction | An open form is an open lock |
| Use `NOWAIT` or `WAIT n` where waiting is not acceptable | Fails fast and in a controlled way instead of piling up waits |

> [!TIP]
> To check the first measure, repeat the lab scenario making **both sessions modify 10110 first and then 10109**. The deadlock disappears: the second session simply waits. It shows that a deadlock is almost never a problem with the DBMS, but with the **order** in which the application touches the data.

> [!WARNING]
> **Do not confuse a wait with a deadlock.** A session that has been "hung" for a minute is almost always waiting for a lock that someone has left open without committing (a colleague who went for lunch with the `COMMIT` pending, a graphical tool with a half-edited cell). That is not `ORA-00060`: it is diagnosed with `V$SESSION.blocking_session` and resolved by committing or rolling back the other transaction.

Repeat the **"Interbloqueo (ORA-00060)"** scenario in the [transactions lab](#transactions-and-concurrency-lab) and read the chronological log step by step: notice that, after the error, session B **is still waiting** and only moves on when A runs `ROLLBACK`.

---

{{< sesion n="11" h="1" tipo="t" >}}Referential integrity and deferred constraints{{< /sesion >}}

## 10. Referential Integrity and Deferred Constraints

Criteria RA2.g (*apply integrity rules*) and RA5.d (*maintain integrity and consistency*) meet in this section: the constraints we declared in Unit 3 act **during** the modifications in this unit.

### 10.1 When Oracle checks a constraint

By default, constraints are **`NOT DEFERRABLE`**: Oracle checks them **at the end of each statement**. If the statement breaks them, it undoes the whole statement (statement atomicity) and the transaction continues.

| When it is checked | Declaration | If it fails |
|---|---|---|
| At the end of each statement | `NOT DEFERRABLE` (default) | The **statement** fails; the transaction remains open |
| At `COMMIT` | `DEFERRABLE INITIALLY DEFERRED` | The `COMMIT` fails and **the whole transaction** is undone |
| Configurable per transaction | `DEFERRABLE INITIALLY IMMEDIATE` | Depending on how it has been set with `SET CONSTRAINTS` |

### 10.2 When deferred constraints are essential

**Case 1 · Circular references.** In EduGest, `DEPARTMENT.HEAD_ID` points to `TEACHER` and `TEACHER.DEPARTMENT_ID` points to `DEPARTMENT`. To add a new department with its head, with immediate constraints you have to do it in three steps:

```sql
-- With immediate constraints: the department has to be inserted without a head
INSERT INTO department (department_id, name) VALUES (6, 'Comercio y Marketing');
INSERT INTO teacher (teacher_id, id_card, name, surnames, email, department_id)
VALUES (113, '48777111K', 'Irene', 'Mas Gomis', 'imas@edugest.es', 6);
UPDATE department SET head_id = 113 WHERE department_id = 6;
COMMIT;
```

It works because `HEAD_ID` accepts nulls. If it were mandatory, **there would be no valid order** and deferred constraints would be the only solution:

```sql
ALTER TABLE department DROP CONSTRAINT fk_department_head;
ALTER TABLE department ADD CONSTRAINT fk_department_head
    FOREIGN KEY (head_id) REFERENCES teacher (teacher_id)
    DEFERRABLE INITIALLY DEFERRED;

-- Now the order does not matter: the check is done at COMMIT
INSERT INTO department (department_id, name, head_id)
VALUES (7, 'Imagen y Sonido', 114);                       -- teacher 114 does not exist yet
INSERT INTO teacher (teacher_id, id_card, name, surnames, email, department_id)
VALUES (114, '48777222L', 'Óscar', 'Prats Bou', 'oprats@edugest.es', 7);
COMMIT;                                                   -- all correct
```

**Case 2 · Bulk loads.** When loading a file that has parents and children mixed together, deferring the foreign keys avoids having to sort it first and speeds up the load.

**Case 3 · Reassigning keys.** When renumbering identifiers (`UPDATE` on a parent and on its children), deferring allows the database to be temporarily inconsistent **inside** the transaction, never outside.

### 10.3 `SET CONSTRAINTS`

A `DEFERRABLE INITIALLY IMMEDIATE` constraint behaves like a normal one, but can be postponed when it suits you:

```sql
SET CONSTRAINTS fk_enrolment_module DEFERRED;
SET CONSTRAINTS ALL DEFERRED;                       -- all the deferrable ones in the transaction
SET CONSTRAINTS fk_enrolment_module IMMEDIATE;      -- checks what has been done so far
ALTER SESSION SET CONSTRAINTS = DEFERRED;           -- for the whole session
```

`SET CONSTRAINTS ... IMMEDIATE` is very useful halfway through a script: it checks at that point, and if something is wrong you know before carrying on, instead of finding out at the end.

### 10.4 What happens if the deferred check fails

```sql
INSERT INTO enrolment (student_id, module_id, academic_year)
VALUES (1001, 999, '2026-27');      -- module 999 does not exist, but the FK is deferred
-- 1 row created  (no error!)
COMMIT;
-- ORA-02091: transaction rolled back
-- ORA-02291: integrity constraint (EDUGEST.FK_ENROLMENT_MODULE) violated - parent key not found
```

> [!CAUTION]
> Notice the difference: an immediate constraint undoes **the statement** and lets you carry on; a deferred constraint that fails at `COMMIT` undoes **the whole transaction** (`ORA-02091`). If your script had been loading for four hours, all of it is lost. That is why, when you defer constraints, run `SET CONSTRAINTS ALL IMMEDIATE` at intermediate points to detect the problem as early as possible.

### 10.5 Other measures to maintain integrity

| Measure | Where it is implemented | Example in EduGest |
|---|---|---|
| Declarative constraints | In the schema (Unit 3) | `UQ_ENROLMENT`, `CK_ENROLMENT_MARK`, foreign keys |
| Transactions | In the script or the application | Enrolment + adjusting places |
| Rules that a `CHECK` cannot express | Script or application (documented) | "A teacher cannot have more than 20 hours a week" |
| Input validation | In the application | Student number format before it reaches the database |
| Periodic checks | Audit scripts (second part of the unit) | Looking for absences without an enrolment, marks out of range |

> [!NOTE]
> A `DEFERRABLE` constraint of type `PRIMARY KEY` or `UNIQUE` uses a **non-unique** index (it must allow temporary duplicates inside the transaction). This can change the execution plans of some queries, so it is not a good idea to declare every constraint deferrable "just in case": do it only where the design requires it.

---

{{< tarjetas titulo="Review the terms of unit 5" >}}
- t: "Transaction"
  d: "Sequence of operations run as a unit: all or nothing."
- t: "COMMIT"
  d: "Commits the transaction's changes and makes them permanent."
- t: "ROLLBACK"
  d: "Undoes all the transaction's uncommitted changes."
- t: "SAVEPOINT"
  d: "Intermediate point you can go back to without undoing the whole transaction."
- t: "Lock"
  d: "Reservation of a row so that another session cannot modify it at the same time."
- t: "Deadlock"
  d: "Two sessions waiting for each other: the DBMS aborts one."
{{< /tarjetas >}}

---

## 11. Common Errors

| Symptom | Cause | Solution |
|---|---|---|
| "I have modified more rows than I wanted" | `UPDATE` or `DELETE` without a `WHERE` or with a `WHERE` that is too broad | Immediate `ROLLBACK`. And from now on, the `SELECT` with the same `WHERE` first (§1.3) |
| Another session does not see my changes | The `COMMIT` is missing | `COMMIT` once you have checked the result |
| "`ROLLBACK` undoes nothing" | Auto-commit is on, or there is DDL in between | Turn off auto-commit (§1.4) and take the DDL out of the transaction |
| The statement hangs without an error | Waiting for a row lock from another uncommitted session | `SELECT sid, blocking_session, event FROM v$session WHERE blocking_session IS NOT NULL` and ask the other session to commit |
| `ORA-00060: deadlock detected while waiting for resource` | Two sessions wait for each other in crossed order | `ROLLBACK`, retry and review the **order** of access to the data (§9.3) |
| `ORA-00054` / `ORA-30006` | `NOWAIT` or `WAIT n` on a locked row | Retry later; it is the intended behaviour |
| `ORA-02291: parent key not found` | Foreign key to a row that does not exist | Insert the parent row first, or correct the value |
| `ORA-02292: child record found` | A parent with child rows is deleted or modified | Delete or reassign the children first, or declare `ON DELETE CASCADE` if it makes sense |
| `ORA-02266` when truncating | There are enabled foreign keys pointing at the table | Truncate the child tables first |
| `ORA-30926: unable to get a stable set of rows in the source tables` | The `MERGE` source has several rows for each target row | Deduplicate the source with `GROUP BY` or reject the file |
| `ORA-01555: snapshot too old` | Long query while there is a lot of writing | Shorten the query; do not `COMMIT` inside a loop that reads (§7.5) |
| `ORA-02091` + `ORA-02291` at `COMMIT` | A deferred constraint was broken | The whole transaction has been undone: fix the data and use `SET CONSTRAINTS ... IMMEDIATE` at intermediate points |
| "A colleague's change has been lost" | Lost update | Pessimistic locking, a version column or calculation inside the `UPDATE` (§8.6) |

---

## 12. Good Practices

- **Always write the `SELECT` before the `UPDATE` or `DELETE`**, with the same condition, and compare the number of rows.
- **Never write an `UPDATE` or a `DELETE` without a `WHERE`** unless you want to affect the whole table; if you really do, leave it commented and justified.
- **Always list the columns** in `INSERT`s, even though SQL lets you omit them.
- **Turn off auto-commit** and commit explicitly, once you have checked the result.
- **One transaction = one logical unit of work.** Neither one statement per transaction, nor a whole script without checkpoints.
- **Short transactions without human interaction.** If you have to wait for a person, use optimistic locking.
- **Never mix DDL and DML** in the same transaction: DDL commits without warning.
- **Always access tables and rows in the same order** throughout the application: it is the best prevention against deadlock.
- **Let the database read the value it is going to modify** (`SET x = x - 1`) instead of calculating it outside.
- **Copy before modifying** (`CREATE TABLE bak_... AS SELECT ...`) and keep the copy until you have verified the result.
- **Do not delete information with administrative value**: use logical deletion and keep the record.

---

## 13. Summary

| Key idea | Detail |
|---|---|
| DML modifies the contents | `INSERT`, `UPDATE`, `DELETE`, `MERGE`. TCL decides when it is final |
| The condition is what matters | First the `SELECT` with the same `WHERE`; without a `WHERE`, the whole table is affected |
| `INSERT` | Column list mandatory in professional code; `DEFAULT` ≠ `NULL`; `INSERT ALL` for several rows; `RETURNING … INTO` for the generated key |
| `UPDATE` | Several columns at once; expressions on the previous value; subqueries in the `SET` and in the `WHERE`. Oracle has **no** `ON UPDATE CASCADE` |
| `DELETE` versus `TRUNCATE` | `DELETE` is DML, accepts `WHERE` and can be undone; `TRUNCATE` is DDL, empties everything and **cannot** be undone |
| Cascades | `ON DELETE CASCADE` deletes rows the counter does not show; query `USER_CONSTRAINTS` before deleting a parent |
| Queries into tables | `INSERT … SELECT` loads an existing table; CTAS creates it (but does not copy the constraints) |
| `MERGE` | *Upsert* in a single statement; with a `WHERE` in the `UPDATE` it is idempotent; `ORA-30926` warns of duplicate sources |
| Transaction | Logical unit of work with the **ACID** properties. In Oracle it starts with the first DML and ends with `COMMIT`, `ROLLBACK` or **any DDL** |
| Statement atomicity | A statement that fails is undone on its own; the transaction stays open. Check errors before committing |
| `SAVEPOINT` | Partial rollback; keeps the earlier locks and does not close the transaction |
| Read consistency | Multiversion: readers do not block writers or see uncommitted data. `READ COMMITTED` by default; `SERIALIZABLE` and `READ ONLY` available |
| Locks | Exclusive row locks, until the `COMMIT`. `FOR UPDATE [NOWAIT \| WAIT n \| SKIP LOCKED]` for pessimistic locking; a version column for optimistic locking |
| Deadlock | `ORA-00060`: Oracle undoes **one statement**, not the transaction. Prevented by ordering access and shortening transactions |
| Deferred constraints | `DEFERRABLE INITIALLY DEFERRED` checks at `COMMIT`; if it fails, **the whole** transaction is undone (`ORA-02091`) |

---

## 14. Self-Assessment

{{< quiz >}}
- q: "What check must **always** precede a `DELETE` on a real database?"
  options: ["Counting the rows in the table", "Running the `SELECT` with the same `WHERE` and checking the rows", "Running `COMMIT` to fix the state", "Creating an index on the `WHERE` column"]
  answer: 1
  explain: "The `SELECT` with the same condition shows exactly the rows that are going to be deleted. Running `COMMIT` beforehand is exactly the opposite of what you want: it closes the door to `ROLLBACK`."
- q: "`INSERT INTO enrolment (student_id, module_id, academic_year, enrolment_date) VALUES (1001, 2, '2026-27', NULL);` on the EduGest schema…"
  options: ["Stores today's date because of the `DEFAULT SYSDATE`", "Fails with ORA-01400 because the column is `NOT NULL`", "Stores `NULL` in the date", "Fails with ORA-00947"]
  answer: 1
  explain: "`DEFAULT` only takes effect if the column **is omitted**. By writing `NULL` explicitly, Oracle tries to store the null and the `NN_ENROLMENT_DATE` constraint rejects it. To ask for the default value you write the word `DEFAULT` or omit the column."
- q: "You want to raise the hours of four modules by 5%. Which statement is correct and safe?"
  options: ["`UPDATE module SET hours = hours * 1.05;`", "`UPDATE module SET hours = ROUND(hours * 1.05) WHERE programme_code = 'DAW' AND course_year = 2;`", "`UPDATE module SET hours = hours + 5;`", "`MERGE INTO module USING module ...`"]
  answer: 1
  explain: "The expression uses each row's previous value, rounds (the column is `NUMBER(3)`) and **has a `WHERE`**. The first option would modify all 24 modules and the third would add 5 hours, not 5%."
- q: "How do `DELETE FROM absence;` and `TRUNCATE TABLE absence;` differ?"
  options: ["Not at all: both empty the table", "`DELETE` is DML and reversible with `ROLLBACK`; `TRUNCATE` is DDL, commits and cannot be undone", "`TRUNCATE` accepts `WHERE` and `DELETE` does not", "`DELETE` also removes the table's structure"]
  answer: 1
  explain: "`TRUNCATE` is DDL: it carries an implicit `COMMIT`, does not accept `WHERE` and frees the space. `DELETE` writes *undo* row by row and that is why it can be undone."
- q: "`DELETE FROM teacher WHERE teacher_id = 105;` is run and Oracle answers ORA-02292. What does it mean?"
  options: ["The teacher does not exist", "There are child rows that reference them (in `TEACHES`) and their foreign key does not allow the deletion", "A `COMMIT` is missing", "The table is locked by another session"]
  answer: 1
  explain: "ORA-02292 is *child record found*: there is at least one child row. `FK_TEACHES_TEACHER` has no delete rule, so it protects the parent row. The group they are tutor of would have been handled, because `FK_GROUP_TUTOR` is `ON DELETE SET NULL`."
- q: "A `MERGE` has `WHEN MATCHED THEN UPDATE SET final_mark = o.mark WHERE final_mark <> o.mark`. What does that `WHERE` contribute?"
  options: ["It avoids error ORA-30926", "It makes the statement idempotent and reduces the rows modified and locked", "It allows the rows that do not exist to be inserted", "It is mandatory in Oracle"]
  answer: 1
  explain: "Only what really changes is updated: the second run merges 0 rows, less *redo* is written and fewer rows are locked. `ORA-30926` is due to duplicate sources and is fixed in the `USING`."
- q: "Session A runs an `UPDATE` on a row without committing. Session B runs an `UPDATE` on **the same** row. What happens?"
  options: ["B receives an immediate error", "B overwrites A's value", "B waits until A runs `COMMIT` or `ROLLBACK`", "B reads A's uncommitted value"]
  answer: 2
  explain: "Writers block each other on the same row. B waits (event `enq: TX - row lock contention`) and, when released, **rereads** the current value before applying its change. With `NOWAIT` it would receive an immediate error (ORA-00054)."
- q: "Oracle detects a deadlock and returns ORA-00060 to session A. What state is left?"
  options: ["A's transaction has been fully undone and its locks released", "Only A's last statement has been undone; its transaction is still open and keeps its locks", "Both transactions have been undone", "A carries on and the other session receives the error"]
  answer: 1
  explain: "Oracle breaks the cycle by undoing **one statement**, not the transaction. That is why the application must catch ORA-00060 and run an explicit `ROLLBACK`: until then, the other session keeps waiting."
- q: "Which of these strategies prevents the lost update **without** holding locks between web requests?"
  options: ["`SELECT ... FOR UPDATE` when loading the form", "`SET TRANSACTION ISOLATION LEVEL READ COMMITTED`", "Optimistic locking: `UPDATE ... WHERE id = :id AND version = :v` and checking that it affects 1 row", "Increasing `UNDO_RETENTION`"]
  answer: 2
  explain: "Optimistic locking detects the conflict when writing (0 rows affected) without holding anything locked while the person fills in the form. `FOR UPDATE` would be pessimistic locking and would leave rows locked for minutes."
- q: "A foreign key is declared `DEFERRABLE INITIALLY DEFERRED` and an orphan row is inserted. When does it fail and with what scope?"
  options: ["At the `INSERT`, undoing only that statement", "At `COMMIT`, undoing **the whole** transaction (ORA-02091)", "Never: the constraint is disabled", "At the next `SELECT` on the table"]
  answer: 1
  explain: "The check is postponed until `COMMIT`. If it fails, Oracle cannot undo just one statement: it undoes the whole transaction (`ORA-02091: transaction rolled back`, together with the specific ORA-02291)."
{{< /quiz >}}

## References

- [Oracle AI Database 26ai: SQL Language Reference, *INSERT*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/INSERT.html).
- [Oracle AI Database 26ai: SQL Language Reference, *UPDATE*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/UPDATE.html).
- [Oracle AI Database 26ai: SQL Language Reference, *DELETE*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/DELETE.html).
- [Oracle AI Database 26ai: SQL Language Reference, *MERGE*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/MERGE.html).
- [Oracle AI Database 26ai: SQL Language Reference, *COMMIT*, *ROLLBACK*, *SAVEPOINT* and *SET TRANSACTION*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/).
- [Oracle AI Database 26ai: Database Concepts, *Transactions*](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/transactions.html).
- [Oracle AI Database 26ai: Database Concepts, *Data Concurrency and Consistency*](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html).
- [Oracle AI Database 26ai: Database Development Guide, *Maintaining Data Integrity in Database Applications*](https://docs.oracle.com/en/database/oracle/oracle-database/26/adfns/maintaining-data-integrity.html).
- [Royal Decree 1629/2009, of 30 October (module 0372 Database Management)](https://www.boe.es/eli/es/rd/2009/10/30/1629) (Spanish).
