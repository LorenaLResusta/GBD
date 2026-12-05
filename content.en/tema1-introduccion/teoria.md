---
title: "Theory"
weight: 10
bookToc: true
math: true
---

# Unit 1 · Storage systems and DBMSs


## Unit summary

**Overview:**
A **database management system (DBMS)** is the essential piece of software that centralises, organises, queries, maintains and protects information in modern organisations. In the early days of computing, applications managed data directly through **independent file systems**, which caused serious problems of redundancy, inconsistency, physical and logical coupling, and security failures.

This unit looks in depth at the historical transition from primitive physical media (punched cards, magnetic tapes and flat discs) to today's relational DBMSs. It analyses in detail the methods for organising files (sequential, random access by calculating the *offset* and indexed with B-trees), the standard three-level **ANSI/SPARC** architecture, the internal components of a database engine, referential and domain integrity rules, concurrency management through **ACID transactions**, security and recovery policies, as well as deployment topologies and the sublanguages of SQL.

{{< ra "RA1" >}}
### Schedule

The unit takes **19 classroom hours** (14 of theory and 5 of practice).

{{< sesiones unidad="T1" horas="19" >}}
items:
  - {h: 5, tipo: T, t: "Data and information. History. File-based systems", ref: "§1 to §3"}
  - {h: 3, tipo: P, t: "From the spreadsheet to the DBMS", ref: "Practical 1.1"}
  - {h: 5, tipo: T, t: "Databases and DBMSs. Architecture and components", ref: "§4 and §5"}
  - {h: 2, tipo: P, t: "First contact with Oracle", ref: "Practical 1.2"}
  - {h: 2, tipo: T, t: "Integrity, concurrency, security, data models and languages", ref: "§6 to §8"}
  - {h: 2, tipo: T, t: "Classification of DBMSs and location of the information", ref: "§9 and §10"}
autonomo:
  - "Practicals 1.2 (rest), 1.3 (choosing a DBMS) and EduGest project task 1"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}


### Learning objectives

When you finish this unit you will be able to:

- Explain the difference between data, information and knowledge, and between a file and a database.
- Analyse the problems of file-based systems and assess the usefulness of a DBMS.
- Describe the ANSI/SPARC architecture, the components of a DBMS and the user profiles.
- Classify DBMSs by data model, location of the information and other criteria.

> [!NOTE]
> This unit is **conceptual**: we do not install anything yet or write SQL systematically. The SQL fragments that appear are illustrative and use a generic syntax. From unit 3 onwards we will work with Oracle.

{{< diagrama src="sgbd-overview.svg" caption="Overview of a DBMS" >}}

---


{{< sesion n="1" h="5" tipo="t" >}}Data and information. History. File-based systems{{< /sesion >}}

## 1. Data, information and representation

### 1.1 The value chain: data, information and knowledge

In computer science and database management it is essential to distinguish precisely between **data**, **information** and **knowledge**:

- **Data:** A symbolic representation (numeric, alphabetic, spatial or algorithmic) of an attribute, an event or a fact of the real world. On its own, a piece of data has no context, meaning or purpose that can be assessed.
  - *Examples of data:* `2026-10-01`, `1200`, `B`.
- **Information:** Arises when a set of processed, structured and contextualised data acquires meaning for a person or a computer system and helps reduce uncertainty and make decisions.
  - *Example of information:* "Patient Juan Pérez's medical appointment with Dr Martínez (`B`) is scheduled for `2026-10-01` at `12:00`".
- **Knowledge:** The integration of several streams of information combined with experience, business rules and logical inference, which makes it possible to predict behaviour or automate complex actions.
  - *Example of knowledge:* "85% of patients who book a 12:00 appointment in October arrive on time if they get an SMS reminder 24 hours before".

---

### 1.2 Tabular representation and data types

For a computer to interpret and store information efficiently, data is organised in tabular models made of **rows (records, tuples or occurrences)** and **columns (attributes or fields)**:

| Attribute / field | Logical data type | Domain constraint / rule | Example of a valid value |
| :--- | :--- | :--- | :--- |
| `customer_id` | Integer (`INT / BIGINT`) | Primary key (`PRIMARY KEY`), auto-increment, not null. | `10045` |
| `name` | Variable string (`VARCHAR(100)`) | Not null (`NOT NULL`), UTF-8 text. | `'Laura Gomez'` |
| `email` | String (`VARCHAR(150)`) | Unique (`UNIQUE`), valid email address. | `'laura@example.com'` |
| `account_balance` | Fixed decimal (`DECIMAL(12,2)`) | Greater than or equal to zero (`CHECK (account_balance >= 0)`). | `1250.75` |
| `start_date` | Standard date (`DATE`) | ISO format `YYYY-MM-DD`, not in the future. | `'2026-10-01'` |

#### Why choosing the right data types matters

Choosing an unsuitable data type during database design can have serious consequences:

1. **Losing the ability to filter and sort:** If dates are stored as plain text (`"01/10/2026"`), the DBMS cannot apply chronological operators to them (`WHERE start_date BETWEEN ...`) or sort them correctly (alphabetically, `"01/10/2026"` would come before `"02/01/2020"`).
2. **Wasting secondary storage and RAM:** Using `CHAR(255)` to store a two-digit numeric code wastes hundreds of bytes per row, penalises the engine's cache (*buffer pool*) and multiplies disk accesses (*I/O operations*).
3. **Being unable to guarantee integrity:** If text is allowed in numeric fields, arithmetic operations (`SUM`, `AVG`) cannot be applied directly and the database is exposed to format inconsistencies caused by bugs in the client application.

---

## 2. History and evolution of databases

Over the last century, information storage has been transformed: it has gone from purely mechanical and analogue devices to highly optimised relational platforms and distributed cloud architectures.

{{< diagrama src="timeline-evolution.svg" caption="Timeline: the history of databases" >}}

### 2.1 Mechanical forerunners and magnetic tape (1884-1950)

- **1884 — Punched-card tabulating machine (Herman Hollerith):**
  It was developed to process the 1890 United States census. Hollerith invented a system that encoded demographic data as holes in cardboard cards, which were read electrically. This milestone cut the time needed to process the census from eight years to just two, and gave rise to the company that would later become **IBM**.

- **1950s — Magnetic tape and batch processing:**
  With the arrival of the first commercial computers, such as the UNIVAC I, cards were replaced by **magnetic tape**. Data was organised in **sequential files**. To process payroll or accounts, the computer had to read the tape from start to finish without stopping. To find record number 5,000, it had to physically wind on and read the previous 4,999 records first.

---

{{% curiosidad titulo="From the 1890 census to IBM" %}}
Herman Hollerith's Tabulating Machine Company, which tabulated the 1890 US census with punched cards, merged in 1911 into the Computing-Tabulating-Recording Company, which was renamed **IBM** in 1924.
{{% /curiosidad %}}

### 2.2 Disk storage and pre-relational models (1960s)

The invention of the **moving-head magnetic disk**, such as the IBM 350, revolutionised computing because it made **random or direct access** possible: in milliseconds the head could jump to any track and sector of the disk without going through the rest of the file.

This technical innovation led to the first **pre-relational database management systems (DBMS)**:

- **Hierarchical model (IBM IMS, 1966):** Data was organised as a tree, with "parent" and "child" records. Each child record could only have one parent. This system was the backbone of NASA's **Apollo** programme.
- **Network model (CODASYL DBTG, 1969):** Allowed more complex graph structures in which a "child" record could have several "parent" records ($N:M$ relationships).
- **SABRE (*Semi-Automated Business Research Environment*):** Built jointly by IBM and American Airlines, it was the first OLTP (*Online Transaction Processing*) database system able to handle flight bookings in real time and on a global scale.

*Main drawback:* both the hierarchical and the network model required programmers to know the exact physical structure of the disk pointers to write the navigation code (*manual navigation through the links*). Any change to the disk structure could break the applications.

---

{{% curiosidad titulo="IMS: a database to go to the Moon" %}}
IBM's hierarchical **IMS** system started being developed around 1966 to manage the bill of materials of the Apollo programme. Sixty years later it is still used in banks and airlines.
{{% /curiosidad %}}

### 2.3 E. F. Codd's relational revolution (1970s)

In June 1970, the IBM mathematician and researcher **Edgar Frank Codd** published a landmark paper entitled *"A Relational Model of Data for Large Shared Data Banks"*. Codd proposed abstracting physical storage completely and representing data as **mathematical relations (tables)** made of rows and columns.

#### Principles of the relational revolution

1. **Data independence:** The user states *WHAT* data they want (declarative language), not *HOW* to physically traverse the disk to find it.
2. **Mathematical foundation:** It is based on set theory and first-order predicate logic.
3. **Notable prototypes (1974-1979):**
   - **System R (IBM):** A research project in San José that produced the **SEQUEL** language, later called **SQL**.
   - **Ingres (UC Berkeley):** Led by Michael Stonebraker, it developed the QUEL language and showed that open-source relational DBMSs were viable; it was a forerunner of PostgreSQL.

---

### 2.4 Consolidation of SQL and the cloud (from the 1980s)

- **1980s — Standardisation and commercialisation:** **ANSI (1986)** and **ISO (1987)** adopted SQL as an official standard. Companies such as **Oracle, IBM (DB2), Sybase and Microsoft (SQL Server)** made relational DBMSs the undisputed industry standard.
- **1990s and 2000s — Open source and the web:** Lightweight, high-performance open-source relational engines appeared, such as **PostgreSQL, MySQL and SQLite**, which drove the growth of the World Wide Web and CMS systems.
- **Today — Multi-model and cloud-native databases:** Current engines combine strict SQL compatibility with semi-structured types (JSONB), vector extensions for artificial intelligence (pgvector) and scalable serverless architectures (*Serverless/Distributed SQL*), such as CockroachDB or Amazon Aurora.

---

## 3. Traditional file-based systems

Before DBMSs became widespread, organisations managed data in separate, individual files, handled directly by the operating system's input and output routines.

### 3.1 The concept of a file and the classification of formats

A **file** is a homogeneous set of structured information, created by an application or a user and stored in a non-volatile way on a secondary storage medium (hard disk, SSD or tape).

#### Classification by content and purpose

- **Configuration files:** `.ini`, `.conf`, `.json`, `.yaml`, `.xml`.
- **Source code and scripts:** `.sql`, `.py`, `.c`, `.java`, `.sh`.
- **Text documents and web pages:** `.html`, `.css`, `.docx`, `.pdf`, `.txt`.
- **Multimedia formats:** `.jpg`, `.png`, `.svg`, `.mp4`, `.wav`.
- **Executable and data files:** `.exe`, `.bin`, `.dat`, `.zip`, `.tar.gz`.

---

### 3.2 Organisation and physical access methods

The physical organisation method determines how records are laid out in the file and which algorithms are used to retrieve information.

{{< diagrama src="file-access-methods.svg" caption="File organisation and access methods" >}}

#### 1. Sequential files

Records are written one after another, in the order they are created.

- **Access mechanism:** To read record $N$, the system must go through the $N-1$ previous records.
- **Usual physical medium:** magnetic tape and flat log files (*logs*).
- **Efficiency:** Very suitable for processing large volumes of data in batches (*batch processing*), when all of it must be processed. However, performance is very poor for one-off interactive queries ($\mathcal{O}(N)$).

#### 2. Random (direct) access files

They let the read/write head go straight to the desired physical position without reading the rest of the file.

- **Technical requirement:** All the records in the file must have exactly the **same fixed length** ($L$).
- **Formula for the physical displacement (*offset*):**
  $$Byte\_Position = N \times L$$
  *Where $N$ is the index of the record to read (starting at 0) and $L$ is the fixed record length in bytes.*

  > [!WARNING]
  > The index starts at **0**: the first record is at byte 0 and the record with index 10 is ten lengths away, not nine. The formula only works if all records have the same length.

> **Detailed example of computing the physical offset:**
> Suppose we define a customer structure with ANSI character encoding (1 byte per character):
>
> - `name`: fixed string of 80 bytes.
> - `address`: fixed string of 100 bytes.
> - `town`: fixed string of 50 bytes.
>
> **Total fixed record length ($L$):**
> $$L = 80 + 100 + 50 = 230\text{ bytes}$$
>
> If the application needs to read **record number 10** directly (index $N=10$):
> $$Byte\_Position = 10 \times 230 = 2300\text{ bytes}$$
> The operating system calls `fseek(file_ptr, 2300, SEEK_SET)` and reads exactly the 230 bytes between positions 2300 and 2529.
>
> *The problem with deletion:* If record 5 is deleted, the later records cannot all be shifted because index $N$ would no longer match. Usually a gap is left marked with a **deletion marker (*tombstone*)** and filled with zeros, which fragments the disk space a lot.

#### 3. Indexed files

They combine a data file (which may contain variable-length records) with one or more auxiliary files called **indexes**.

- **Index:** A highly optimised secondary file made of `(Search_Key, Physical_Disk_Pointer)` pairs.
- **Physical structure:** Organised with advanced data structures such as **B-trees (B-Trees / B+ Trees)** or hash tables.
- **Performance:** They allow searching with a binary or tree search, with logarithmic complexity ($\mathcal{O}(\log N)$), and jumping immediately to the exact disk position.

---

#### Lab: why indexes matter

Move the slider and compare how many disk blocks a search reads with and without an index.

{{< coste-busqueda >}}

### 3.3 Drawbacks of traditional file-based management

When each application manages its own files without a central DBMS, architectural problems appear that are hard to solve:

{{< diagrama src="file-vs-sgbd.svg" caption="File systems compared with a DBMS" >}}

1. **Data redundancy and inconsistency:**
   The same data is duplicated in several files run by different departments (for example, a customer's phone number is stored both in the sales file and in the billing file). If the customer changes number and only the sales file is updated, the overall data becomes **inconsistent**.

2. **Physical and logical dependence (tight coupling):**
   The exact structure of the file (fields, offsets and data types) is coded directly into the programs. If the IT department decides to add a `postcode` field, **every** program that reads the file has to be changed, recompiled and retested.

3. **Rigidity and difficulty obtaining new information:**
   To answer a query not foreseen in the initial design, a new program has to be written in a low-level language that goes through the files.

4. **No concurrency control (lost update):**
   If two users open the same file at once and try to update the same record, whoever saves last can overwrite the other's changes without anyone noticing (*lost update*).

5. **Vulnerability to failures and loss of atomicity:**
   If the power goes off while the application is changing a file, it may be left half-written, unusable or corrupt, with no automatic mechanism to undo the changes (*rollback*).

6. **Poor security and no integrity rules:**
   The operating system only offers basic permissions on the whole file (read or write). It cannot restrict access to particular columns (for example, hiding salaries) or enforce complex business rules (such as a price never being negative).

---


{{< sesion n="3" h="5" tipo="t" >}}Databases and DBMSs. Architecture and components{{< /sesion >}}

## 4. Databases and database management systems (DBMS)

### 4.1 Definition, key concepts and functions of a DBMS

A **database (DB)** is an integrated, structured and interrelated set of shared data, stored permanently in secondary storage with as little redundancy as possible, which serves several applications at the same time.

A **database management system (DBMS)** is a complex set of specialised software that acts as an intermediate layer between the physical database, the users and the client applications, and provides controlled and secure access.

> [!NOTE]
> A **database** is the organised set of data; a **DBMS** is the software used to define, query and administer it. The terms are not interchangeable.

```text
[ Users / web and mobile applications ]
                   │
                   ▼ (SQL queries / API)
┌─────────────────────────────────────────────────────────┐
│          DBMS (Engine, Parser, Optimizer)               │
└─────────────────────────────────────────────────────────┘
                   │
                   ▼ (Reading / writing pages)
[ Physical data files + metadata dictionary ]
```

#### Core functions of a DBMS

- **Schema definition (DDL function):** Lets you specify structures, fields, types, keys and indexes.
- **Data manipulation (DML function):** Provides a high-level declarative query engine (SQL) to search, insert, modify and delete data.
- **Security and permission control (DCL function):** Authenticates users and checks privileges at table, row or column level.
- **Integrity maintenance:** Automatically applies primary and foreign key rules and range validations.
- **Transaction and concurrency management:** Guarantees the safe execution of concurrent operations through locks and isolation.
- **Resilience and failure recovery:** Keeps journal records (*Write-Ahead Logging*) so that no committed change is lost if the server fails.

---

### 4.2 Comparison: traditional files and DBMS

| Feature / criterion | Traditional flat-file management | Database management system (DBMS) |
| :--- | :--- | :--- |
| **Data redundancy** | High and uncontrolled (files duplicated per application). | Minimal, centralised and strictly controlled. |
| **Consistency** | Very low; constant risk of inconsistencies. | Guaranteed with transactions and centralised rules. |
| **Physical and logical coupling** | Total; physical changes force code to be rewritten. | None; physical and logical data independence. |
| **Concurrent access** | Unsafe; rudimentary locks on the whole file. | Fine-grained control (rows/pages) through ACID/MVCC. |
| **Security and privacy** | Basic operating-system control over the file. | Advanced control by roles, users, views and columns. |
| **Ad hoc queries** | Very complex; whole routines must be programmed. | Simple, fast and declarative, with SQL. |
| **Failure recovery** | Manual, slow and dependent on backups. | Automatic and immediate, using log files. |

---

### 4.3 Applications and impact in different sectors

1. **Banking and financial platforms:**
   International bank transfers are processed in real time. The **atomicity** property must be strictly respected: taking the money out of the source account and paying it into the destination account must be a single indivisible operation.

2. **Supermarket chains and point-of-sale (POS) systems:**
   When a barcode is scanned at the checkout, the DBMS looks up the current price in the product table, subtracts the unit sold from the warehouse stock and records the sale in a single transaction.

3. **Health and hospital systems:**
   A central electronic health record lets emergency staff, specialists and laboratories consult the same information at once, with strict privacy controls. For example, reception staff can see the appointment but not the detailed medical record.

4. **Global e-commerce:**
   Makes it possible to manage catalogues with millions of items, persistent shopping baskets, payments through external gateways and personalised real-time recommendations.

---

## 5. Architecture and components of a DBMS

### 5.1 The three-level ANSI/SPARC architecture

In 1975 the **ANSI/X3/SPARC** committee (Study Group on Data Base Management Systems) proposed a reference architecture with three levels of abstraction, in order to separate applications from physical storage:

{{< diagrama src="ansi-sparc-architecture.svg" caption="Three-level ANSI/SPARC architecture" >}}

1. **External level (external schema / user views):**
   The level closest to end users and developers. It defines several **external views**, adapted to each profile. Each view shows only the part of the database the user is interested in and hides the rest for simplicity and security.

2. **Conceptual level (conceptual schema):**
   The complete, global logical representation of the database. It describes all the entities, attributes and relationships, as well as data types and integrity constraints. It is independent of the details of physical storage on disk.

3. **Internal level (internal / physical schema):**
   The physical representation of the database on secondary storage. It specifies how the files are organised, the size of memory pages, disk pointers, indexes (B-Tree/Hash), compression techniques and physical encryption.

---

### 5.2 Types of data independence

The main contribution of the ANSI/SPARC architecture is **data independence**: the ability to change the schema at one level of abstraction without having to change the one at the level immediately above:

```text
[ EXTERNAL LEVEL ]   <--- (Views / Applications)
       ▲
       │  ===> LOGICAL DATA INDEPENDENCE
       ▼
[ CONCEPTUAL LEVEL ] <--- (Tables / Relationships / Rules)
       ▲
       │  ===> PHYSICAL DATA INDEPENDENCE
       ▼
[ INTERNAL LEVEL ]   <--- (Files / Pages / B-Tree indexes)
```

- **Logical data independence:**
  The ability to change the conceptual schema (for example, adding a table or a column, or changing a domain rule) without having to change the external views or rewrite the client applications that do not use the affected fields.

- **Physical data independence:**
  The ability to change the internal storage schema (for example, moving the files to a faster SSD, reorganising the B-Tree indexes, changing the packing factor or compressing the data) without altering the conceptual schema or the applications' SQL programs.

---

{{% paso-a-paso titulo="The journey of an SQL query" %}}
{{% etapa titulo="1. The application sends SQL" %}}
An application (or a person using a tool such as SQL Developer) sends a statement, for example `SELECT name FROM student WHERE student_id = 7;`, to the DBMS over a connection.
{{% /etapa %}}
{{% etapa titulo="2. Parsing" %}}
The DBMS checks the syntax, that the table and columns exist (it looks them up in the **data dictionary**) and that the user has the privileges.
{{% /etapa %}}
{{% etapa titulo="3. Optimisation" %}}
The **optimiser** generates several possible plans and chooses the one with the lowest estimated cost: for example, using an index or reading the whole table.
{{% /etapa %}}
{{% etapa titulo="4. Execution" %}}
The engine runs the plan and asks the buffer manager for blocks. If they are not in memory, they are read from disk.
{{% /etapa %}}
{{% etapa titulo="5. Result and guarantees" %}}
The rows go back to the application. If the statement modifies data, the transaction manager and the log guarantee the ACID properties.
{{% /etapa %}}
{{% /paso-a-paso %}}

### 5.3 Internal engine modules and components

A modern relational database engine is made up of several optimised internal modules:

1. **Data dictionary (system catalogue / metadata):**
   The "database of the database". It stores essential information about the structure of the system: table and column names, data types, primary and foreign keys, view definitions, users, roles, privileges and statistics about the distribution of the data.

2. **Query compiler and processor (SQL Parser & Translator):**
   Receives SQL statements from users or applications, checks their syntax, validates table and column names against the data dictionary and verifies that the necessary permissions are held to run them.

3. **Query optimiser:**
   The "brain" of the DBMS. It analyses the SQL query and generates several possible execution plans. Using the catalogue statistics (number of rows, cardinality and available indexes), it estimates the I/O and CPU cost of each plan and chooses the **lowest-cost execution plan**.

4. **Storage engine / buffer manager:**
   Manages the exchange of data pages between secondary storage (disk or SSD) and the server's high-speed RAM area (**buffer pool**).

5. **Transaction and lock manager:**
   Coordinates the simultaneous execution of transactions through locking algorithms or multi-version concurrency control (*MVCC*), to guarantee their isolation.

6. **Recovery manager and journal (Recovery Manager & WAL):**
   Guarantees durability and atomicity: before a data page is finally updated, every change is written to a persistent journal file on disk (*Write-Ahead Log*).

---

### 5.4 User profiles and professional roles

Professionals with different profiles and responsibilities take part in database management:

- **Database administrator (DBA):**
  In charge of installation and configuration, performance tuning, security policies and backups, as well as applying updates and keeping the DBMS available.

- **Database designers:**
  Analyse business needs and produce the conceptual (EER diagrams) and logical (relational normalisation) schemas.

- **Application programmers:**
  Develop the business logic with languages such as Python, Java, C# or Go, and interact with the database through SQL statements or ORM libraries (*Object-Relational Mapping*).

- **Advanced users / data analysts:**
  Write complex SQL queries to obtain metrics, business intelligence (BI) reports and analytical models.

- **End users:**
  Interact with the database through web or mobile forms and graphical interfaces, without needing to know SQL syntax.

---


{{< sesion n="5" h="2" tipo="t" >}}Integrity, concurrency, security, data models and languages{{< /sesion >}}

## 6. Integrity, concurrency and transactions

### 6.1 Integrity rules of the relational model

Integrity rules are semantic constraints defined in the schema to guarantee that the stored data is always accurate, valid and consistent:

1. **Entity integrity rule (primary key):**
   Every relational table must have a **primary key (PK)**. No attribute that forms part of it can be null (`NULL`) or repeated in several rows.

2. **Referential integrity rule (foreign key):**
   If a table $B$ contains a **foreign key (FK)** that refers to the primary key of a table $A$, any value stored in it must exist in the primary key of $A$. It may also be null (`NULL`) if participation is optional.

3. **Domain integrity rule:**
   All the values in a column must belong to the set allowed by the data type and meet the constraints that have been set (for example, `NOT NULL`, `CHECK (price > 0)` or `UNIQUE`).

{{< diagrama src="relational-model-keys.svg" caption="The relational model: tables, primary keys and foreign keys" >}}

```sql
-- Complete SQL DDL example with integrity rules
CREATE TABLE department (
    department_id INT PRIMARY KEY,
    dept_name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    salary DECIMAL(10,2) CHECK (salary >= 1080.00),
    department_id INT NOT NULL,
    CONSTRAINT fk_emp_dept FOREIGN KEY (department_id)
        REFERENCES department(department_id)
        ON DELETE RESTRICT ON UPDATE CASCADE
);
```

---

### 6.2 Concurrency control and read/write anomalies

When dozens or hundreds of users read and write the same database at once, the DBMS has to step in to avoid **concurrency anomalies**:

- **Lost update:**
  Transaction $T_1$ reads a record and then transaction $T_2$ reads the same record. $T_1$ modifies it and saves the changes; then $T_2$ saves its own change, based on its initial read, and **overwrites and cancels** $T_1$'s work.

- **Dirty read:**
  $T_1$ modifies a row but has not yet committed the changes (`COMMIT`) and $T_2$ reads the modified row. If an error then occurs and $T_1$ runs `ROLLBACK`, $T_2$ will have worked with data that never became part of the database.

- **Unrepeatable read:**
  $T_1$ reads a row. Then $T_2$ modifies or deletes it and runs `COMMIT`. If $T_1$ reads it again in the same session, it gets different values from the first read.

- **Phantom read:**
  $T_1$ runs a query that returns the rows meeting a condition (for example, `WHERE salary > 2000`). $T_2$ inserts a new row that also meets it and commits. If $T_1$ repeats the query, a "phantom" row appears.

---

### 6.3 Transactions and ACID properties

A **transaction** is a logical unit of work made of a set of SQL statements that must run as an atomic, indivisible block.

{{< diagrama src="acid-transactions.svg" caption="ACID properties of transactions" >}}

To guarantee reliability, every transactional DBMS must strictly comply with the four **ACID properties**:

- **A — Atomicity:**
  The "all or nothing" principle: either all the operations of the transaction run correctly, or the DBMS undoes them with `ROLLBACK` and leaves the database untouched.

- **C — Consistency:**
  The transaction takes the database from one valid, consistent state to another. No integrity rule can be broken during execution.

- **I — Isolation:**
  Concurrent transactions must not interfere with each other before they are committed. The result of running several at once must be the same as if they had run one after another.

- **D — Durability:**
  Once a transaction is committed (`COMMIT`), the changes become permanent in storage and survive even a power cut or an operating system failure.

#### Controlling transactions in practice with SQL

{{< sgbd "SQL Server / SQLite" >}}

```sql
-- Explicit start of a bank transaction
BEGIN TRANSACTION;

-- Step 1: take €500 from the source account
UPDATE account 
SET balance = balance - 500.00 
WHERE account_id = 101 AND balance >= 500.00;

-- Step 2: add €500 to the destination account
UPDATE account 
SET balance = balance + 500.00 
WHERE account_id = 202;

-- Safety check: if everything went well
COMMIT;

-- If there was a network failure or the balance was too low:
-- ROLLBACK;
```

> [!NOTE]
> How a transaction is **started** depends on the DBMS: `BEGIN TRANSACTION` (SQL Server), `START TRANSACTION` (MySQL/MariaDB) or `BEGIN` (PostgreSQL). **Oracle** has none of these commands: the transaction starts automatically with the first DML statement and ends with `COMMIT` or `ROLLBACK`. We will see it in unit 5.

> [!IMPORTANT]
> Before running `COMMIT`, the application must check that **both updates** affected one row. If either fails, `ROLLBACK` must be run: opening a transaction does not by itself validate the result of the operations.

---

## 7. Security, recovery and administration

### 7.1 Access control, authentication and encryption

The DBMS protects the confidentiality, availability and integrity of the data with multi-layer mechanisms:

- **Authentication:** Rigorous verification of users' identity by username and password, SSL/TLS digital certificates, access tokens or integration with LDAP/Active Directory directory services.
- **Authorisation and role-based access control (RBAC):** Definition of detailed privileges. Specific roles are created (for example, `sales_role` or `auditor_role`) and given permissions on particular tables or views (`GRANT SELECT, INSERT ON sales TO sales_role`).
- **Data encryption:**
  - *Encryption in transit:* Protects data travelling over the network between the application and the database using TLS/SSL.
  - *Encryption at rest (TDE - Transparent Data Encryption):* Encrypts the data files and logs on the hard disk so they cannot be read if someone physically steals the disk.

---

### 7.2 Storing passwords securely (hashing and salt)

> [!CAUTION]
> **Golden rule of database security:** user passwords must **NEVER** be stored in plain text or encrypted with reversible symmetric algorithms (such as AES or RSA), because they could be decrypted if the master key were exposed.

#### The right way to store passwords

1. **Use one-way cryptographic *hash* functions:** Use functions designed specifically for passwords, such as **Argon2id, bcrypt or PBKDF2**.
2. **Add a random *salt*:** Before computing the *hash*, the system generates a unique random string for each user and concatenates it with the password. This prevents the use of **rainbow tables** (tables of pre-computed passwords) and ensures that two users with the same password have different *hashes* in the database.

```text
User's password ("Secret123") + random salt ("x9$kL2")
                      │
                      ▼
       [ Specialised hash function: Argon2id ]
                      │
                      ▼
 Resulting hash: "$argon2id$v=19$m=65536,t=3,p=4$x9$kL2$..."
```

---

### 7.3 Backups, logs (WAL) and disaster recovery

A professional administration plan must combine several types of backup:

1. **Full backup:** A complete copy of the database and the metadata.
2. **Differential backup:** Saves only the data blocks changed since the last full backup.
3. **Incremental backup:** Saves only the changes made since the last backup, whether full or incremental.
4. **Journal logs and point-in-time recovery (PITR):** The DBMS continuously saves transaction logs (**Write-Ahead Log - WAL**). After a disaster, the last full backup is restored and the WAL records are applied to it in order, to recover the database up to the moment just before the failure.

> [!IMPORTANT]
> **Verification principle:** a backup is not reliable until its **full restore** has been tested regularly on an isolated test server.

---

## 8. Data models, architectures and languages

### 8.1 Data models

The **data model** defines how data and the relationships between data are represented (RA1.b). The main ones are:

- **Hierarchical:** the data forms a tree of parent-child records (for example, IBM's IMS). It is fast for fixed traversals, but rigid.
- **Network:** generalises the hierarchical model: a record can have several parents, linked by pointers (CODASYL).
- **Relational:** the data is organised in **tables** linked by keys and queried with SQL. It meets the ACID properties and is the dominant model (Oracle, PostgreSQL, MariaDB, SQL Server). It is the one studied in this module.
- **Object-relational and object-oriented:** they add user-defined types, inheritance and objects to tables (Oracle and PostgreSQL offer object-relational extensions).

> [!NOTE]
> The relational model requires a **schema defined in advance**. That is why relational databases are the natural choice for structured data that needs a lot of integrity, such as banking, ERP systems or EduGest's academic management.

---

### 8.2 Deployment topologies and architectures

{{< diagrama src="db-architectures.svg" caption="Database deployment architectures" >}}

1. **Centralised architecture:**
   The DBMS, the physical database and the applications live on a single server. It is common in legacy or test environments. The main drawback is that there is a single point of failure.

2. **Client-server architecture (two or three tiers):**
   Users run thin clients or web applications on their devices (tier 1). These applications connect over the network to an application server (tier 2), which queries the database server centrally (tier 3).

3. **Distributed architecture (replication and fragmentation):**
   The database is spread across several networked nodes in different locations. It can use **primary-replica replication** for read-heavy workloads and **horizontal fragmentation (*sharding*)** to spread large volumes of data.

---

{{% curiosidad titulo="SQL used to be called SEQUEL" %}}
The language was born at IBM in the 1970s under the name **SEQUEL** (*Structured English Query Language*). It is said to have been shortened to SQL because of a trademark conflict; that is why some people still pronounce it "sequel".
{{% /curiosidad %}}

### 8.3 The SQL standard: DDL, DML and DCL

**SQL (Structured Query Language)** is the universal standard for working with relational databases. It is organised into three functional subsets:

#### 1. DDL (*Data Definition Language*)

Used to create, modify or delete the structures and schemas of the database:

{{< sgbd "Generic SQL (MySQL / PostgreSQL)" >}}

```sql
CREATE TABLE product (
    product_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) CHECK (price > 0)
);

ALTER TABLE product ADD COLUMN stock INT DEFAULT 0;
DROP TABLE product;
```

> [!WARNING]
> This example uses generic types and syntax. In Oracle, the usual types are `NUMBER` and `VARCHAR2`, and `ALTER TABLE ... ADD` does not include the word `COLUMN`. You will see it in unit 3.

#### 2. DML (*Data Manipulation Language*)

Used to query, insert, modify and delete rows of data:

```sql
INSERT INTO product (product_id, name, price, stock) 
VALUES (1, 'Mechanical keyboard', 59.90, 25);

SELECT name, price FROM product WHERE price < 100.00 ORDER BY price ASC;

UPDATE product SET price = 49.90 WHERE product_id = 1;

DELETE FROM product WHERE stock = 0;
```

#### 3. DCL (*Data Control Language*)

Used to manage permissions and control user access:

```sql
GRANT SELECT, INSERT ON product TO sales_user;

REVOKE DELETE ON product FROM sales_user;
```

---


{{< sesion n="6" h="2" tipo="t" >}}Classification of DBMSs and location of the information{{< /sesion >}}

## 9. Classifying database management systems

There are hundreds of DBMSs. To choose one, you need to be able to **classify** them by criteria that reflect the needs of the project (RA1.f).

| Criterion | Type | Examples |
|---|---|---|
| **Data model** | Hierarchical, network, relational, object-relational | IMS (hierarchical), Oracle and PostgreSQL (object-relational), MySQL and SQL Server (relational) |
| **Number of users** | Single-user or multi-user | SQLite (embedded, one application) versus Oracle or SQL Server (thousands of sessions) |
| **Location of the data** | Centralised or distributed | A single MariaDB instance versus CockroachDB or Oracle RAC/Sharding |
| **Execution architecture** | Embedded (library inside the application) or client/server (separate process) | SQLite, H2 or DuckDB (embedded) versus MySQL or PostgreSQL (server) |
| **Licence** | Proprietary, free (*open source*) or dual licence | Oracle, SQL Server (proprietary, with free editions); PostgreSQL, MariaDB (free); MySQL (dual licence) |
| **Deployment model** | Local (*on-premises*) or in the cloud as a service (*DBaaS*) | Own installation versus Amazon RDS, Azure SQL Database, Oracle Autonomous Database |
| **Purpose** | Transactional (OLTP), analytical (OLAP), special-purpose (time series, search, vectors) | Oracle or PostgreSQL (OLTP), Snowflake or ClickHouse (OLAP), InfluxDB (time series), Elasticsearch (search) |

> [!TIP]
> The same product can belong to several categories. Oracle AI Database 26ai is relational, but it also stores JSON documents, graphs and vectors: it is **multi-model**. When comparing products, look at their **main use** and the guarantees they offer (transactions, scalability, licence).

### 9.1 How do you choose a DBMS?

Choosing a DBMS is a technical **and** an economic decision. These questions help to justify it:

1. **What is the data like?** Highly structured and related (relational) or with a variable structure (document).
2. **What guarantees do I need?** Strict ACID transactions (banking, enrolments) or availability with eventual consistency (social networks, catalogues).
3. **What volume and growth do I expect?** A few thousand rows or billions spread across several servers.
4. **What is the total cost?** Licences, support, hardware, cloud and team training.
5. **What does the team know and what does the client require?** Consider both the technology already in place and what the company can maintain.

---

## 10. Databases by location of the information

Depending on **where** the data is stored (RA1.c), a database can be:

- **Centralised:** all the data is on a single server or site. It is simple to administer, but the server is a **single point of failure** and its capacity is limited.
- **Distributed:** the data is spread across several networked **nodes**, often in different geographical locations. To the user it works as **a single logical database**: they do not need to know which node each piece of data is on. This property is called **location transparency**.


## 11. Summary and conclusions

- **DBMSs** successfully replaced traditional management with separate files by removing uncontrolled redundancy, guaranteeing consistency and decoupling the physical structure from the application code.
- File access methods have evolved from strictly **sequential** reading to **direct access** by computing the offset ($Position = N \times L$) and **indexed files** structured with B-trees.
- The **three-level ANSI/SPARC architecture** establishes logical and physical data independence and lets storage evolve without breaking existing applications.
- Data integrity is based on the **primary key (PK)**, **foreign key (FK)** and **domain constraint** rules.
- **ACID transactions** are the safeguard against concurrency anomalies and power failures in critical systems.
- DBMSs are **classified** by data model, number of users, location, architecture, licence, deployment and purpose. Choosing one is a technical and economic decision that has to be justified.

---

## 12. Worked exercises

### 1. Theory question: why a DBMS rather than files

**Question:** Explain two fundamental reasons why a banking application cannot store its data directly in flat `.dat` files.
{{% details title="Explained solution" %}}
1. *No concurrency control or transactions (ACID):* If two customers withdraw money from the same account at the same time using flat files, the *lost update* anomaly would occur. If the server loses power while writing, the file could be corrupted and there would be no way to `ROLLBACK`.
2. *No centralised integrity rules:* With flat files, the check that the balance cannot be negative has to be programmed by hand in every application. If a new program is written and this check is forgotten, the database is exposed to inconsistencies that are hard to fix.
{{% /details %}}

---

### 2. Practical exercise: computing the physical offset

**Task:** A random-access data file stores customer records with a fixed length of $180\text{ bytes}$ per record (indexed from record $0$).

- a) Compute the exact byte where record number 15 starts.
- b) Show the formula used and explain which technical requirement is essential for this calculation to be valid.

{{% details title="Step-by-step solution" %}}
- a) **Computing the offset:**
  $$Byte\_Position = N \times L$$
  $$Byte\_Position = 15 \times 180 = 2700\text{ bytes}$$
  *Record number 15 starts exactly at byte 2700 of the file.*

- b) **Technical requirement:** it is essential that **all the records in the file have exactly the same fixed length ($L = 180\text{ bytes}$)**. If even one record had a variable length, the formula would not work and the head would read corrupt bytes.
{{% /details %}}

---

### 3. Analysing independence in ANSI/SPARC

**Question:** If a database administrator (DBA) creates a new B-Tree index on the `email` column to speed up queries:

- Which level of the ANSI/SPARC architecture is modified?
- Do the `SELECT` statements of the web applications that query by email have to be rewritten? Which independence principle is met?

{{% details title="Explained solution" %}}
- The **internal level (physical schema)** is modified by adding a new access structure on disk.
- **No** SQL statement has to be rewritten. The queries stay exactly the same (`SELECT * FROM app_user WHERE email = ...`). The query optimiser will detect the new index automatically and use it. This demonstrates the principle of **physical data independence**.
{{% /details %}}

---

## 13. Self-assessment

Answer the questions and press the check button. Each answer includes an explanation.

{{< quiz >}}
- q: "An academy keeps its students in one spreadsheet and its invoices in another, and copies each student's name and address into every invoice. Which problem of file systems occurs **directly**?"
  options: ["Lack of physical independence", "Data redundancy and inconsistency", "Record locking", "Vertical fragmentation"]
  answer: 1
  explain: "Because the name and address are repeated in several files, a change of address means updating every copy. If one is forgotten, the data becomes **inconsistent**."
- q: "A DBA creates an index on the `email` column. The applications keep working without changes. Which property makes this possible?"
  options: ["Logical independence", "Atomicity", "Physical independence", "Location transparency"]
  answer: 2
  explain: "The index is a change at the **internal level** of the ANSI/SPARC architecture. The fact that the applications do not change shows physical independence."
- q: "Which DBMS module decides **how** a query is run, for example whether it uses an index or scans the whole table?"
  options: ["The transaction manager", "The query optimiser", "The data dictionary", "The backup manager"]
  answer: 1
  explain: "The **optimiser** generates several possible execution plans and chooses the one with the lowest estimated cost. You will study it in unit 4."
- q: "SQLite is integrated as a library inside the application and needs no server process. How is it classified by architecture?"
  options: ["Distributed DBMS", "Embedded DBMS", "Document DBMS", "OLAP data warehouse"]
  answer: 1
  explain: "An **embedded** DBMS runs inside the application's process. It is common in mobile and desktop applications."
{{< /quiz >}}

## References

- Silberschatz, A., Korth, H. F. and Sudarshan, S. *Database System Concepts*. McGraw-Hill.
