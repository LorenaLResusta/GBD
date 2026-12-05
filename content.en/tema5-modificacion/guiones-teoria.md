---
title: "Theory · Statement scripts"
weight: 20
bookToc: true
---

# Unit 5 · Statement scripts

## Unit summary

So far, each modification has been written as a standalone statement. But the school's real tasks (registering new students, moving them up a year, loading marks) are **sequences of statements** that must run in order, must not leave the database half done if something fails, and are repeated every year. Those tasks are written as **scripts**: files that can be read, reviewed, repeated and audited.

When the script needs to **decide** (does the student have enough absences to lose continuous assessment?), **repeat** (go through all the students in a group) or **react to an error** (what do I do if the module doesn't exist?), SQL alone is not enough. For that, Oracle offers **PL/SQL** (*Procedural Language / SQL*): SQL plus variables, conditions, loops and exceptions, organised in **blocks** that are included inside the script.

The unit moves forward in four steps: first, what ways of automating there are and which tools we work with (§1 and §2); then the PL/SQL block, variables and flow control (§3 to §5); next, error handling with exceptions (§6); and finally how to design a professional **maintenance script**: transactional, repeatable and testable (§7).

All the examples run on the **EDUGEST** reference schema with the [project scripts](/guia/proyecto-edugest#4-downloadable-scripts) loaded (32 students, 143 enrolments, 46 absences) and use the syntax of **Oracle AI Database 26ai Free**. Each example states the output you should get. When something is specific to a particular DBMS it is marked with a label or a note.

{{< ra "RA5:e" >}}

### Learning objectives

When you finish this part you will be able to:

- Tell a script apart from an anonymous block and choose the right form of automation for each task.
- Edit and run scripts with SQL Developer, SQLcl or SQL\*Plus, using substitution variables and the output of `DBMS_OUTPUT`.
- Write PL/SQL blocks with variables, constants and `%TYPE` and `%ROWTYPE` types, and distinguish the client's substitution variables from the server's PL/SQL variables.
- Apply flow control structures (`IF`, `CASE`, `LOOP`, `WHILE`, `FOR`).
- Handle errors with predefined and user-defined exceptions, `PRAGMA EXCEPTION_INIT` and `RAISE_APPLICATION_ERROR`.
- Design transactional, repeatable and verifiable maintenance scripts.

### Schedule

This part of the unit takes **8 classroom hours** (5 of theory and 3 of practice). It develops criterion RA5.e (*design statement scripts to carry out complex tasks*) and builds on the first part of the unit. Long practicals and the project are completed outside class time.

{{< sesiones unidad="T5" horas="8" parte="Statement scripts" >}}
items:
  - {h: 1, tipo: T, t: "Ways to automate, tools and running scripts", ref: "§1 and §2"}
  - {h: 1, tipo: T, t: "PL/SQL block, variables and types", ref: "§3 and §4"}
  - {h: 1, tipo: T, t: "Flow control structures", ref: "§5"}
  - {h: 1, tipo: T, t: "Exceptions", ref: "§6"}
  - {h: 1, tipo: P, t: "Enrolment with exceptions", ref: "Practical 5.8"}
  - {h: 1, tipo: T, t: "Maintenance scripts: structure, idempotence and testing", ref: "§7"}
  - {h: 1, tipo: P, t: "Challenge: year promotion script", ref: "Practical 5.9"}
  - {h: 1, tipo: P, t: "EduGest maintenance scripts", ref: "EduGest project 5"}
autonomo:
  - "First blocks: a student's record (Practical 5.7)"
  - "Finish at home whatever there was no time for in practicals 5.7 and 5.8"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}

> [!IMPORTANT]
> Always work connected as `EDUGEST` with output turned on (`SET SERVEROUTPUT ON`). All the code in this unit is tested with a fixed method:
>
> 1. **Predict** what it should display or return before running it.
> 2. Run it and compare with the output shown in the notes.
> 3. If it fails, read the error **from top to bottom**: the first message (`PLS-` at compile time, `ORA-` at run time) is the cause; the following ones only say where it happened.
> 4. Save each script in its own `.sql` file: that way it can be repeated and versioned.

---


{{< sesion n="1" h="1" tipo="t" >}}Ways to automate, tools and running scripts{{< /sesion >}}

## 1. Programming Inside the Server

### 1.1 What problem it solves

SQL is a **declarative** language: you say *what* you want, not *how* to get it. It is excellent for querying and modifying sets of rows, but it has no variables, conditions or loops, and no way of reacting to an error. As soon as a task needs any of those things, there are two options: take the data out to an application and program the logic there, or **program it inside the database**.

Think about enrolling a student in EduGest. Before inserting the row you have to check that the student exists and has a group, that the module belongs to their programme, that they are not already enrolled that year and that they have not used up their four attempts. That is four queries, three decisions and an `INSERT`: it is no longer a statement, it is a small program.

### 1.2 Ways of automating tasks

Criterion RA5.e asks you to design **scripts** that automate complex tasks. In Oracle there are two ways of writing them:

| Form | What it is | When it runs | Example in EduGest |
|---|---|---|---|
| **Script** | Text file with SQL statements and client commands | When someone launches it (`@file.sql`) | `edugest_01_schema.sql` |
| **Anonymous block** | Unnamed PL/SQL block that the client sends to the server | When the client sends it; it is not stored | A one-off check calculation |

A script can contain anonymous blocks. Outside the server there are other valid ways to launch them: the operating system's task scheduler (`cron`, Windows Task Scheduler) running SQLcl, or the application itself.

### 1.3 What PL/SQL is

**PL/SQL** is Oracle's procedural extension of SQL. A PL/SQL program is sent to the server and run by the **PL/SQL engine**, which takes care of the procedural instructions (assignments, conditions, loops) and hands the SQL statements it finds (`SELECT`, `INSERT`, `UPDATE`...) to the **SQL engine**.

```text
       Client (SQL Developer, SQLcl, application)
                       │  PL/SQL block
                       ▼
        ┌─────────────────────────────────┐
        │          ORACLE SERVER          │
        │   PL/SQL engine ──statements──► SQL engine ──► Data
        │   (variables, IF, loops,       │  (SELECT, INSERT...)
        │    exceptions)   ◄────result───┘
        └─────────────────────────────────┘
```

Each switch from one engine to the other (*context switch*) has a small but measurable cost. That is why, when a task can be written as **a single SQL statement**, that is almost always the best version.

{{< sgbd "Oracle 26ai" >}}

PL/SQL is Oracle's own. Each DBMS has its language: PostgreSQL uses **PL/pgSQL**, MySQL and MariaDB use the stored routine language **SQL/PSM**, SQL Server uses **Transact-SQL (T-SQL)**. The concepts (variables, conditions, loops, exceptions) are the same; the syntax changes.

---

## 2. Tools and Running Scripts

### 2.1 Tools for editing scripts

Criterion RA5.e asks you to identify the available tools. A PL/SQL script is text: it can be written in any editor, but specialised tools add highlighting, direct execution and access to the data dictionary.

| Tool | Type | What it offers | When to use it |
|---|---|---|---|
| **Oracle SQL Developer** | Graphical, free | Editor with autocompletion, object tree, PL/SQL debugger, *DBMS Output* panel | Daily development and debugging |
| **SQL Developer extension for VS Code** | Graphical (VS Code extension) | The same inside the editor you already work in, with integrated version control | If the rest of the project is edited in VS Code |
| **SQLcl** (`sql`) | Command line | A modern SQL\*Plus: history, autocompletion, result formatting (`SET SQLFORMAT`) | Automation and remote work |
| **SQL\*Plus** (`sqlplus`) | Command line | The classic tool, present in every installation | Servers where this is all there is |
| **Text editor + Git** | Text | Versioned, reviewable scripts | Always: **the script in Git is the source of truth** |

> [!NOTE]
> In the *Oracle AI Database 26ai Free* container the service students connect to is `FREEPDB1`: `sql edugest@localhost:1521/FREEPDB1`.

### 2.2 Methods for running scripts

Criterion RA5.e asks you to recognise the methods of running scripts. A script can be run in several ways:

| Method | Where | What it does |
|---|---|---|
| `@path/file.sql` | SQLcl, SQL\*Plus | Runs the script. The path is relative to the current directory |
| `@@file.sql` | SQLcl, SQL\*Plus | Runs the script **relative to the script that calls it**: useful in a master script that calls others |
| `START file.sql` | SQLcl, SQL\*Plus | Synonym for `@` |
| `sql edugest@service @file.sql` | Terminal | Connects and runs the script in *batch* mode (no interaction) |
| `F5` (*Run Script*) | SQL Developer | Runs the **whole** script as it is; `Ctrl+Enter` runs only the statement under the cursor |


A script can receive **positional parameters** (`&1`, `&2`...), which the client substitutes before sending anything to the server:

```sql
-- group_report.sql · Usage: @group_report.sql 2DAW
SET VERIFY OFF
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
SPOOL report_&1..txt

SELECT student_number, surnames, name
FROM   student
WHERE  group_code = '&1'
ORDER  BY surnames;

SPOOL OFF
```

{{< sgbd "Oracle 26ai" >}}

Launching `@group_report.sql 2DAW` creates the file `report_2DAW.txt` (the second dot in `&1..txt` is the literal one; the first one ends the variable name) with:

| STUDENT_NUMBER | SURNAMES | NAME |
|---|---|---|
| 10450851 | Amorós Guillem | Sara |
| 10450777 | Carbonell Soriano | Elena |
| 10450814 | Planelles Marco | Sofía |
| 10450740 | Sala Brotons | Mateo |
| 10450888 | Verdú Castelló | Nicolás |

*5 rows*

The commands in a script are of two kinds that should not be confused:

| Kind | Examples | Who understands them |
|---|---|---|
| **SQL statements and PL/SQL blocks** | `SELECT`, `INSERT`, `CREATE TABLE`, `BEGIN ... END;` | The Oracle **server** |
| **Client commands** | `SET SERVEROUTPUT ON`, `SET VERIFY OFF`, `SPOOL`, `DEFINE`, `ACCEPT`, `WHENEVER`, `@` | Only **SQLcl and SQL\*Plus** (SQL Developer understands most of them). The server does not know them |

### 2.3 How each thing is terminated: `;` and `/`

The client needs to know where each statement ends in order to send it to the server. The rule is simple but it causes many beginner mistakes:

| What you write | Terminator | Reason |
|---|---|---|
| SQL statement (`SELECT`, `UPDATE`...) | `;` | The semicolon belongs to the client: it tells it "send this" |
| Client command (`SET`, `SPOOL`...) | Nothing (end of line) | It is not SQL |
| Anonymous PL/SQL block | `;` **and** `/` on a line of its own | Inside the block there are many `;`, so the `;` no longer tells where it ends. The `/` says "the block ends here, send it" |

```sql
BEGIN
    DBMS_OUTPUT.PUT_LINE('Hello');  -- this ; closes the PL/SQL instruction
END;                                 -- this ; closes the block
/                                    -- this / sends it to the server
```

> [!WARNING]
> If you forget the `/`, SQLcl sits waiting without running anything (sometimes it shows a line number, `2  3  4...`). If you write one too many, you run the last block **again**. A repeated `CREATE OR REPLACE` is harmless; a block with an `INSERT` is not.

### 2.4 Server output: `DBMS_OUTPUT`

PL/SQL has no `PRINT` instruction. The `DBMS_OUTPUT` package writes text to a **server buffer**, and it is the client that dumps it to the screen when the block finishes, **if it has been asked to**:

```sql
SET SERVEROUTPUT ON
```

| Element | What it does |
|---|---|
| `SET SERVEROUTPUT ON` | Asks the client to show the buffer when each block finishes. Without this command the block works, but **nothing is shown** |
| `SET SERVEROUTPUT ON SIZE UNLIMITED` | The same, with no limit on the buffer size |
| `DBMS_OUTPUT.PUT_LINE(text)` | Adds a line to the buffer |
| `DBMS_OUTPUT.PUT(text)` and `NEW_LINE` | Add text without a line break and the line break, respectively |

In SQL Developer, as well as `SET SERVEROUTPUT ON`, the *View → DBMS Output* panel must be open and the connection enabled with the **+** button.

> [!WARNING]
> `DBMS_OUTPUT` is a **debugging and practice** tool, not a production mechanism: the text only exists while the run lasts, it is shown at the end (not while the block is working), and a script that runs with nobody watching shows it to no one. To keep a record you use `SPOOL` or write to a **log table**.

### 2.5 Compilation errors

A PL/SQL block is **compiled when it is sent** to the server. If there are errors it does not run: Oracle returns an `ORA-06550` with the line and column, followed by the `PLS-` message that explains the cause:

```text
ORA-06550: line 4, column 5:
PLS-00201: identifier 'V_MARK' must be declared
ORA-06550: line 4, column 5:
PL/SQL: Statement ignored
```

| Message | Usual cause |
|---|---|
| `PLS-00103: Encountered the symbol "..." when expecting one of the following` | Syntax error: a forgotten `;`, an unclosed `END IF`, an extra comma |
| `PLS-00201: identifier 'X' must be declared` | Misspelt name or undeclared variable |
| `PLS-00302: component 'X' must be declared` | A column or field that does not exist is used (`r_student.phon`) |
| `PLS-00306: wrong number or types of arguments in call to 'X'` | Call with more, fewer or different parameters from those declared |
| `PLS-00428: an INTO clause is expected in this SELECT statement` | A `SELECT` inside a block without `INTO` |
| `PLS-00363: expression 'X' cannot be used as an assignment target` | Assigning to a constant, to an `IN` parameter or to the index of a `FOR` loop |

---

{{% curiosidad titulo="PL/SQL looks like Ada" %}}
PL/SQL syntax (`BEGIN … END;`, `:=`, `IF … THEN … END IF;`, exceptions) is inspired by the **Ada** language. It appeared at the end of the 1980s, to make it possible to put program logic inside the server and not just isolated statements.
{{% /curiosidad %}}

{{< sesion n="2" h="1" tipo="t" >}}PL/SQL block, variables and types{{< /sesion >}}

## 3. Structure of a PL/SQL Block

### 3.1 The four sections

Every PL/SQL program is built with **blocks**. A block has up to four sections, and only `BEGIN ... END` is mandatory:

```text
DECLARE        -- 1. Declarations (optional): variables, constants, exceptions
    ...
BEGIN          -- 2. Instructions (mandatory): the program itself
    ...
EXCEPTION      -- 3. Error handling (optional)
    ...
END;           -- 4. End of the block
```

{{< sgbd "Oracle 26ai" >}}

```sql
SET SERVEROUTPUT ON
DECLARE
    c_school  CONSTANT VARCHAR2(20) := 'EduGest';      -- constant
    v_today   DATE := SYSDATE;                          -- initialised variable
BEGIN
    DBMS_OUTPUT.PUT_LINE('School:  ' || c_school);
    DBMS_OUTPUT.PUT_LINE('User:    ' || USER);
    DBMS_OUTPUT.PUT_LINE('Date:    ' || TO_CHAR(v_today, 'DD/MM/YYYY'));
END;
/
```

```text
School:  EduGest
User:    EDUGEST
Date:    07/10/2026

PL/SQL procedure successfully completed.
```

The date is your system's. The last line is written by the client, not the block: it confirms that the server has run it without errors.

| Part | What it does |
|---|---|
| `DECLARE` | Reserves a name and type for the data the block will use. If there is nothing to declare, it is omitted |
| `CONSTANT` | The value cannot change after the declaration |
| `:=` | Assignment operator. (Equality is written `=`) |
| `BEGIN ... END;` | The instructions, each ending in `;` |
| `\|\|` | Text concatenation. Converts numbers and dates to text implicitly |
| `USER` | System function: the connected user |

### 3.2 What can be written inside a block

| Instruction | Allowed directly? | Remarks |
|---|---|---|
| `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Yes | Written the same as in SQL |
| `SELECT` | Yes, **with `INTO`** or inside a `FOR` loop | `SELECT` without `INTO` gives `PLS-00428` |
| `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Yes | Transaction control (first part of the unit) works the same |
| `CREATE`, `ALTER`, `DROP` (DDL) | **Not directly** | You have to use dynamic SQL: `EXECUTE IMMEDIATE 'CREATE TABLE ...'` |
| Client commands (`SET`, `SPOOL`, `DEFINE`...) | **No** | They belong to the client, not the server |

### 3.3 Nested blocks and scope

A block can contain other blocks in its executable section or in its exception section. A variable is visible in the block where it is declared and in the blocks it contains; if an inner block declares one with the same name, it **hides** the outer one while it lasts.

```sql
DECLARE
    v_x  NUMBER := 1;                                    -- outer block
BEGIN
    DECLARE
        v_x  NUMBER := 2;                                -- hides the outer one
        v_y  NUMBER := 10;
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Inner: x=' || v_x || ' y=' || v_y);
    END;
    DBMS_OUTPUT.PUT_LINE('Outer: x=' || v_x);
    -- DBMS_OUTPUT.PUT_LINE(v_y);   -- PLS-00201: v_y does not exist outside its block
END;
/
```

```text
Inner: x=2 y=10
Outer: x=1
```

Nested blocks are not only for organising code: they are the tool for **limiting the scope of an exception** (§6.7).

### 3.4 Comments, capitals and naming conventions

PL/SQL is not case-sensitive in code (`begin` is `BEGIN`), but it is in **text literals** (`'EduGest'` and `'EDUGEST'` are different). Comments are single-line (`-- text`) or multi-line (`/* text */`).

A prefix on each name avoids the most common mistake: a variable with the same name as a column. If in `WHERE student_id = student_id` both are the column, the condition is always true. EduGest uses these conventions:

| Element | Prefix | Example |
|---|---|---|
| Local variable | `v_` | `v_average` |
| Constant | `c_` | `c_max_attempts` |
| Parameter | `p_` | `p_student_id` |
| Record | `r_` | `r_student` |
| User-defined exception | `e_` | `e_no_group` |
| User-defined type | `t_` | `t_groups` |

---

## 4. Variables, Constants and Types

### 4.1 Declaration

```text
name  [CONSTANT]  type  [NOT NULL]  [:= initial_value | DEFAULT initial_value];
```

| Type | Used for | Remarks |
|---|---|---|
| `VARCHAR2(n)` | Variable-length text | **The length is mandatory** in variables. In PL/SQL it allows up to 32,767 bytes; in a column, 4000 |
| `NUMBER(p,s)` | Exact numbers | The same as in tables. `NUMBER` without parameters accepts any value |
| `PLS_INTEGER` | Integers (counters, indexes) | Integer arithmetic faster than `NUMBER` |
| `DATE` | Dates with time to the second | `SYSDATE`, `DATE '2027-05-14'` |
| `TIMESTAMP` | Date and time with fractions of a second | `SYSTIMESTAMP` |
| `BOOLEAN` | `TRUE`, `FALSE`, `NULL` | Always existed in PL/SQL; since Oracle 23ai also in SQL (columns and expressions) |

Two rules apply to all of them: a variable without an initial value is `NULL`, and a constant **must** have an initial value.

### 4.2 Assigning values: `:=` and `SELECT ... INTO`

A variable gets a value in two ways: with the `:=` operator or by reading from a query with `INTO`.

```sql
DECLARE
    v_number  student.student_number%TYPE;
    v_name    VARCHAR2(130);
BEGIN
    SELECT student_number, surnames || ', ' || name
    INTO   v_number, v_name
    FROM   student
    WHERE  student_id = 20;

    DBMS_OUTPUT.PUT_LINE(v_number || ' · ' || v_name);
END;
/
```

```text
10450740 · Sala Brotons, Mateo
```

`SELECT ... INTO` requires the query to return **exactly one row**:

| The query returns | Result |
|---|---|
| One row | Correct: the columns are copied to the variables, **in order** |
| No rows | `NO_DATA_FOUND` exception (`ORA-01403`) |
| More than one row | `TOO_MANY_ROWS` exception (`ORA-01422`), and nothing is assigned |

The lab in section 7.6 lets you see it step by step with all three cases.

> [!CAUTION]
> A `SELECT ... INTO` with an aggregate function **without `GROUP BY`** always returns one row, even if there is no data: `SELECT AVG(final_mark) INTO v_average FROM enrolment WHERE student_id = 30;` does not raise `NO_DATA_FOUND`; `v_average` is left `NULL`. It is an important difference between "the query finds nothing" and "the aggregate of nothing".

### 4.3 `%TYPE` and `%ROWTYPE`: inheriting the table's type

Writing `v_number CHAR(8)` works until the day someone widens the column. The `%TYPE` and `%ROWTYPE` attributes make the variable **inherit its type directly from the data dictionary**:

| Attribute | Declares | Example |
|---|---|---|
| `table.column%TYPE` | A variable with the exact type of that column | `v_number student.student_number%TYPE;` |
| `variable%TYPE` | A variable of the same type as another | `v_other v_number%TYPE;` |
| `table%ROWTYPE` | A **record** with one field for each column of the table | `r_mod module%ROWTYPE;` |

```sql
DECLARE
    r_mod  module%ROWTYPE;                              -- one field per column of MODULE
BEGIN
    SELECT * INTO r_mod FROM module WHERE module_id = 2;

    DBMS_OUTPUT.PUT_LINE(r_mod.code || ' ' || r_mod.name ||
                         ' (' || r_mod.programme_code || ', year ' || r_mod.course_year ||
                         ', ' || r_mod.hours || ' h)');
END;
/
```

```text
0484 Bases de datos (DAM, year 1, 160 h)
```

Each field is accessed with `record.column`. Advantages of `%ROWTYPE`: the `SELECT *` does not need a variable per column, and if a column is added to `MODULE` the block still compiles. Its drawback: **it brings all the columns**, even if you only use two.

When you want a record with chosen fields, you define your own type with `RECORD`:

```sql
DECLARE
    TYPE t_summary IS RECORD (
        student_number  student.student_number%TYPE,
        full_name       VARCHAR2(130),
        average         NUMBER(4,2)
    );
    r  t_summary;
BEGIN
    SELECT a.student_number, a.surnames || ', ' || a.name, ROUND(AVG(m.final_mark), 2)
    INTO   r
    FROM   student a
           JOIN enrolment m ON m.student_id = a.student_id
    WHERE  a.student_id = 20
    GROUP  BY a.student_number, a.surnames, a.name;

    DBMS_OUTPUT.PUT_LINE(r.student_number || ' · ' || r.full_name || ' · average ' || r.average);
END;
/
```

```text
10450740 · Sala Brotons, Mateo · average 7.13
```

> [!NOTE]
> Numbers are converted to text with the session's decimal separator (`NLS_NUMERIC_CHARACTERS`). In the practice container it is the full stop, as in the outputs in these notes; with Spanish regional settings you would see `7,13`. To control it, use `TO_CHAR(x, '990D00')`.

### 4.4 Substitution variables versus PL/SQL variables

This is the most common confusion in the unit. Look at this block:

```sql
SET VERIFY ON
DEFINE g_group = 2DAW
BEGIN
    DBMS_OUTPUT.PUT_LINE('Group: &g_group');
END;
/
```

```text
old   2:     DBMS_OUTPUT.PUT_LINE('Group: &g_group');
new   2:     DBMS_OUTPUT.PUT_LINE('Group: 2DAW');
Group: 2DAW
```

The two `old` and `new` lines are written by the **client** (SQLcl, SQL\*Plus, SQL Developer): it has **substituted** `&g_group` with `2DAW` in the text of the block and only then sent it to Oracle. The server has never seen the `&`. A substitution variable is not a variable: it is a **client "find and replace" marker**.

| | Substitution variable (`&name`) | PL/SQL variable (`v_name`) |
|---|---|---|
| **Who resolves it?** | The **client**, before sending the text | The **server**, while running |
| **When?** | Before the block exists | At run time |
| **What is it?** | Text pasted into the code | A typed value, in the block's memory |
| **Declaration** | `DEFINE`, `ACCEPT` or asked for at run time | `DECLARE v_name type;` |
| **Does it change inside a loop?** | **No**: it is already fixed text | Yes |
| **Belongs to** | SQL\*Plus / SQLcl / SQL Developer | PL/SQL |

| Command | Effect |
|---|---|
| `DEFINE name = value` | Creates the substitution variable with that value (without quotes: it is pasted literally) |
| `ACCEPT name PROMPT 'text'` | Asks for the value from the keyboard |
| `&name` | It is substituted. If it is not defined, the client **asks** |
| `&&name` | Like `&`, but it also leaves it defined: it does not ask again |
| `SET VERIFY ON \| OFF` | Shows (or not) the `old` and `new` lines |
| `SET DEFINE OFF` | Turns off substitution: the `&` becomes an ordinary character |

> [!WARNING]
> Since `&variable` is text pasted into the code, **writing `&student_id` in a script that receives data from a person is a code injection route**. It is fine for practicals with a script you run yourself; in an application you always use **bind variables** (`:name`) or procedure parameters. And the other way round: if your data contains an `&` (`'Gómez & Pérez'`), the client will try to substitute it and will ask for a variable; the EduGest data script starts with `SET DEFINE OFF` for that reason.

**Bind variables** are declared in the client with `VARIABLE` and read with `:name`. The server does understand them, receiving them as values:

```sql
VARIABLE v_total NUMBER
BEGIN
    SELECT COUNT(*) INTO :v_total FROM student WHERE group_code = '2DAW';
END;
/
PRINT v_total
```

```text
   V_TOTAL
----------
         5
```

### 4.5 System and session context variables

PL/SQL has no global system variables as such: they are obtained with functions. These are the most useful:

| Expression | Returns |
|---|---|
| `USER` | Connected user (`EDUGEST`) |
| `SYSDATE` | Server date and time (`DATE` type) |
| `SYSTIMESTAMP` | Date and time with fractions of a second and time zone |
| `SYS_CONTEXT('USERENV', 'SESSION_USER')` | Session user |
| `SYS_CONTEXT('USERENV', 'HOST')` | Name of the client machine |
| `SYS_CONTEXT('USERENV', 'IP_ADDRESS')` | Client IP address |
| `SYS_CONTEXT('USERENV', 'DB_NAME')` | Database name |
| `SYS_CONTEXT('USERENV', 'CON_NAME')` | Name of the pluggable database (*PDB*), e.g. `FREEPDB1` |
| `SQLCODE`, `SQLERRM` | Code and message of the last error (only inside a handler, §6.3) |
| `SQL%ROWCOUNT` | Rows affected by the last DML statement |

These functions are what let you record **who** made a change and **from where**: they are used, for example, to record who ran a script.

{{< quiz >}}
- q: "In the block `BEGIN DBMS_OUTPUT.PUT_LINE('Hello'); END;` nothing appears on screen, but there is no error either. What is missing?"
  options: ["A `COMMIT` before the `END`", "`SET SERVEROUTPUT ON` in the client", "Declaring a text variable", "Changing `PUT_LINE` to `PRINT`"]
  answer: 1
  explain: "`DBMS_OUTPUT` writes to a server buffer and it is the client that shows it, only if asked to with `SET SERVEROUTPUT ON`. Without that command the block runs correctly, but nothing is seen."
- q: "A block contains `WHERE group_code = '&g'` and is run in SQLcl. Who substitutes `&g` and when?"
  options: ["Oracle, while running the block", "The client, before sending the block to the server", "The PL/SQL engine, when it reads the variable `g`", "Nobody: it is a PL/SQL variable whose value is `NULL`"]
  answer: 1
  explain: "`&g` is a **substitution** variable: the client (SQLcl, SQL*Plus, SQL Developer) replaces the text before sending anything. The server receives the value already and doesn't know an `&` ever existed. That is why it doesn't change inside a loop in the block."
- q: "What happens with `SELECT name INTO v_name FROM student WHERE student_number LIKE '104507%';` if the pattern matches three students?"
  options: ["The first is assigned and the rest are ignored", "The last one is assigned", "`TOO_MANY_ROWS` is raised and no value is assigned", "`NO_DATA_FOUND` is raised"]
  answer: 2
  explain: "`SELECT ... INTO` requires exactly one row. With several, `TOO_MANY_ROWS` (`ORA-01422`) is raised. To go through several rows you need a `FOR r IN (SELECT ...)` loop."
- q: "What is the advantage of declaring `v_number student.student_number%TYPE` instead of `v_number CHAR(8)`?"
  options: ["The variable is faster", "The variable inherits the column's type and stays correct if the column changes", "It allows null values to be stored", "It makes the variable a constant"]
  answer: 1
  explain: "`%TYPE` looks up the data dictionary: if the column is widened or changed, the code stays consistent without touching it. A length typed by hand goes out of date."
{{< /quiz >}}


---


{{< sesion n="3" h="1" tipo="t" >}}Flow control structures{{< /sesion >}}

## 5. Flow-Control Structures

Criterion RA5.e asks you to use control structures. PL/SQL has the three usual families: **conditional** (`IF`, `CASE`), **iterative** (`LOOP`, `WHILE`, `FOR`) and **jump** (`EXIT`, `CONTINUE`, `GOTO`).

### 5.1 `IF`, `ELSIF` and `ELSE`

```text
IF condition1 THEN
    instructions;
[ELSIF condition2 THEN
    instructions;]
[ELSE
    instructions;]
END IF;
```

It is written `ELSIF` (without the `E` of *else if*) and closed with `END IF;`. The conditions are evaluated **in order** and the first true branch is run.

```sql
DECLARE
    v_mark   enrolment.final_mark%TYPE := 6.5;
    v_text   VARCHAR2(15);
BEGIN
    IF v_mark IS NULL THEN
        v_text := 'NM';
    ELSIF v_mark < 5 THEN
        v_text := 'Fail';
    ELSIF v_mark < 6 THEN
        v_text := 'Pass';
    ELSIF v_mark < 7 THEN
        v_text := 'Good';
    ELSIF v_mark < 9 THEN
        v_text := 'Very good';
    ELSE
        v_text := 'Outstanding';
    END IF;

    DBMS_OUTPUT.PUT_LINE(v_mark || ' -> ' || v_text);
END;
/
```

```text
6.5 -> Good
```

> [!WARNING]
> **A condition with `NULL` is neither true nor false: it is unknown** (*three-valued logic*, Unit 4), and `IF` only runs the `THEN` branch when the condition is **true**. With `v_mark` set to `NULL`, `IF v_mark >= 5 THEN ... ELSE` would run the `ELSE` and mark as failed someone who didn't sit the exam. That is why the first question in the example is `IS NULL`. And you never write `v_mark = NULL`: it is never true.

| `x` | `y` | `x = y` | `x <> y` | `x IS NULL` |
|---|---|---|---|---|
| 5 | 5 | `TRUE` | `FALSE` | `FALSE` |
| 5 | 6 | `FALSE` | `TRUE` | `FALSE` |
| 5 | `NULL` | **`NULL`** | **`NULL`** | `FALSE` |
| `NULL` | `NULL` | **`NULL`** | **`NULL`** | `TRUE` |

### 5.2 `CASE`: statement and expression

`CASE` is the more readable alternative when there are many branches. It comes in two forms, and each in two uses:

| Form | Syntax | Used when |
|---|---|---|
| **Simple** | `CASE variable WHEN value1 THEN ... WHEN value2 THEN ... END` | **One expression is compared with several values** |
| **Searched** | `CASE WHEN condition1 THEN ... WHEN condition2 THEN ... END` | Each branch has **its own condition** |

| Use | Ends in | What it produces |
|---|---|---|
| `CASE` **statement** | `END CASE;` | Runs instructions |
| `CASE` **expression** | `END` | **Returns a value** that is assigned or concatenated |

```sql
DECLARE
    v_shift  student_group.shift%TYPE;
BEGIN
    SELECT shift INTO v_shift FROM student_group WHERE group_code = '2DAW';

    -- Simple CASE as a statement
    CASE v_shift
        WHEN 'M' THEN DBMS_OUTPUT.PUT_LINE('2DAW: morning shift');
        WHEN 'T' THEN DBMS_OUTPUT.PUT_LINE('2DAW: afternoon shift');
        ELSE          DBMS_OUTPUT.PUT_LINE('2DAW: unknown shift');
    END CASE;

    -- Searched CASE as an expression
    DBMS_OUTPUT.PUT_LINE('Start time: ' ||
        CASE WHEN v_shift = 'M' THEN '08:00' ELSE '15:00' END);
END;
/
```

```text
2DAW: afternoon shift
Start time: 15:00
```

> [!CAUTION]
> If no branch of a `CASE` **statement** is met and there is no `ELSE`, Oracle raises `CASE_NOT_FOUND` (`ORA-06592`). The `CASE` **expression** without `ELSE` silently returns `NULL`. Always write the `ELSE`.

### 5.3 Loops

| Loop | When to use it | Syntax |
|---|---|---|
| Basic **`LOOP`** | You do not know how many times; the exit is decided in the middle | `LOOP ... EXIT WHEN cond; ... END LOOP;` |
| **`WHILE`** | The condition is checked **before** each iteration (it may never run) | `WHILE cond LOOP ... END LOOP;` |
| Numeric **`FOR`** | You know how many times | `FOR i IN 1..n LOOP ... END LOOP;` |
| **Query `FOR`** | Going through the rows of a query | `FOR r IN (SELECT ...) LOOP ... END LOOP;` |

An example with each one, on the attempts left for a student who is on their second:

```sql
DECLARE
    v_att   PLS_INTEGER := 2;                      -- current attempt
BEGIN
    -- Basic LOOP: the exit is in the middle
    LOOP
        EXIT WHEN v_att > 4;
        DBMS_OUTPUT.PUT_LINE('Attempt left: ' || v_att);
        v_att := v_att + 1;
    END LOOP;

    -- WHILE: equivalent, with the condition at the start
    v_att := 2;
    WHILE v_att <= 4 LOOP
        DBMS_OUTPUT.PUT_LINE('(while) attempt ' || v_att);
        v_att := v_att + 1;
    END LOOP;
END;
/
```

```text
Attempt left: 2
Attempt left: 3
Attempt left: 4
(while) attempt 2
(while) attempt 3
(while) attempt 4
```

The numeric `FOR` loop declares its counter **itself**; it only exists inside the loop and **cannot be modified**:

```sql
DECLARE
    v_name  module.name%TYPE;
BEGIN
    FOR i IN 1..3 LOOP
        SELECT name INTO v_name FROM module WHERE module_id = i;
        DBMS_OUTPUT.PUT_LINE(i || '. ' || v_name);
    END LOOP;

    FOR i IN REVERSE 1..3 LOOP                       -- countdown
        DBMS_OUTPUT.PUT_LINE('Countdown: ' || i);
    END LOOP;
END;
/
```

```text
1. Sistemas informáticos
2. Bases de datos
3. Programación
Countdown: 3
Countdown: 2
Countdown: 1
```

### 5.4 `EXIT`, `CONTINUE`, labels and `GOTO`

| Instruction | Effect |
|---|---|
| `EXIT;` / `EXIT WHEN cond;` | Leaves the innermost loop |
| `CONTINUE;` / `CONTINUE WHEN cond;` | Jumps to the start of the next iteration |
| `<<label>>` before a loop | Names it; allows `EXIT label;` to leave an outer loop from an inner one |
| `GOTO label;` | Unconditional jump. **Avoid it**: it breaks the linear reading of the code |

```sql
BEGIN
    <<outer_loop>>
    FOR g IN 1..3 LOOP
        FOR a IN 1..3 LOOP
            CONTINUE WHEN a = 2;                     -- skips the a = 2 iteration
            EXIT outer_loop WHEN g = 2;              -- leaves BOTH loops
            DBMS_OUTPUT.PUT_LINE('g=' || g || ' a=' || a);
        END LOOP;
    END LOOP outer_loop;
END;
/
```

```text
g=1 a=1
g=1 a=3
```

### 5.5 Common mistakes with loops

| Mistake | Symptom | Solution |
|---|---|---|
| `LOOP` with no reachable `EXIT` | Infinite loop: the client hangs | Check that the condition variable changes inside the loop |
| Assigning to the `FOR` counter | `PLS-00363: expression 'I' cannot be used as an assignment target` | Copy the value to another variable |
| Using the counter outside the `FOR` | `PLS-00201: identifier 'I' must be declared` | It is local to the loop |
| `SELECT ... INTO` inside a loop over rows | One query per iteration and a possible `NO_DATA_FOUND` | Use a `FOR r IN (SELECT ...)` loop |

{{% details title="Try it yourself: flagging the long modules" %}}
**Task.** Write a block that shows the modules with identifiers 1 to 5 and flags with an asterisk those with more than 150 hours.

**Solution.**

```sql
DECLARE
    r_mod  module%ROWTYPE;
BEGIN
    FOR i IN 1..5 LOOP
        SELECT * INTO r_mod FROM module WHERE module_id = i;
        DBMS_OUTPUT.PUT_LINE(
            CASE WHEN r_mod.hours > 150 THEN '* ' ELSE '  ' END ||
            r_mod.code || ' ' || r_mod.name || ' (' || r_mod.hours || ' h)');
    END LOOP;
END;
/
```

```text
* 0483 Sistemas informáticos (160 h)
* 0484 Bases de datos (160 h)
* 0485 Programación (256 h)
  0487 Entornos de desarrollo (96 h)
  0373 Lenguajes de marcas y sistemas de gestión de información (128 h)
```

The `CASE` is an **expression**: it returns the prefix that is concatenated to the text.
{{% /details %}}

---

{{< sesion n="4" h="1" tipo="t" >}}Exceptions{{< /sesion >}}

## 6. Exceptions

### 6.1 What an exception is

An **exception** is an error that occurs while a block is running. When it happens, the normal flow is **interrupted**: Oracle abandons the remaining instructions in the `BEGIN` section and looks for a **handler** in the `EXCEPTION` section.

```text
BEGIN
    instruction 1;          ← runs
    instruction 2;          ← error! an exception is raised
    instruction 3;          ← does NOT run
EXCEPTION
    WHEN an_exception THEN  ← Oracle looks here, top to bottom, for the first matching WHEN
        handling;
    WHEN OTHERS THEN        ← wildcard: any other exception
        handling;
END;
```

| Situation | Result |
|---|---|
| There is a matching handler | Its code runs and the block **ends normally** (as if nothing had happened, except for what the handler does) |
| There is no handler in this block | The exception **propagates** to the outer block, and so on |
| No block handles it | The error reaches the client: `ORA-xxxxx` |

Criterion RA5.e asks you to use exceptions. There are three kinds:

| Kind | Who raises it | Example |
|---|---|---|
| **Predefined** | Oracle, with a name already assigned | `NO_DATA_FOUND`, `ZERO_DIVIDE` |
| **Unnamed Oracle error** | Oracle, with an `ORA-` code but no name in the language | `ORA-02292` (deleting a parent with children) |
| **User-defined** | The programmer, with `RAISE` or `RAISE_APPLICATION_ERROR` | "The student has no group" |

### 6.2 Predefined exceptions

| Exception | Code | Raised when… |
|---|---|---|
| `NO_DATA_FOUND` | `ORA-01403` | A `SELECT ... INTO` returns no rows |
| `TOO_MANY_ROWS` | `ORA-01422` | A `SELECT ... INTO` returns more than one row |
| `DUP_VAL_ON_INDEX` | `ORA-00001` | A primary key or `UNIQUE` constraint is violated |
| `ZERO_DIVIDE` | `ORA-01476` | Division by zero |
| `INVALID_NUMBER` | `ORA-01722` | Impossible text-to-number conversion inside an SQL statement |
| `VALUE_ERROR` | `ORA-06502` | Conversion or size error in a PL/SQL assignment (`VARCHAR2(3) := 'Sala'`) |
| `CASE_NOT_FOUND` | `ORA-06592` | No branch of a `CASE` without `ELSE` |
| `OTHERS` | any | Wildcard: catches everything not handled before |

A block that calculates the hours of absence per student in a group. Group 2ASIR exists, but **has no students**:

```sql
DECLARE
    v_students  PLS_INTEGER;
    v_hours     PLS_INTEGER;
    v_average   NUMBER;
BEGIN
    SELECT COUNT(*) INTO v_students FROM student WHERE group_code = '2ASIR';

    SELECT NVL(SUM(f.hours), 0)
    INTO   v_hours
    FROM   absence f
           JOIN enrolment m ON m.enrolment_id = f.enrolment_id
           JOIN student a   ON a.student_id   = m.student_id
    WHERE  a.group_code = '2ASIR';

    v_average := v_hours / v_students;                          -- 0 / 0 → ZERO_DIVIDE
    DBMS_OUTPUT.PUT_LINE('Hours of absence per student: ' || v_average);
EXCEPTION
    WHEN ZERO_DIVIDE THEN
        DBMS_OUTPUT.PUT_LINE('2ASIR has no students: the average cannot be calculated');
END;
/
```

```text
2ASIR has no students: the average cannot be calculated
```

And an `INSERT` that violates the primary key of `PROGRAMME`:

```sql
BEGIN
    INSERT INTO programme (programme_code, name, programme_level, total_hours)
    VALUES ('DAW', 'Desarrollo de Aplicaciones Web', 'SUPERIOR', 2000);
EXCEPTION
    WHEN DUP_VAL_ON_INDEX THEN
        DBMS_OUTPUT.PUT_LINE('The DAW programme already exists');
END;
/
```

```text
The DAW programme already exists
```

The `NO_DATA_FOUND` and `TOO_MANY_ROWS` case is shown step by step in the lab in section 7.6.

### 6.3 `OTHERS`, `SQLCODE` and `SQLERRM`

Inside a handler, two functions describe the error being handled:

| Function | Returns |
|---|---|
| `SQLCODE` | Error number. Negative for `ORA-` errors (`-1476`); `+100` for `NO_DATA_FOUND`; the one given to `RAISE_APPLICATION_ERROR` (`-20010`) |
| `SQLERRM` | Full text with the prefix: `ORA-01476: divisor is equal to zero` |

```sql
DECLARE
    v_zero  NUMBER := 0;
BEGIN
    DBMS_OUTPUT.PUT_LINE(10 / v_zero);
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('SQLCODE = ' || SQLCODE);
        DBMS_OUTPUT.PUT_LINE('SQLERRM = ' || SQLERRM);
END;
/
```

```text
SQLCODE = -1476
SQLERRM = ORA-01476: divisor is equal to zero
```

> [!CAUTION]
> **`WHEN OTHERS THEN NULL;` is the worst code you can write in PL/SQL.** It swallows any error, even an unexpected one, and leaves the database in an uncertain state without a trace. An `OTHERS` handler is only acceptable if it **logs** the error and **re-raises** it with `RAISE;`:
>
> ```sql
> EXCEPTION
>     WHEN OTHERS THEN
>         DBMS_OUTPUT.PUT_LINE('Error ' || SQLCODE || ': ' || SQLERRM);   -- or, better, to a log table
>         RAISE;                                                          -- the SAME error goes on its way
> ```

`SQLERRM` is limited to 512 bytes and does not include *where* the error happened. For debugging, `DBMS_UTILITY.FORMAT_ERROR_STACK` returns the full stack and `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` gives the line numbers of each subprogram it went through.

### 6.4 User-defined exceptions

When the "anomaly" is a business one and not a DBMS one, you declare your own exception in the `DECLARE` section, raise it with `RAISE` and handle it like the others:

```sql
DECLARE
    e_no_marks   EXCEPTION;                     -- 1. declared
    v_marks      PLS_INTEGER;
BEGIN
    SELECT COUNT(final_mark) INTO v_marks FROM enrolment WHERE student_id = 30;

    IF v_marks = 0 THEN
        RAISE e_no_marks;                       -- 2. raised
    END IF;
    DBMS_OUTPUT.PUT_LINE('Student 30 has ' || v_marks || ' marks');
EXCEPTION
    WHEN e_no_marks THEN                        -- 3. handled
        DBMS_OUTPUT.PUT_LINE('Student 30 has no marks at all');
END;
/
```

```text
Student 30 has no marks at all
```

An exception declared this way only exists inside its block. If it is not handled, when it reaches the client it is shown as `ORA-06510: PL/SQL: unhandled user-defined exception`, a message that helps nobody: that is why, for errors that must reach the application, `RAISE_APPLICATION_ERROR` is preferred (§6.6).

### 6.5 `PRAGMA EXCEPTION_INIT`: giving an Oracle error a name

Many `ORA-` errors have no predefined name. `PRAGMA EXCEPTION_INIT` associates a name of your own with a code, so it can be handled in a `WHEN`. A typical EduGest case: deleting a teacher who still teaches modules (`ORA-02292`, foreign key without `ON DELETE`):

```sql
DECLARE
    e_has_children  EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_has_children, -2292);       -- ORA-02292: child record found
BEGIN
    DELETE FROM teacher WHERE teacher_id = 105;
    DBMS_OUTPUT.PUT_LINE('Teacher deleted');
EXCEPTION
    WHEN e_has_children THEN
        DBMS_OUTPUT.PUT_LINE('Teacher 105 cannot be deleted: they teach modules (TEACHES table)');
END;
/
```

```text
Teacher 105 cannot be deleted: they teach modules (TEACHES table)
```

The second argument is the code **with a negative sign** (`-2292`, not `2292`). Other codes often associated:

| Code | Meaning | Usual name |
|---|---|---|
| `-2291` | `ORA-02291`: *parent key not found* (the foreign key points to a row that does not exist) | `e_parent_missing` |
| `-2292` | `ORA-02292`: *child record found* (a parent with children is deleted) | `e_has_children` |
| `-1400` | `ORA-01400`: `NULL` cannot be inserted into a `NOT NULL` column | `e_null_not_allowed` |
| `-2290` | `ORA-02290`: a `CHECK` constraint is violated | `e_check` |
| `-54` | `ORA-00054`: resource busy (`FOR UPDATE NOWAIT`, first part of the unit) | `e_busy` |

### 6.6 `RAISE_APPLICATION_ERROR`: business errors for the client

`RAISE_APPLICATION_ERROR(code, message)` stops the block and returns to the caller an error with the **code** and **message** you decide. It is the standard way of telling an application that a business rule has been broken.

```sql
BEGIN
    RAISE_APPLICATION_ERROR(-20010, 'Module 12 does not belong to the student''s programme');
END;
/
```

```text
ORA-20010: Module 12 does not belong to the student's programme
ORA-06512: at line 2
```

| Rule | Detail |
|---|---|
| Code | Between **-20000 and -20999**: the range Oracle reserves for applications |
| Message | Up to 2048 bytes; it must say **what** has failed and with **what data** |
| Effect | The exception propagates; if nobody handles it, the statement that called the code is undone |

> [!TIP]
> Reserve a **catalogue of codes** for the project and document it, just like a table of HTTP errors. That way the application can react to the code (`-20013` → "you are already enrolled") instead of parsing the text. EduGest uses:
>
> | Code | Meaning | Where |
> |---|---|---|
> | `-20010` | The module is not from the student's programme (R2) | `pr_enrol` |
> | `-20011` | Attempts used up (maximum 4) | `pr_enrol` |
> | `-20012` | Non-existent student or module, or student without a group | `pr_enrol` |
> | `-20013` | Student already enrolled in the module that year | `pr_enrol` |
> | `-20020` | The head does not belong to the department (R1) | `trg_department_head` |
> | `-20021` | A head of department changes department (R1) | `trg_teacher_dept_change` |
> | `-20022` | Absence before the enrolment date (R3) | `trg_absence_date` |
> | `-20030` | A teacher exceeds 20 hours a week (R4) | `trg_teaches_max_hours` |
> | `-20040` | A group exceeds 30 students (R5) | `trg_group_max_students` |

### 6.7 Nested blocks: limiting the scope of an error

A `SELECT ... INTO` that finds no data in the middle of a loop aborts **the whole** loop. If what you want is to handle the case and **carry on with the next row**, the solution is to wrap the risky part in its own block:

```sql
DECLARE
    TYPE t_ids IS TABLE OF PLS_INTEGER;
    v_ids     t_ids := t_ids(20, 999, 30);
    v_name    VARCHAR2(130);
BEGIN
    FOR i IN 1..v_ids.COUNT LOOP
        BEGIN                                              -- inner block, one per iteration
            SELECT surnames || ', ' || name
            INTO   v_name
            FROM   student
            WHERE  student_id = v_ids(i);
            DBMS_OUTPUT.PUT_LINE(v_ids(i) || ': ' || v_name);
        EXCEPTION
            WHEN NO_DATA_FOUND THEN
                DBMS_OUTPUT.PUT_LINE(v_ids(i) || ': does not exist');
        END;
    END LOOP;
END;
/
```

```text
20: Sala Brotons, Mateo
999: does not exist
30: Iborra Valero, Zoe
```

Two peculiarities that surprise people:

1. **An exception in the `DECLARE` section is not handled by the same block's handler**, but by the outer block's. With `v_short VARCHAR2(3) := 'Sala';` the block fails with `ORA-06502` even though it has a `WHEN VALUE_ERROR`: it had not started running yet.
2. **An exception inside a handler** is not handled by the same block either: it goes up to the outer one.

### 6.8 Exceptions and transactions

An error does **not** roll back the transaction. What happens depends on whether it is handled or not:

| Situation | What happens to the changes |
|---|---|
| The exception **is not handled** and reaches the client | Oracle undoes the changes of **the call that failed** (statement-level atomicity, first part of the unit). What was done earlier in the transaction remains, uncommitted |
| The exception **is handled** and the block ends | **Nothing is undone.** What the block had done before the error stays done |
| Only part needs undoing | `SAVEPOINT` at the start and `ROLLBACK TO SAVEPOINT` in the handler |

```sql
BEGIN
    SAVEPOINT before_delete;
    DELETE FROM absence WHERE enrolment_id = 10060;
    DELETE FROM teacher WHERE teacher_id = 105;            -- ORA-02292
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK TO before_delete;                          -- also undoes the first DELETE
        RAISE;
END;
/
```

> [!IMPORTANT]
> Don't rely on implicit behaviour. A block that makes several modifications and handles its own errors must decide **explicitly** what is kept and what is undone, and whoever calls it must know.

### 6.9 Full example: validated enrolment in a block

This block implements rule R2 of the constraint catalogue (Unit 2) and the attempt rules. It validates the student, the module and the academic year (given with `DEFINE`) and, if everything is correct, inserts the enrolment, calculating the attempt. It brings together everything seen so far: variables, `SELECT INTO`, nested blocks, exceptions and `RAISE_APPLICATION_ERROR`.

{{< sgbd "Oracle 26ai" >}}

```sql
DEFINE student_id = 1
DEFINE module_id  = 2
DEFINE year       = 2026-27

DECLARE
    v_student_id         student.student_id%TYPE        := &student_id;
    v_module_id          module.module_id%TYPE          := &module_id;
    v_year               enrolment.academic_year%TYPE   := '&year';
    c_max_attempts       CONSTANT PLS_INTEGER := 4;
    v_student_prog       student_group.programme_code%TYPE;
    v_module_prog        module.programme_code%TYPE;
    v_already_enrolled   PLS_INTEGER;
    v_attempt            PLS_INTEGER;
BEGIN
    -- 1. The student exists and has a group (otherwise the JOIN returns no rows)
    BEGIN
        SELECT g.programme_code
        INTO   v_student_prog
        FROM   student a
               JOIN student_group g ON g.group_code = a.group_code
        WHERE  a.student_id = v_student_id;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE_APPLICATION_ERROR(-20012, 'Student ' || v_student_id || ' does not exist or has no group assigned');
    END;

    -- 2. The module exists
    BEGIN
        SELECT programme_code INTO v_module_prog FROM module WHERE module_id = v_module_id;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE_APPLICATION_ERROR(-20012, 'Module ' || v_module_id || ' does not exist');
    END;

    -- 3. R2: the module belongs to the programme of the student's group
    IF v_module_prog <> v_student_prog THEN
        RAISE_APPLICATION_ERROR(-20010, 'Module ' || v_module_id || ' (' || v_module_prog || ') is not from the programme of student ' || v_student_id || ' (' || v_student_prog || ')');
    END IF;

    -- 4. They are not already enrolled in that academic year
    SELECT COUNT(*)
    INTO   v_already_enrolled
    FROM   enrolment
    WHERE  student_id = v_student_id AND module_id = v_module_id AND academic_year = v_year;

    IF v_already_enrolled > 0 THEN
        RAISE_APPLICATION_ERROR(-20013, 'Student ' || v_student_id || ' is already enrolled in module ' || v_module_id || ' in ' || v_year);
    END IF;

    -- 5. Attempt: one more than the last enrolment in the module (maximum 4)
    SELECT NVL(MAX(attempt), 0) + 1
    INTO   v_attempt
    FROM   enrolment
    WHERE  student_id = v_student_id AND module_id = v_module_id;

    IF v_attempt > c_max_attempts THEN
        RAISE_APPLICATION_ERROR(-20011, 'Student ' || v_student_id || ' has used up the ' || c_max_attempts || ' attempts for module ' || v_module_id);
    END IF;

    -- 6. All correct: insert. No COMMIT: the caller decides
    INSERT INTO enrolment (student_id, module_id, academic_year, attempt)
    VALUES (v_student_id, v_module_id, v_year, v_attempt);
END;
/
```

Design decisions worth understanding:

| Decision | Reason |
|---|---|
| The first two `SELECT INTO`s go in **nested blocks** | They turn `NO_DATA_FOUND` into a business error with its own code and message (`-20012`), instead of letting an incomprehensible `ORA-01403` through |
| The attempt is calculated as `MAX(attempt) + 1` over **all** the student's enrolments in that module | If they have never enrolled, `MAX` returns `NULL`, `NVL(..., 0)` turns it into 0 and the attempt is 1 |
| `RAISE_APPLICATION_ERROR` for each rule | A different code per rule: the application can react without parsing the text |
|| **No `COMMIT`** | The enrolment is part of a larger transaction (enrolling the student for the whole year, first part of the unit); the caller decides |
|| The academic year **is not validated** in the block | The table's `CK_ENROLMENT_YEAR` constraint does that. Duplicating the validation would create two rules to maintain |

**Tests.** With student 1 (group 1DAM, programme DAM), who already took module 2 in 2025-26 and failed it (mark 4.75):

```sql
DEFINE student_id = 1
DEFINE module_id  = 2
DEFINE year       = 2026-27
-- and run the block again

SELECT enrolment_id, module_id, academic_year, attempt
FROM   enrolment
WHERE  student_id = 1 AND academic_year = '2026-27';
```

| ENROLMENT_ID | MODULE_ID | ACADEMIC_YEAR | ATTEMPT |
|---|---|---|---|
| 20001 | 2 | 2026-27 | 2 |

*1 row* (the identifier depends on the inserts made earlier in the table)

The enrolment has been created as a **second attempt**. Now, the errors:

```sql
DEFINE student_id = 1
DEFINE module_id  = 2
DEFINE year       = 2026-27   -- repeated
-- and run the block again
```

```text
ORA-20013: Student 1 is already enrolled in module 2 in 2026-27
ORA-06512: at line 43
```

```sql
DEFINE student_id = 1
DEFINE module_id  = 12
DEFINE year       = 2026-27   -- module 12 is from DAW; student 1 is from DAM
-- and run the block again
```

```text
ORA-20010: Module 12 (DAW) is not from the programme of student 1 (DAM)
ORA-06512: at line 33
```

The `ORA-06512` line numbers count from the `DECLARE` line and take you to the exact `RAISE_APPLICATION_ERROR`. The full battery of eight tests is in [practical 5.8 (Spanish)](https://lorenalresusta.github.io/GBD/tema5-modificacion/guiones-practicas/#práctica-58--matrícula-con-excepciones). When you finish, `ROLLBACK;` returns the table to its original state.

> [!TIP]
> A validating block always has the same structure: **check → reject with a clear error → act**. The checks go first, from cheapest to most expensive; the `INSERT` goes last, when it can no longer fail because of a business rule.


---

{{< sesion n="6" h="1" tipo="t" >}}Maintenance scripts: structure, idempotence and testing{{< /sesion >}}

## 7. Maintenance scripts

Criterion RA5.e asks you to **design statement scripts to carry out complex tasks**. A maintenance script is a `.sql` file that a person runs on a real server: it must be possible to **read, review, repeat and audit** it.

### 7.1 Structure of a professional script

```sql
-- =====================================================================
-- Script   : justify_strike_absences.sql
-- Author   : Lorena L. Resusta
-- Date     : 2027-05-10
-- Env      : FREEPDB1 · EDUGEST schema
-- Goal     : Justify the absences of 12/03/2026 (transport strike)
-- Rollback : ROLLBACK before the final COMMIT; afterwards, restore from
--            BAK_ABSENCE_20270510 with the undo_strike_absences.sql script
-- Expected rows: 1 (according to the pre-check of 09/05/2027)
-- =====================================================================

WHENEVER SQLERROR EXIT SQL.SQLCODE ROLLBACK   -- any error aborts and rolls back
SET ECHO ON FEEDBACK ON TIMING ON
SPOOL justify_strike_absences.log

-- 0. Where am I? (stays in the trace)
SELECT sys_context('USERENV','DB_NAME') AS db, user AS schema_name, SYSDATE FROM dual;

-- 1. Backup of the affected rows  (DDL: BEFORE the transaction)
CREATE TABLE bak_absence_20270510 AS
SELECT * FROM absence WHERE absence_date = DATE '2026-03-12';

-- 2. Pre-check: the rows about to be modified
SELECT absence_id, enrolment_id, absence_date, hours, justified
FROM   absence
WHERE  absence_date = DATE '2026-03-12' AND justified = 'N';

-- 3. Transaction
SAVEPOINT before_justifying;

UPDATE absence
SET    justified = 'S'
WHERE  absence_date = DATE '2026-03-12'
AND    justified = 'N';

-- 4. Post-check: none should be left unjustified
SELECT COUNT(*) AS pending
FROM   absence
WHERE  absence_date = DATE '2026-03-12' AND justified = 'N';   -- must be 0

-- 5. Log what was done
INSERT INTO maintenance_log (script, row_count, notes)
VALUES ('justify_strike_absences.sql', SQL%ROWCOUNT,
        'Transport strike of 12/03/2026');

-- 6. Commit
COMMIT;

SPOOL OFF
```

| Element | What it is for |
|---|---|
| Header with author, date, environment and goal | So that whoever reads it in 2029 knows what it does and who is responsible |
| `WHENEVER SQLERROR EXIT ... ROLLBACK` | So that an error **stops** the script and leaves nothing half done |
| `SPOOL` | Keeps a trace of everything run and its results: it is the evidence of the intervention |
| Prior copy with CTAS | Being able to go back after the `COMMIT` |
| Pre-check `SELECT` | Verifying the rows before touching them |
| `SAVEPOINT` | Being able to go back one step without losing the rest |
| Post-check `SELECT` | Confirming that the result is the expected one |
| Logging in an audit table | Knowing what was run, when and with what result |
| `COMMIT` **at the end and only once** | So that the whole script is a single unit of work |

```sql
-- Audit table for the maintenance scripts
CREATE TABLE maintenance_log (
    log_id         NUMBER(8) GENERATED BY DEFAULT ON NULL AS IDENTITY
                   CONSTRAINT pk_maintenance_log PRIMARY KEY,
    script         VARCHAR2(80) CONSTRAINT nn_log_script NOT NULL,
    executed_at    TIMESTAMP DEFAULT SYSTIMESTAMP CONSTRAINT nn_log_date NOT NULL,
    db_user        VARCHAR2(30)  DEFAULT USER CONSTRAINT nn_log_user NOT NULL,
    row_count      NUMBER(8),
    notes          VARCHAR2(400)
);
```

> [!WARNING]
> The `CREATE TABLE` in step 1 is **DDL**: it carries an implicit `COMMIT`. That is why it goes **before** the transaction and never in the middle. If you placed it between the `UPDATE` and the `COMMIT`, you would commit the `UPDATE` by accident and `WHENEVER SQLERROR ... ROLLBACK` could no longer undo it.

### 7.2 Idempotence

A script is **idempotent** if running it twice produces the same result as running it once. It is an extremely valuable property: it lets you relaunch an interrupted process without fear.

| How to achieve it | Example |
|---|---|
| A condition that no longer holds after the first pass | `WHERE justified = 'N'`: the second time it affects 0 rows |
| `MERGE` instead of `INSERT` | Updates what is already there and adds what is missing (first part of the unit, §5.4) |
| `INSERT … WHERE NOT EXISTS` | Does not duplicate rows already inserted |
| A primary key that prevents the duplicate | `MARK_HISTORY` fails with `ORA-00001` on the second archiving |
| A guard check at the start | If 2026-27 enrolments already exist, the script stops |

```sql
-- Guard: stop the script if it has already been run
DECLARE
    v_n NUMBER;
BEGIN
    SELECT COUNT(*) INTO v_n FROM enrolment WHERE academic_year = '2026-27';
    IF v_n > 0 THEN
        RAISE_APPLICATION_ERROR(-20100, v_n || ' enrolments for 2026-27 already exist');
    END IF;
END;
/
```

### 7.3 How to test a script before running it in production

- [ ] It is run in a **test environment** with a recent copy of the real data.
- [ ] The number of rows affected by **each** statement is noted and compared with what was expected.
- [ ] It is run **twice** to check idempotence.
- [ ] An error is forced halfway (by renaming a table, for example) and you verify that **no change is left** applied.
- [ ] You check that the rollback script exists and works.
- [ ] You check that there is no DDL inside the transaction.
- [ ] It is run in production with `SPOOL` active, and the `.log` is archived with the script.


---


## 8. Common errors

| Symptom | Cause | Fix |
|---|---|---|
| The block "works" but shows nothing | `SET SERVEROUTPUT ON` is missing or the output panel is closed | Turn it on in every session (§2.4) |
| SQLcl keeps waiting after you type the block | The final `/` is missing | Type it on a line of its own (§2.3) |
| `PLS-00103: Encountered the symbol ...` | Forgotten `;`, unclosed `END IF` or `END LOOP`, extra comma | Check the line it reports and the one before (§2.5) |
| `ORA-01403: no data found` | `SELECT ... INTO` with no rows | Handle `NO_DATA_FOUND` or use an aggregate (§6.2) |
| `ORA-01422: exact fetch returns more than requested number of rows` | `SELECT ... INTO` with several rows | Narrow the `WHERE` or go through the rows with a `FOR` loop |
| The condition `WHERE student_id = student_id` returns every row | Parameter or variable with the same name as the column | `p_` and `v_` prefixes (§3.4) |
| An `IF x > 5 ... ELSE` marks as failed someone with no mark | The comparison with `NULL` is unknown and falls into the `ELSE` | Ask `IS NULL` first (§5.1) |
| `ORA-06510: unhandled user-defined exception` | `RAISE` of your own exception with no handler | Handle it or use `RAISE_APPLICATION_ERROR` |
| `WHEN OTHERS THEN NULL` and data that doesn't add up | An error has been silently swallowed | Log and re-raise with `RAISE;` (§6.3) |
| The block's changes don't appear in another session | The `COMMIT` is missing (which, by design, the block doesn't do) | Commit at the end of the script |

---

## 9. Good practices

- **Use `%TYPE` and `%ROWTYPE`** instead of repeating column types.
- **Prefixes in names** (`v_`, `p_`, `c_`, `r_`, `e_`) so as not to confuse variables, parameters and columns.
- **Always write the `ELSE`** of a `CASE` and the `IS NULL` branch of conditions that handle data that may be missing.
- **Handle only the errors you know how to handle.** No `WHEN OTHERS THEN NULL`: log and re-raise with `RAISE;`.
- **Define a catalogue of your own errors** (`-20010`...), with one code per rule and a message saying which data failed.
- **Versioned scripts, with a header, `SPOOL`, checks and idempotence.** No manual changes in the grid for tasks that are repeated.
- **A script commits only once, at the end,** and only if the checks have passed.
- **Log what you do** in an audit table: date, user, script and affected rows.
- **If you need to undo part of the work, use `SAVEPOINT`** explicitly; don't rely on what happens implicitly.
- **Flag Oracle-specific features in the documentation** if the code has to be ported to another DBMS.

---

{{< tarjetas titulo="Review the terms of Unit 5" >}}
- t: "Anonymous block"
  d: "Unnamed PL/SQL code: DECLARE, BEGIN, EXCEPTION, END."
- t: "Exception"
  d: "Error handled in the EXCEPTION section."
{{< /tarjetas >}}

## 10. Summary

| Concept | Key idea | Essential syntax |
|---|---|---|
| Running scripts | Client commands (`SET`, `SPOOL`, `@`) are not understood by the server; PL/SQL blocks end with `;` and `/` | `@file.sql`, `SET SERVEROUTPUT ON` |
| Block | `DECLARE` (optional), `BEGIN` ... `EXCEPTION` (optional) ... `END;` | `DECLARE ... BEGIN ... END;` |
| Variables | Typed, can inherit from the table with `%TYPE` and `%ROWTYPE`. Different from **substitution** variables (`&`), which the client resolves | `v_x table.col%TYPE;`, `SELECT ... INTO` |
| Flow control | `IF`/`ELSIF`, `CASE`, `LOOP`/`WHILE`/`FOR`; beware of `NULL` | `IF ... THEN ... END IF;` |
| Exceptions | Predefined, user-defined, `PRAGMA EXCEPTION_INIT`; `RAISE_APPLICATION_ERROR` between -20000 and -20999 | `EXCEPTION WHEN ... THEN` |
| Maintenance scripts | Header, prior copy, checks, `SAVEPOINT`, single `COMMIT`, `SPOOL` and idempotence | `WHENEVER SQLERROR EXIT ROLLBACK`, `SPOOL` |

Ideas worth remembering:

1. **An `&` is resolved by the client; a `v_` is resolved by the server.**
2. **The most dangerous exception is the one silently swallowed.**
3. **A well-made script can be run twice without breaking anything.**
4. **It is tested first in a test environment, with a prior copy and with `SPOOL` active.**

---

## 11. Self-assessment

{{< quiz >}}
- q: "What does `SELECT AVG(final_mark) INTO v_average FROM enrolment WHERE student_id = 30;` do if student 30 has no enrolments?"
  options: ["Raises `NO_DATA_FOUND`", "Raises `TOO_MANY_ROWS`", "Assigns `NULL` to `v_average`, without error", "Assigns 0 to `v_average`"]
  answer: 2
  explain: "An aggregate without `GROUP BY` always returns exactly one row, even when there is no input data. The `AVG` of no values is `NULL`: there is no exception, and `v_average` is left `NULL`."
- q: "In a script, `&group` is written inside a PL/SQL block. Who replaces the value?"
  options: ["The Oracle server, when compiling the block", "The client (SQLcl, SQL*Plus, SQL Developer), before sending the text to the server", "The block, on each iteration of a loop", "The database, when committing the transaction"]
  answer: 1
  explain: "A substitution variable is text that the client pastes into the code before sending it. The server receives the value already and doesn't know an `&` ever existed."
- q: "A block runs `SELECT name INTO v_name FROM student WHERE student_id = 999;` and the student doesn't exist. What happens?"
  options: ["`v_name` is left `NULL` without error", "`NO_DATA_FOUND` (`ORA-01403`) is raised", "`TOO_MANY_ROWS` (`ORA-01422`) is raised", "The block doesn't compile"]
  answer: 1
  explain: "`SELECT ... INTO` requires exactly one row. With no rows `NO_DATA_FOUND` is raised; with several, `TOO_MANY_ROWS`."
- q: "A `WHEN OTHERS THEN NULL;` handler after an `UPDATE` that fails. What is the problem?"
  options: ["It doesn't compile", "It silently swallows the error: the script carries on as if everything had gone well", "It automatically rolls back the transaction", "It turns the error into a warning"]
  answer: 1
  explain: "The most dangerous exception is the one that is swallowed. If you don't know how to handle the error, log it and re-raise it with `RAISE;`."
- q: "What does it mean for a maintenance script to be idempotent?"
  options: ["That it runs faster the second time", "That running it twice leaves the database the same as running it once", "That it doesn't need `COMMIT`", "That only one user can run it"]
  answer: 1
  explain: "Idempotence lets you relaunch an interrupted script without duplicating or corrupting data (for example, with `MERGE` or with prior checks)."
- q: "A `CREATE TABLE` appears in the middle of a transactional script. What is the consequence?"
  options: ["None: the DDL is undone with `ROLLBACK`", "It implicitly commits the current transaction, and what came before can no longer be undone", "It locks all the tables", "It only works inside an anonymous block"]
  answer: 1
  explain: "Every DDL statement carries an implicit `COMMIT`. Copies and structure changes are made before opening the transaction."
{{< /quiz >}}

## References

- [Oracle AI Database 26ai: Database PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/lnpls/) — blocks, variables, flow control, exceptions and triggers (including compound triggers and the mutating table restriction).
- [Oracle AI Database 26ai: SQL*Plus User's Guide and Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqpug/) — substitution variables, `SET SERVEROUTPUT`, `SPOOL` and running scripts.
- [Oracle SQLcl: documentation](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/) and [Oracle SQL Developer](https://docs.oracle.com/en/database/oracle/sql-developer/).
- [Oracle AI Database 26ai: Database Error Messages](https://docs.oracle.com/en/error-help/db/) — `ORA-01403`, `ORA-02292`, `ORA-06510`...
- [Royal Decree 1629/2009, of 30 October (Spanish)](https://www.boe.es/eli/es/rd/2009/10/30/1629) — minimum teaching content for module 0372 Database Management (RA5.e).
