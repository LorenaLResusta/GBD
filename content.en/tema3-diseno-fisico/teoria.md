---
title: "Theory"
weight: 10
bookToc: true
---

# Unit 3 · Data definition (DDL)

## Unit summary

Until now we have **designed**. In this unit we **implement**: we turn the relational schema into real tables inside a DBMS. To do so we use the DDL sublanguage of SQL:

- **DDL** (*Data Definition Language*): creates, modifies and drops the structure (tables, constraints, indexes, sequences).

All the examples use **Oracle AI Database 26ai Free**. When a feature is specific to Oracle or to a particular version, it is pointed out.

{{< ra "RA3" >}}

### Schedule

The unit takes **29 classroom hours** (13 of theory and 16 of practice).

{{< sesiones unidad="T3" horas="29" >}}
items:
  - {h: 3, tipo: T, t: "SQL and Oracle. How information is stored", ref: "§1 and §2"}
  - {h: 3, tipo: T, t: "Oracle data types", ref: "§3 · NUMBER(p, s) calculator"}
  - {h: 2, tipo: T, t: "CREATE TABLE and integrity constraints", ref: "§4 and §5 · CREATE TABLE builder"}
  - {h: 4, tipo: P, t: "First tables and constraints in Oracle", ref: "Practical 3.1"}
  - {h: 2, tipo: P, t: "From the Chen diagram to DDL", ref: "Practical 3.2"}
  - {h: 1, tipo: T, t: "Modifying and dropping the structure (ALTER, DROP)", ref: "§6"}
  - {h: 1, tipo: P, t: "Evolving the schema with ALTER", ref: "Practical 3.5"}
  - {h: 2, tipo: T, t: "Sequences, identity and indexes", ref: "§7 and §8"}
  - {h: 1, tipo: P, t: "Indexes and sequences in EduGest", ref: "Practical 3.6"}
  - {h: 2, tipo: T, t: "Data dictionary and graphical tools", ref: "§9 and §10"}
  - {h: 4, tipo: P, t: "Library: complete script and test battery", ref: "Practical 3.3"}
  - {h: 4, tipo: P, t: "Implementing EduGest", ref: "EduGest-3 project"}
autonomo:
  - "Practical 3.4 (six cases to implement)"
  - "Practical 3.7 (debugging a faulty script)"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}

> [!IMPORTANT]
> In this unit you move from paper to the DBMS. **Run every statement** as you read: a `CREATE TABLE` you have not tried is just a hypothesis. The interactive widgets simulate Oracle's behaviour for teaching purposes, but they **do not replace** a real DBMS.

### Learning objectives

When you finish this unit you will be able to:

- Explain how Oracle stores information (blocks, segments, *tablespaces*).
- Choose the right data type for each column.
- Create tables with all the constraints of the logical design: primary, foreign and alternate keys, `NOT NULL` and `CHECK`.
- Modify and drop objects safely.
- Create sequences, identity columns and indexes.
- Query the data dictionary to check what you have created.
- Use wizards and graphical tools without depending on them.

---


{{% curiosidad titulo="Where does the name \"Oracle\" come from?" %}}
Before they had a database company, Larry Ellison, Bob Miner and Ed Oates worked on a project for the CIA code-named **Oracle**. When they founded their own company in 1977 (then Software Development Laboratories) they reused the name for the product.
{{% /curiosidad %}}

{{< sesion n="1" h="3" tipo="t" >}}SQL and Oracle. How information is stored{{< /sesion >}}

## 1. SQL and Oracle

### 1.1 SQL sublanguages

| Sublanguage | Statements | What for | Unit |
|---|---|---|---|
| **DDL** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `COMMENT` | Defining the structure | Unit 3 |
| **DML** | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Querying and modifying data | Units 4 and 5 |
| **TCL** | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Controlling transactions | Unit 5 |

> [!WARNING]
> In Oracle, **every DDL statement runs an implicit `COMMIT`** before and after it executes. If you had pending data changes and you run a `CREATE TABLE`, those changes are committed and you can no longer undo them with `ROLLBACK`.

### 1.2 Standard SQL versus dialects

SQL is the ISO/IEC 9075 standard, but each DBMS implements part of it and adds **extensions**. That is why a MySQL script does not usually work in Oracle without changes:

{{< tabs >}}
{{% tab "Oracle 26ai" %}}
```sql
CREATE TABLE product (
    product_id   NUMBER(6) GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name         VARCHAR2(100) NOT NULL,
    price        NUMBER(8,2) CHECK (price >= 0),
    active       BOOLEAN DEFAULT TRUE      -- BOOLEAN since 23ai
);
```
{{% /tab %}}
{{% tab "MySQL 8" %}}
```sql
CREATE TABLE product (
    product_id   INT AUTO_INCREMENT PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    price        DECIMAL(8,2) CHECK (price >= 0),
    active       BOOLEAN DEFAULT TRUE
) ENGINE = InnoDB;
```
{{% /tab %}}
{{% tab "PostgreSQL 17" %}}
```sql
CREATE TABLE product (
    product_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    price        NUMERIC(8,2) CHECK (price >= 0),
    active       BOOLEAN DEFAULT TRUE
);
```
{{% /tab %}}
{{< /tabs >}}

### 1.3 Writing rules in Oracle

- Reserved words and identifiers are **not case-sensitive**: `CREATE TABLE Student` creates the table `STUDENT`. Oracle stores names in upper case in the dictionary.
- If you write an identifier in **double quotes** (`"Student"`), Oracle respects case and spaces, and you will always have to use the quotes. **Avoid it.**
- Identifiers can be up to **128 bytes** long (since Oracle 12.2), start with a letter and can contain letters, digits, `_`, `$` and `#`.
- Each statement ends with `;`. PL/SQL blocks (Unit 5) also end with `/` on a line of its own.
- Comments: `-- to the end of the line` and `/* over several lines */`.
- Strings go in **single quotes**: `'DAM'`. To include a quote, double it: `'Sant Joan d''Alacant'`.

### 1.4 User and schema

In Oracle, a **schema** is the set of objects (tables, indexes, sequences...) that belong to a user, and it has the same name. When you connect as `EDUGEST` and create the table `STUDENT`, its full name is `EDUGEST.STUDENT`. Another user with permission would query it like this:

```sql
SELECT * FROM edugest.student;
```

---

## 2. How Information Is Stored

Criterion RA3.a asks you to analyse **how** information is stored. Oracle organises storage on two levels:

```mermaid
flowchart LR
    subgraph Logical
        TS[Tablespace USERS] --> SEG[Segment<br/>table STUDENT]
        SEG --> EXT[Extents]
        EXT --> BLK[Data blocks<br/>8 KB]
    end
    subgraph Physical
        DF[(Data files .dbf)] --> OSB[Operating system<br/>blocks]
    end
    TS -.stored in.-> DF
    BLK -.occupy.-> OSB
```

| Structure | What it is |
|---|---|
| **Data block** | The smallest unit of reading and writing (usually 8 KB). It holds several rows |
| **Extent** | A set of contiguous blocks allocated in one go |
| **Segment** | All the space of an object: a table, an index... |
| **Tablespace** | Logical container of segments. `USERS` is the one for user data; `SYSTEM` and `SYSAUX` are the dictionary's |
| **Data file** | Physical operating system file where a tablespace is stored |

Each row has a unique physical address, the **ROWID**, which indicates the file, the block and the position inside the block. It is the fastest way of locating a row and the one indexes use internally.

```sql
SELECT ROWID, name FROM student FETCH FIRST 3 ROWS ONLY;
```

> [!NOTE]
> A normal Oracle table is a **heap** table: rows are stored wherever there is free space, **in no order**. That is why a query without `ORDER BY` can return the rows in any order, and that order can change.

---


{{% curiosidad titulo="In Oracle, the empty string is NULL" %}}
Unlike standard SQL, Oracle treats `''` (a zero-length string) as `NULL`. That is why `WHERE name = ''` never returns rows and you have to write `WHERE name IS NULL`.
{{% /curiosidad %}}

{{< sesion n="2" h="3" tipo="t" >}}Oracle data types{{< /sesion >}}

## 3. Data Types

Choosing the right type for each column (RA3.c) avoids errors, saves space and lets the DBMS validate the data.

### 3.1 Main Oracle types

| Category | Type | Description | Example use |
|---|---|---|---|
| Text | `VARCHAR2(n)` | **Variable**-length text, up to n bytes (max. 4000; 32767 with `MAX_STRING_SIZE=EXTENDED`) | name, email |
| | `CHAR(n)` | **Fixed**-length text: padded with spaces | ID card number, fixed-length codes |
| | `NVARCHAR2(n)` | Unicode text in the national character set | Rarely needed with AL32UTF8 |
| | `CLOB` | Very long text (gigabytes) | notes, documents |
| Numeric | `NUMBER(p, s)` | Exact number with `p` digits in total and `s` decimals | amounts, marks, quantities |
| | `NUMBER` | No precision: any number | avoid it in business columns |
| | `INTEGER` | Synonym of `NUMBER(38)` | counters |
| | `BINARY_DOUBLE` | IEEE 754 floating point | scientific calculations |
| Date and time | `DATE` | Date **and time** (to the second) | date of birth, enrolment date |
| | `TIMESTAMP(n)` | Date and time with fractions of a second | audit records |
| | `TIMESTAMP WITH TIME ZONE` | Includes the time zone | international applications |
| | `INTERVAL DAY TO SECOND` | Duration | time taken by a task |
| Logical | `BOOLEAN` | `TRUE`, `FALSE` or `NULL` (**since 23ai**) | active, justified |
| Binary | `BLOB`, `RAW(n)` | Binary data | photographs, *hashes* |
| Others | `JSON` | Native JSON document (since 21c) | semi-structured data |
| | `VECTOR` | Vectors for similarity search (since 23ai) | AI applications |

### 3.2 NUMBER precision and scale

`NUMBER(p, s)`: `p` is the **total** number of significant digits and `s` how many of them come after the decimal point.

| Declaration | Allowed range | Value inserted | Value stored |
|---|---|---|---|
| `NUMBER(4,2)` | -99.99 to 99.99 | 7.256 | 7.26 (rounds) |
| `NUMBER(4,2)` | | 123.5 | **Error** ORA-01438 |
| `NUMBER(5)` | -99999 to 99999 | 12.7 | 13 |
| `NUMBER(8,2)` | up to 999,999.99 | 1520.5 | 1520.50 |

### 3.3 Criteria for choosing the type

1. **Do you calculate with it?** If it is added up or compared numerically, it is `NUMBER`. If not (ID card, phone, postcode), it is **text**: `'03690'` would lose the leading zero as a number.
2. **Does it have a fixed length?** `CHAR` only if it **always** takes the same space (ID card: `CHAR(9)`). Otherwise, `VARCHAR2`.
3. **Does it need exact decimals?** Money is always stored in `NUMBER(p, s)`, never in floating point.
4. **Is it a date?** Use `DATE` or `TIMESTAMP`, never text: that way you can sort, compare and calculate.
5. **Size it with a reasonable margin**, without exaggerating: `VARCHAR2(4000)` for a name makes validation and reading the design harder.

### 3.4 Equivalents in other DBMSs

| Concept | Oracle | MySQL / MariaDB | PostgreSQL | SQL Server |
|---|---|---|---|---|
| Variable text | `VARCHAR2(n)` | `VARCHAR(n)` | `VARCHAR(n)` | `VARCHAR(n)` |
| Integer | `NUMBER(10)` | `INT` | `INTEGER` | `INT` |
| Exact decimal | `NUMBER(p,s)` | `DECIMAL(p,s)` | `NUMERIC(p,s)` | `DECIMAL(p,s)` |
| Date without time | `DATE` (includes time) | `DATE` | `DATE` | `DATE` |
| Auto-increment | `IDENTITY` or sequence | `AUTO_INCREMENT` | `IDENTITY` or `SERIAL` | `IDENTITY` |
| Logical | `BOOLEAN` (23ai) | `BOOLEAN` (= `TINYINT(1)`) | `BOOLEAN` | `BIT` |

> [!CAUTION]
> **In Oracle the empty string `''` is `NULL`.** `INSERT INTO student (..., email) VALUES (..., '')` stores a `NULL`, and the condition `email = ''` is never true. In MySQL and PostgreSQL the empty string and `NULL` are different things. It is one of the differences that causes most errors when migrating.

> [!WARNING]
> Oracle's `DATE` type **always stores the time**. `SYSDATE` returns the current date and time. If you compare `enrolment_date = DATE '2025-09-15'` and the row was inserted with `SYSDATE`, it will not match because the time is not 00:00:00. We will deal with this in unit 4.

#### `NUMBER(p, s)` calculator

Try which values a column accepts and how Oracle rounds them. Notice what happens when the scale is negative or when the value exceeds the precision.

{{< number-prec >}}

{{< quiz >}}
- q: "What happens when you insert `123.456` into a `NUMBER(5,2)` column?"
  options: ["123.456 is stored", "123.46 is stored (rounded to the scale)", "Error ORA-01438 (value larger than the precision)", "123 is stored"]
  answer: 1
  explain: "`NUMBER(5,2)` allows 3 integer digits and 2 decimals. Oracle **rounds** the extra decimals. Error ORA-01438 would appear with `1234.5`, which needs 4 integer digits."
- q: "To store an amount in euros with cents, which type is most suitable?"
  options: ["`FLOAT`, for speed", "`NUMBER(10,2)`", "`VARCHAR2(10)`", "`NUMBER` with no precision or scale"]
  answer: 1
  explain: "Amounts require exact decimal arithmetic: `NUMBER(p,2)`. Floating-point types build up representation errors and text prevents calculation."
{{< /quiz >}}

---


{{< sesion n="3" h="2" tipo="t" >}}CREATE TABLE and integrity constraints{{< /sesion >}}

## 4. Creating Tables: `CREATE TABLE`

### 4.1 Purpose and syntax

`CREATE TABLE` creates an empty table with its columns and constraints.

```text
CREATE TABLE [schema.]table_name (
    column type [DEFAULT value] [column_constraints],
    column type ...,
    [table_constraints]
);
```

### 4.2 A simple example, element by element

{{< sgbd "Oracle 26ai" >}}

```sql
CREATE TABLE programme (
    programme_code   VARCHAR2(5)    CONSTRAINT pk_programme PRIMARY KEY,
    name             VARCHAR2(100)  NOT NULL,
    programme_level  VARCHAR2(8)    DEFAULT 'SUPERIOR' NOT NULL,
    total_hours      NUMBER(4)
);
```

| Element | Meaning |
|---|---|
| `CREATE TABLE programme` | Creates a table called `PROGRAMME` in the connected user's schema |
| `programme_code VARCHAR2(5)` | Variable-length text column of up to 5 bytes |
| `CONSTRAINT pk_programme PRIMARY KEY` | **Named** constraint `PK_PROGRAMME`: `programme_code` is the primary key (unique and not null) |
| `NOT NULL` | The column is mandatory |
| `DEFAULT 'SUPERIOR'` | Value used if this column is not given in the `INSERT` |
| `NUMBER(4)` | Integer of up to 4 digits. Without `NOT NULL`, it allows nulls |

Check the result with the client's `DESC` command:

```text
SQL> DESC programme
 Name            Null?    Type
 --------------- -------- -------------
 PROGRAMME_CODE  NOT NULL VARCHAR2(5)
 NAME            NOT NULL VARCHAR2(100)
 PROGRAMME_LEVEL NOT NULL VARCHAR2(8)
 TOTAL_HOURS              NUMBER(4)
```

### 4.3 Column and table constraints

A constraint can be written **next to the column** or **at the end**, as one more element of the table. Constraints that affect **several columns** (a composite primary key, a two-column `UNIQUE` or a `CHECK` that compares two columns) can only be written **at the end**.

```sql
CREATE TABLE teaches (
    module_id        NUMBER(5),
    group_code       VARCHAR2(10),
    academic_year    CHAR(7),
    teacher_id       NUMBER(5)  NOT NULL,
    weekly_hours     NUMBER(2)  NOT NULL,
    -- table constraints
    CONSTRAINT pk_teaches PRIMARY KEY (module_id, group_code, academic_year),
    CONSTRAINT ck_teaches_hours CHECK (weekly_hours BETWEEN 1 AND 12)
);
```

### 4.4 Default values and special columns

| Clause | Effect | Example |
|---|---|---|
| `DEFAULT expr` | Used if the column **does not appear** in the `INSERT` | `start_date DATE DEFAULT SYSDATE` |
| `DEFAULT ON NULL expr` | Also used if `NULL` is inserted **explicitly** | `attempt NUMBER(1) DEFAULT ON NULL 1` |
| `GENERATED ALWAYS AS IDENTITY` | Oracle generates the value; you cannot insert your own | `id NUMBER GENERATED ALWAYS AS IDENTITY` |
| `GENERATED BY DEFAULT ON NULL AS IDENTITY` | Oracle generates the value if none is given or if it is `NULL` | Used in EduGest's `STUDENT` |
| `GENERATED ALWAYS AS (expr) VIRTUAL` | **Virtual** column: calculated, not stored | `total NUMBER GENERATED ALWAYS AS (quantity * price) VIRTUAL` |

---

## 5. Integrity Constraints

Constraints put the rules of the logical design into the database (RA2.g, RA3.d, RA3.e). The DBMS **rejects** any operation that breaks them, whichever application it comes from.

### 5.1 Constraint summary

| Constraint | Guarantees | Name prefix | Error if broken |
|---|---|---|---|
| `NOT NULL` | The column has a value | `nn_` | ORA-01400 *cannot insert NULL* |
| `PRIMARY KEY` | Unique, non-null identification of each row | `pk_` | ORA-00001 *unique constraint violated* |
| `UNIQUE` | No repeated values (allows several `NULL`s) | `uq_` | ORA-00001 |
| `FOREIGN KEY` | The value exists in the referenced table | `fk_` | ORA-02291 *parent key not found* / ORA-02292 *child record found* |
| `CHECK` | A condition on the row is met | `ck_` | ORA-02290 *check constraint violated* |

> [!TIP]
> **Always name your constraints.** If you do not, Oracle makes one up such as `SYS_C008123`. When a user gets the error `ORA-02290: check constraint (EDUGEST.CK_ENROLMENT_MARK) violated`, they will know exactly which rule they have broken.

### 5.2 Primary key and alternate keys

```sql
CREATE TABLE teacher (
    teacher_id   NUMBER(5)     CONSTRAINT pk_teacher PRIMARY KEY,
    id_card      CHAR(9)       CONSTRAINT nn_teacher_id_card NOT NULL,
    email        VARCHAR2(100) NOT NULL,
    ...
    CONSTRAINT uq_teacher_id_card UNIQUE (id_card),
    CONSTRAINT uq_teacher_email   UNIQUE (email)
);
```

A **candidate** key not chosen as primary is implemented as `UNIQUE` + `NOT NULL`. Oracle automatically creates an **index** for each `PRIMARY KEY` and each `UNIQUE`.

### 5.3 Foreign keys

```sql
CONSTRAINT fk_enrolment_student FOREIGN KEY (student_id)
    REFERENCES student (student_id)
    ON DELETE CASCADE
```

| Component | Meaning |
|---|---|
| `FOREIGN KEY (student_id)` | Column (or columns) of **this** table |
| `REFERENCES student (student_id)` | Referenced table and column: they must be its `PRIMARY KEY` or a `UNIQUE` |
| `ON DELETE CASCADE` | When the student is deleted, their enrolments are deleted |
| `ON DELETE SET NULL` | When the parent row is deleted, the column is set to `NULL` |
| *(nothing)* | Deleting the parent is **rejected** if it has children |

> [!IMPORTANT]
> - The referenced table must **exist first**. Create the "parent" tables first or add the foreign key later with `ALTER TABLE` (this is what EduGest does with the head of department, because `DEPARTMENT` and `TEACHER` reference each other).
> - A foreign key **allows `NULL`** unless you add `NOT NULL`. A row with the foreign key set to `NULL` is not checked.
> - Oracle does **not** create indexes on foreign keys. Create them yourself (section 8).

### 5.4 CHECK constraints

A `CHECK` is a condition that must be **true or unknown** (`NULL`) for each row:

```sql
CONSTRAINT ck_enrolment_mark   CHECK (final_mark BETWEEN 0 AND 10),
CONSTRAINT ck_group_shift      CHECK (shift IN ('M', 'T')),
CONSTRAINT ck_absence_hours    CHECK (hours BETWEEN 1 AND 6),
CONSTRAINT ck_enrolment_year   CHECK (REGEXP_LIKE(academic_year, '^[0-9]{4}-[0-9]{2}$')),
CONSTRAINT ck_booking_dates    CHECK (departure_date > arrival_date)
```

> [!WARNING]
> If `final_mark` is `NULL`, the condition `final_mark BETWEEN 0 AND 10` is **unknown** and the `CHECK` **accepts it**. If the column must have a value, add `NOT NULL`.
>
> A `CHECK` **cannot** use subqueries, query other tables or call `SYSDATE`. Rules that need them are constraints that cannot be represented (Unit 2, section 6) and are checked with scripts of statements (Unit 5).

### 5.5 Querying constraints in the dictionary

```sql
SELECT constraint_name, constraint_type, search_condition, r_constraint_name, delete_rule
FROM   user_constraints
WHERE  table_name = 'ENROLMENT'
ORDER  BY constraint_type;

SELECT constraint_name, column_name, position
FROM   user_cons_columns
WHERE  table_name = 'ENROLMENT'
ORDER  BY constraint_name, position;
```

`constraint_type`: **P** = primary key, **U** = unique, **R** = referential (foreign key), **C** = `CHECK` (also `NOT NULL`).

#### `CREATE TABLE` builder

Define columns, types and constraints and look at the script it generates. Constraints **always have a name** (`pk_`, `fk_`, `uq_`, `ck_`, `nn_`), which makes Oracle's errors easier to interpret.

{{< ddl-builder >}}

> [!TIP]
> Switch to the **MATRICULA** (enrolment) example and find the composite primary key and the two foreign keys. Then remove one of them and work out what integrity you lose.

{{< quiz >}}
- q: "What does Oracle do with an empty string `''` in a `VARCHAR2` column with `NOT NULL`?"
  options: ["It accepts it as an empty string", "It treats it as `NULL` and rejects the row (ORA-01400)", "It turns it into a space", "It depends on `NLS_LANG`"]
  answer: 1
  explain: "In Oracle the empty string **is** `NULL`. It is a difference from standard SQL and other DBMSs, and a classic source of errors."
- q: "How many primary keys can a table have, and how many `UNIQUE` constraints?"
  options: ["One primary and one `UNIQUE`", "One primary (which can be composite) and as many `UNIQUE` as needed", "Several primary and one `UNIQUE`", "Unlimited of both"]
  answer: 1
  explain: "There is one primary key per table, although it can consist of several columns. Alternate keys are defined with `UNIQUE` and there can be several."
{{< /quiz >}}

#### From the unit 2 transformation rules to DDL

In unit 2 you designed the relational schema without writing SQL. This table translates each design decision into its Oracle statement:

| Design decision (Unit 2) | Implemented in Oracle as |
|---|---|
| Primary key (PK) | `PRIMARY KEY`; if composite, table constraint `PRIMARY KEY (col1, col2)` |
| Alternate key (UK) | `UNIQUE`, and `NOT NULL` if the attribute is mandatory |
| Mandatory attribute | `NOT NULL` |
| Row rule | `CHECK (condition on the row itself)` |
| Mandatory foreign key (minimum participation 1) | `FOREIGN KEY` + `NOT NULL` column |
| 1:1 relationship with a foreign key | `FOREIGN KEY` + `UNIQUE` on the foreign key |
| Cascade delete | `ON DELETE CASCADE` |
| Set null | `ON DELETE SET NULL` (the column must allow `NULL`) |
| Restricted delete | nothing is written: it is Oracle's default behaviour |
| Cascading key change | There is **no** `ON UPDATE` in Oracle: that is why stable primary keys are used |

> [!TIP]
> When you translate a unit 2 schema, follow this order: first the tables without foreign keys, then the child tables and, finally, the circular foreign keys with `ALTER TABLE`.


---


{{% curiosidad titulo="DDL commits on its own" %}}
In Oracle, every DDL statement (`CREATE`, `ALTER`, `DROP`) does an implicit `COMMIT` before and after. It cannot be undone with `ROLLBACK`: that is why you try it first in a test schema.
{{% /curiosidad %}}

{{< sesion n="6" h="1" tipo="t" >}}Modifying and dropping the structure (ALTER, DROP){{< /sesion >}}

## 6. Modifying and Dropping the Structure

### 6.1 `ALTER TABLE`

{{< sgbd "Oracle 26ai" >}}

```sql
-- Add columns (in Oracle you do not write the word COLUMN)
ALTER TABLE student ADD (start_date DATE DEFAULT SYSDATE);

-- Change the type, size or whether it is mandatory
ALTER TABLE student MODIFY (phone VARCHAR2(20));
ALTER TABLE student MODIFY (town NOT NULL);   -- fails if there are rows with NULL

-- Rename and drop columns
ALTER TABLE student RENAME COLUMN phone TO mobile_phone;
ALTER TABLE student DROP COLUMN start_date;

-- Add and drop constraints
ALTER TABLE student ADD CONSTRAINT ck_student_email CHECK (email LIKE '%@%');
ALTER TABLE student DROP CONSTRAINT ck_student_email;

-- Temporarily disable a constraint (for example, during a bulk load)
ALTER TABLE enrolment DISABLE CONSTRAINT fk_enrolment_module;
ALTER TABLE enrolment ENABLE CONSTRAINT fk_enrolment_module;

-- Rename a table
RENAME student_tmp TO student_history;
```

> [!TIP]
> When you **enable** a constraint, Oracle checks all the existing rows. If any breaks it, the `ENABLE` fails. With `ENABLE NOVALIDATE` only new rows are checked, but then the table may contain incorrect data.

### 6.2 `DROP TABLE`, recycle bin and `TRUNCATE`

```sql
DROP TABLE enrolment;                       -- goes to the recycle bin
FLASHBACK TABLE enrolment TO BEFORE DROP;   -- recovers it

DROP TABLE enrolment PURGE;                 -- permanent deletion
DROP TABLE student CASCADE CONSTRAINTS;     -- also drops the FKs pointing to STUDENT
DROP TABLE IF EXISTS student_tmp;           -- no error if it does not exist (23ai and later)

TRUNCATE TABLE absence;                     -- empties the table; cannot be undone
```

| Statement | Deletes | Structure | Can it be undone? |
|---|---|---|---|
| `DELETE FROM t` (DML, Unit 5) | Rows (all or some) | Kept | Yes, with `ROLLBACK` |
| `TRUNCATE TABLE t` | All rows | Kept | **No** (it is DDL) |
| `DROP TABLE t` | Table and data | Disappears | Only from the recycle bin |
| `DROP TABLE t PURGE` | Table and data | Disappears | **No** |

> [!CAUTION]
> `TRUNCATE` and `DROP ... PURGE` cannot be undone. On a production server, before running them: check **which database** you are connected to, take a **backup** and, if possible, have someone else review the command.

### 6.3 Documenting the design with comments

```sql
COMMENT ON TABLE  enrolment IS 'Enrolment of a student in a module for an academic year';
COMMENT ON COLUMN enrolment.final_mark IS 'NULL = not yet marked';

SELECT column_name, comments FROM user_col_comments WHERE table_name = 'ENROLMENT';
```

---


{{< sesion n="8" h="2" tipo="t" >}}Sequences, identity and indexes{{< /sesion >}}

## 7. Sequences and Identity Columns

There are two mechanisms for generating artificial identifiers (surrogate keys):

{{< tabs >}}
{{% tab "Identity column (recommended)" %}}
```sql
CREATE TABLE incident (
    incident_id   NUMBER(8) GENERATED ALWAYS AS IDENTITY (START WITH 1 INCREMENT BY 1)
                  CONSTRAINT pk_incident PRIMARY KEY,
    description   VARCHAR2(200) NOT NULL
);

INSERT INTO incident (description) VALUES ('Projector in room 12 broken');
```
Oracle internally creates a sequence linked to the column. It is the simplest option since Oracle 12c.
{{% /tab %}}
{{% tab "Independent sequence" %}}
```sql
CREATE SEQUENCE seq_incident START WITH 1 INCREMENT BY 1 NOCACHE;

CREATE TABLE incident (
    incident_id   NUMBER(8) DEFAULT seq_incident.NEXTVAL
                  CONSTRAINT pk_incident PRIMARY KEY,
    description   VARCHAR2(200) NOT NULL
);

SELECT seq_incident.NEXTVAL FROM dual;   -- next value
SELECT seq_incident.CURRVAL FROM dual;   -- last value obtained in this session
```
A sequence is an independent object: it can be shared between several tables.
{{% /tab %}}
{{< /tabs >}}

> [!NOTE]
> Sequences **do not guarantee consecutive values**: a `ROLLBACK`, the cache or a restart can leave gaps. An artificial identifier only has to be **unique**, not consecutive. If the business requires invoice numbers without gaps, it has to be implemented another way.

---

## 8. Indexes

An **index** is an additional structure, usually a **B+ tree**, that makes it possible to locate rows without going through the whole table, just like the alphabetical index of a book.

```sql
-- Simple index on a foreign key
CREATE INDEX ix_student_group ON student (group_code);

-- Composite index: useful for searches by surnames and name
CREATE INDEX ix_student_surnames_name ON student (surnames, name);

-- Unique index (equivalent to the UNIQUE constraint, but the constraint is preferable)
CREATE UNIQUE INDEX ux_module_code_programme ON module (code, programme_code);

-- Function-based index: case-insensitive searches
CREATE INDEX ix_student_email_upper ON student (UPPER(email));

DROP INDEX ix_student_surnames_name;
```

| Worth indexing | Not worth indexing |
|---|---|
| Foreign keys (used in `JOIN`s and when deleting in the parent table) | Very small tables |
| Columns used a lot in `WHERE` with very selective values | Columns with few distinct values (`shift`: M/T) |
| Columns used to sort large results | Columns that change constantly |

> [!IMPORTANT]
> An index **speeds up reads** but **slows down writes**: every `INSERT`, `UPDATE` or `DELETE` also has to update all the table's indexes, and it takes up space. Indexing is a **physical design** decision: unit 4 teaches you to check with the execution plan whether an index is used.

---

### Lab: how much does an index help?

Move the slider to see how many blocks a search reads with and without an index.

{{< coste-busqueda >}}

{{< sesion n="10" h="2" tipo="t" >}}Data dictionary and graphical tools{{< /sesion >}}

## 9. Data Dictionary

The dictionary is the DBMS's catalogue: it describes all the objects. It is the way to **check** what has been created.

| Prefix | Shows | Example |
|---|---|---|
| `USER_` | The objects **in your schema** | `USER_TABLES` |
| `ALL_` | The objects **you have access to** | `ALL_TABLES` |
| `DBA_` | **All** objects (requires privileges) | `DBA_TABLES` |

```sql
SELECT table_name FROM user_tables ORDER BY 1;
SELECT column_name, data_type, data_length, data_precision, data_scale, nullable
FROM   user_tab_columns WHERE table_name = 'STUDENT' ORDER BY column_id;
SELECT index_name, index_type, uniqueness FROM user_indexes WHERE table_name = 'STUDENT';
SELECT object_name, object_type, status FROM user_objects ORDER BY object_type;
```

---

## 10. Wizards and Graphical Tools

Criteria RA3.g and RA3.h ask you to use **wizards, graphical tools and the DDL language**.

| Task | In SQL Developer | What you should check |
|---|---|---|
| Create a table | Right-click on *Tables* → *New Table* (advanced mode for constraints) | **DDL** tab: the code that is going to run |
| View the structure | Double-click on the table → *Columns*, *Constraints*, *Indexes*, *DDL* tabs | Constraint names |
| Generate the complete schema | *Data Modeler* → relational model → *Generate DDL* | Creation order and names |

> [!TIP]
> Use the wizard to **learn** the syntax and for one-off tasks, but always keep the **SQL script** it generates. A script is versioned in Git, reviewed, can be repeated on another server and documents exactly what was done. A click cannot.

---

## 11. Common Mistakes

| Mistake | Message | Cause and solution |
|---|---|---|
| Creating an FK to a table that does not exist | ORA-00942 *table or view does not exist* | Create the parent table first or add the FK with `ALTER TABLE` |
| Foreign key to a column without PK/UNIQUE | ORA-02270 *no matching unique or primary key* | The referenced column must be PK or UNIQUE |
| Different types in FK and PK | It works, but causes conversions and errors | Declare the FK with **the same type and size** as the PK |
| Dropping a referenced table | ORA-02449 *unique/primary keys referenced by foreign keys* | `DROP TABLE ... CASCADE CONSTRAINTS` or drop the children first |
| Using `ADD COLUMN` | ORA-00904 *invalid identifier* | In Oracle it is `ALTER TABLE t ADD (col type)` |
| Repeated constraint name | ORA-02264 *name already used by an existing constraint* | Constraint names are unique across the whole schema |
| Empty string in a `NOT NULL` column | ORA-01400 | In Oracle `''` is `NULL` |

---

{{< tarjetas titulo="Review the unit 3 terms" >}}
- t: "DDL"
  d: "Data definition language: CREATE, ALTER, DROP."
- t: "Primary key"
  d: "Constraint that identifies each row: unique and not null."
- t: "Foreign key"
  d: "Constraint that requires the value to exist in the referenced table."
- t: "CHECK"
  d: "Constraint that validates a condition on the row's values."
{{< /tarjetas >}}

## 12. Summary

- DDL defines the structure. In Oracle, each DDL statement commits the current transaction.
- Oracle stores tables in segments inside *tablespaces*, in data blocks; each row has a `ROWID`.
- Choose types by their use: `VARCHAR2`, `CHAR`, `NUMBER(p,s)`, `DATE`/`TIMESTAMP` and, since 23ai, `BOOLEAN`. In Oracle, `''` is `NULL`.
- Implement all the design's constraints **with names**: `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`, `NOT NULL` and `CHECK`.
- `ALTER TABLE` modifies the structure; `DROP` and `TRUNCATE` are destructive.
- Identity columns and sequences generate artificial keys; indexes speed up searches at the cost of slower writes.
- The data dictionary lets you check everything you have created.

---

## 13. Self-Assessment

{{< quiz >}}
- q: "Which data type is most suitable for a Spanish postcode such as 03690?"
  options: ["NUMBER(5)", "CHAR(5)", "BINARY_DOUBLE", "DATE"]
  answer: 1
  explain: "You do not calculate with it and it has a fixed length. As a number the **leading zero** would be lost."
- q: "The value 123.456 is inserted into a NUMBER(5,2) column. What happens?"
  options: ["123.46 is stored", "123 is stored", "Error: the value is too large", "123.456 is stored"]
  answer: 0
  explain: "NUMBER(5,2) allows up to 999.99. The value fits and is **rounded** to two decimals: 123.46."
- q: "After running an uncommitted INSERT, a CREATE TABLE is run and then ROLLBACK. What happens to the INSERT?"
  options: ["It is undone", "It is committed by the DDL's implicit COMMIT", "It stays pending", "It causes an error"]
  answer: 1
  explain: "In Oracle, each DDL statement does an **implicit COMMIT**. The INSERT can no longer be undone."
- q: "Which constraint allows several NULL values but no repeated value?"
  options: ["PRIMARY KEY", "UNIQUE", "NOT NULL", "FOREIGN KEY"]
  answer: 1
  explain: "UNIQUE prevents repeated non-null values. That is why `tutor_id` in STUDENT_GROUP is UNIQUE: there can be several groups without a tutor."
- q: "There is a CHECK (mark BETWEEN 0 AND 10) and a row with a NULL mark is inserted. What happens?"
  options: ["Error ORA-02290", "It is inserted: the condition is unknown and the CHECK accepts it", "It is inserted with mark 0", "Error ORA-01400"]
  answer: 1
  explain: "A CHECK only rejects rows for which the condition is **false**. If the mark must be mandatory, NOT NULL is needed."
- q: "What is the correct Oracle syntax for adding a column?"
  options: ["ALTER TABLE student ADD COLUMN nickname VARCHAR2(30);", "ALTER TABLE student ADD (nickname VARCHAR2(30));", "UPDATE TABLE student ADD nickname;", "ALTER student INSERT nickname VARCHAR2(30);"]
  answer: 1
  explain: "Oracle does not use the word COLUMN in ADD. The brackets let you add several columns at once."
- q: "Why should you create an index on a foreign key in Oracle?"
  options: ["Because Oracle does not allow foreign keys without an index", "Because Oracle does not create it automatically and it speeds up JOINs and deletions in the parent table", "Because it makes the foreign key unique", "You never should"]
  answer: 1
  explain: "Oracle automatically indexes PKs and UNIQUEs, but not FKs. Without an index, every deletion in the parent table scans the whole child table and locks more than necessary."
{{< /quiz >}}

## References

- [Oracle AI Database 26ai: SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/).
- [Oracle AI Database 26ai: Database Concepts, *Logical Storage Structures*](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/).
- [Oracle AI Database 26ai: Security Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/).
