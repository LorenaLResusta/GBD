---
title: "Theory"
weight: 10
bookToc: true
---

# Unit 6 · Backups, data import and export

## Unit overview

So far we have built, queried and programmed a database. One question is missing, the one everybody remembers on the day something fails: **what happens if we lose the data?** A broken disk, a `DELETE` without `WHERE`, ransomware or a container deleted by mistake all have the same effect: the information disappears. The only defence is to have made **backups** and to **have checked that they can be restored**.

This unit covers **RA6** of the module: *carry out information assurance tasks, analysing them and applying safeguarding and transfer mechanisms*. We will work on EduGest with the tools of **Oracle AI Database 26ai Free** (Data Pump, SQL\*Loader, SQLcl, SQL Developer). For transfer between DBMSs we will use **PostgreSQL 17** as the target.

{{< ra "RA6:a,b,c,d,e,f,g,h" >}}

### Learning objectives

When you finish this part you will be able to:

- Tell apart the types of backup (logical and physical, full, incremental and differential, cold and hot) and choose a strategy according to the acceptable recovery time and data loss (RA6.a).
- Make and restore a logical backup of an Oracle schema with Data Pump (RA6.b, RA6.c).
- Identify the import and export tools of each DBMS (RA6.d).
- Export data to CSV, JSON and SQL scripts (RA6.e) and import files with SQL\*Loader and SQL Developer (RA6.f).
- Read error messages and log files (`.log`, `.bad`) to find the cause of a failure (RA6.g).
- Transfer information between two different DBMSs (Oracle and PostgreSQL), taking care of types, dates, nulls and encoding (RA6.h).

### Scheduling

The unit takes **25 classroom hours** (12 of theory and 13 of practice).

{{< sesiones unidad="T6" horas="25" >}}
items:
  - {h: 3, tipo: T, t: "Backups: types, strategy and tools", ref: "§1 and §2"}
  - {h: 3, tipo: T, t: "Logical backup with Data Pump", ref: "§3"}
  - {h: 5, tipo: P, t: "Logical backup of EduGest and restore", ref: "Practical 6.1"}
  - {h: 3, tipo: T, t: "Importing and exporting data", ref: "§4"}
  - {h: 3, tipo: P, t: "Exporting data to CSV, JSON and SQL", ref: "Practical 6.2"}
  - {h: 3, tipo: P, t: "Importing with SQL*Loader and reading the errors", ref: "Practical 6.3"}
  - {h: 3, tipo: T, t: "Transfer between DBMSs and error logs", ref: "§5 and §6"}
  - {h: 2, tipo: P, t: "From Oracle to PostgreSQL", ref: "Practical 6.4"}
autonomo:
  - "Challenge 6.5 (backup plan and disaster drill)"
  - "EduGest project · Unit 6 (information assurance)"
  - "Worked exercises and self-assessment"
{{< /sesiones >}}

> [!IMPORTANT]
> A backup **that has never been restored is not a backup: it is a hope**. Every practical in this part has a *restore and check* step. Don't skip it.

---

{{< sesion n="1" h="3" tipo="t" >}}Backups: types, strategy and tools{{< /sesion >}}

## 1. Why and how backups are made

### 1.1 What can go wrong

| Cause | Example in EduGest | What prevents it |
|---|---|---|
| Human error | A `DELETE FROM enrolment;` without `WHERE` and with `COMMIT` | Recent backup; auditing; least privilege |
| Hardware failure | The disk holding the `oracle-data` volume breaks | Backup on **another** device |
| Software failure | An update corrupts the container | Backup taken before the update |
| Attack | Ransomware that encrypts the server | Backup disconnected from the network |
| Disaster | Fire or theft of the equipment | Backup outside the building or in the cloud |

### 1.2 Two numbers that rule: RPO and RTO

- **RPO** (*Recovery Point Objective*): how much data we can afford to lose, measured in time. If we back up every night, the RPO is up to 24 hours.
- **RTO** (*Recovery Time Objective*): how long we can be without service while we restore.

> [!TIP]
> Before choosing tools, ask the "client" how much an hour of downtime costs and how much information they can lose. A school office recording marks during assessment needs a much lower RPO than the repository of teaching plans.

### 1.3 Classifying backups

| Criterion | Types | Idea |
|---|---|---|
| **What is copied** | Logical / Physical | A **logical** backup stores objects and data as statements or rows (`CREATE TABLE`, `INSERT`...). A **physical** one copies the database files as they are. |
| **How much is copied** | Full / Incremental / Differential | A **full** backup copies everything. An **incremental** one copies what changed since the last backup (of any type). A **differential** one copies what changed since the last full backup. |
| **State of the service** | Cold / Hot | In a **cold** backup the database is stopped. In a **hot** one it keeps running while it is copied. |

To restore an incremental backup you need the full one and **all** the intermediate incrementals. For a differential, the full one and the last differential. That is why incrementals take less space but longer to restore.

### 1.4 The 3-2-1 rule

> [!IMPORTANT]
> **3** copies of the data, on **2** different types of media, with **1** copy away from the original site. And a fourth common-sense rule: **encrypt** backups that leave the organisation, because they contain personal data.

## 2. Backup tools

| DBMS | Tool | Type | When to use it |
|---|---|---|---|
| Oracle | **Data Pump** (`expdp` / `impdp`) | Logical | Copying or moving a schema or some tables; working across different machines |
| Oracle | **RMAN** (*Recovery Manager*) | Physical | Full and incremental backups of the whole database |
| Oracle | Cold copy of the volume | Physical | Classroom environments: stop the container and copy the volume |
| Oracle | **SQL Developer** (*Tools → Database Export*) | Logical (wizard) | Generating DDL and data scripts with a graphical interface |

> [!NOTE]
> **RMAN** is Oracle's professional physical backup tool (`rman target /` and commands such as `BACKUP DATABASE`). It works very differently depending on whether the database is in `ARCHIVELOG` or `NOARCHIVELOG` mode: without archiving it only allows backups with the database mounted but closed. We won't use it in the classroom container; we will work with **Data Pump**, which is logical and works with the database open.

### 2.1 Cold copy of the container

It is the simplest backup and helps you understand what a physical backup is: the service is **stopped** so that the files are consistent, and they are copied.

```bash
docker stop oracle26ai
docker run --rm -v oracle-data:/data -v "$PWD":/backup busybox \
       tar czf /backup/oracle-data_$(date +%Y%m%d).tgz -C /data .
docker start oracle26ai
```

{{< sgbd "Docker" >}} The `oracle-data` volume is mounted in an auxiliary container that compresses it into the current folder. To restore, you do the reverse operation on an empty volume. Drawback: the service is **stopped** while it is copied.

{{< sesion n="2" h="3" tipo="t" >}}Logical backup with Data Pump{{< /sesion >}}

## 3. Logical backup with Data Pump (Oracle)

**Data Pump** is made up of two programs that run on the **server**: `expdp` (export) and `impdp` (import). They write to an Oracle **directory** (a `DIRECTORY` object that points to a folder on the server), and produce a `.dmp` dump file and a `.log` log file.

### 3.1 Preparing the directory

{{< sgbd "Oracle 26ai" >}} Connected as `SYSTEM` to `FREEPDB1`:

```sql
SELECT directory_name, directory_path
FROM   dba_directories
WHERE  directory_name = 'DATA_PUMP_DIR';
```

`DATA_PUMP_DIR` is Data Pump's default directory. Note down the path: that is where the files will appear. If it didn't exist, create it with `CREATE DIRECTORY backup_dir AS '/server/path';` (the folder must exist and be writable by the `oracle` user).

### 3.2 Exporting a schema

```bash
docker exec -it oracle26ai expdp system/Oracle_2026@//localhost:1521/FREEPDB1 \
  schemas=EDUGEST directory=DATA_PUMP_DIR \
  dumpfile=edugest_%U.dmp logfile=edugest_exp.log
```

Each parameter has a reason:

| Parameter | Meaning |
|---|---|
| `schemas=EDUGEST` | Schema mode: exports all the objects of the `EDUGEST` user |
| `directory=` | `DIRECTORY` object where the files are written |
| `dumpfile=edugest_%U.dmp` | Name of the dump; `%U` generates `01`, `02`... if there are several files |
| `logfile=` | File with the log of the operation |
| `content=metadata_only` | (optional) Structures only, no data |
| `tables=STUDENT,ENROLMENT` | (optional) Table mode instead of schema mode |
| `query=STUDENT:"WHERE group_code='1DAM'"` | (optional) Export only some rows |
| `parfile=backup.par` | (optional) Store the parameters in a file |

At the end a line like `Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed` must appear. If `completed with N error(s)` appears, **you have to read the log**.

### 3.3 Getting the backup out of the container

The backup is useless if it is on the same disk as the database it protects:

```bash
docker cp oracle26ai:/opt/oracle/admin/FREE/dpdump/<noted-path>/edugest_01.dmp ./backups/
docker cp oracle26ai:/opt/oracle/admin/FREE/dpdump/<noted-path>/edugest_exp.log ./backups/
```

### 3.4 Importing and restoring

`impdp` is the reverse path. The `remap_schema` option lets you restore into another user, which is the safe way to **test** a backup without touching the real data:

```sql
-- As SYSTEM: test user for the restore
CREATE USER edugest_copy IDENTIFIED BY "Copy_2026"
  DEFAULT TABLESPACE users QUOTA UNLIMITED ON users;
GRANT CREATE SESSION, CREATE TABLE, CREATE SEQUENCE TO edugest_copy;
```

```bash
docker exec -it oracle26ai impdp system/Oracle_2026@//localhost:1521/FREEPDB1 \
  directory=DATA_PUMP_DIR dumpfile=edugest_%U.dmp logfile=edugest_imp.log \
  remap_schema=EDUGEST:EDUGEST_COPY
```

| Useful option | Effect |
|---|---|
| `table_exists_action=REPLACE` | If the table already exists: `SKIP` (default), `APPEND`, `TRUNCATE` or `REPLACE` |
| `remap_tablespace=` | Changes the target tablespace |
| `include=TABLE:"IN ('STUDENT')"` | Import only some objects |
| `sqlfile=structure.sql` | Doesn't import: writes to a file the DDL it would run |

### 3.5 Checking the restore

Restoring doesn't end when `impdp` says *completed*. You check that the data match:

```sql
SELECT 'STUDENT' AS table_name, COUNT(*) FROM edugest.student
UNION ALL SELECT 'STUDENT_COPY', COUNT(*) FROM edugest_copy.student
UNION ALL SELECT 'ENROLMENT', COUNT(*) FROM edugest.enrolment
UNION ALL SELECT 'ENROLMENT_COPY', COUNT(*) FROM edugest_copy.enrolment;

-- Rows that are in the original and not in the copy (must return 0 rows)
SELECT * FROM edugest.student
MINUS
SELECT * FROM edugest_copy.student;
```

{{< sesion n="4" h="3" tipo="t" >}}Importing and exporting data{{< /sesion >}}

## 4. Importing and exporting data

A backup is for restoring the **same** DBMS. Data **export** and **import** are for exchanging information with other applications and other DBMSs, using text formats.

### 4.1 Formats

| Format | Advantages | Watch out for |
|---|---|---|
| **CSV** | Universal; any spreadsheet opens it | Separator (`,` or `;`), quotes, line breaks inside fields, dates, decimals (`.` or `,`) |
| **JSON** | Keeps nested structure | Few types: dates are text; `NULL`s are written as `null` or omitted |
| **SQL script** | Runs on the same DBMS or a similar one | Each DBMS's own dialect |
| **XML** | Exchange between enterprise systems | Verbose |

### 4.2 Exporting in Oracle

With **SQLcl** or the SQL Developer console you can change the output format of a query:

```sql
SET SQLFORMAT csv
SPOOL students.csv
SELECT student_number, name, surnames, group_code FROM student ORDER BY student_number;
SPOOL OFF
SET SQLFORMAT default
```

{{< sgbd "SQLcl" >}} `SQLFORMAT` accepts `csv`, `json`, `xml`, `insert` (generates `INSERT` statements) and others. `SPOOL` writes the result to a file. With SQL Developer's **graphical wizard**: right-click on a table → *Export*, and choose the format, columns and destination.

You can also generate JSON from tables with Oracle's SQL/JSON functions (`JSON_OBJECT`, `JSON_ARRAYAGG`).

### 4.3 Importing in Oracle with SQL\*Loader

**SQL\*Loader** (`sqlldr`) loads text files into tables. It needs a **control file** that says where the data are and how to map them:

```text
-- load_students.ctl
LOAD DATA
CHARACTERSET UTF8
INFILE 'new_students.csv'
APPEND
INTO TABLE student_load
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
TRAILING NULLCOLS
(student_number, name, surnames, group_code)
```

```bash
sqlldr userid=edugest/Edugest_2026@//localhost:1521/FREEPDB1 \
       control=load_students.ctl log=load.log bad=load.bad
```

| File | Contents |
|---|---|
| `.log` | Summary: rows read, loaded, rejected, errors |
| `.bad` | The rows **rejected** by the database (for example, they violate a constraint) |
| `.dsc` | (if requested with `discard=`) Rows discarded by a `WHEN` condition |

`APPEND` adds rows; `TRUNCATE` empties the table before loading; `INSERT` requires the table to be empty.

> [!NOTE]
> In class we will also use SQL Developer's **import wizard** (right-click on the table → *Import Data*), which produces the same kind of load without writing the control file. Wizards help, but you have to understand what they do: you need to be able to read their messages.

{{< sesion n="7" h="3" tipo="t" >}}Transfer between DBMSs and error logs{{< /sesion >}}

## 5. Transferring information between DBMSs

Moving data from Oracle to another DBMS (PostgreSQL, MariaDB, SQL Server) or to a spreadsheet is a common task. The process always has the same steps:

1. **Source:** define which data are transferred (query).
2. **Transformation:** adapt types, dates, nulls and structure to the target.
3. **Export** to an intermediate format (CSV or JSON).
4. **Import** into the target.
5. **Verification:** compare counts and review a sample.

| Aspect | What can go wrong | How to avoid it |
|---|---|---|
| **Encoding** | `Ramón` turns into `RamÃ³n` | Export and import in **UTF-8** |
| **Dates** | `14/03/2007` is read as `03/14/...` | Use the ISO 8601 format: `2007-03-14` |
| **Decimals** | `4,75` is not a number in a CSV with comma as separator | Use a decimal point or the `;` separator |
| **Nulls** | An empty string is not the same as `NULL` | Decide how they are represented and check when importing |
| **Data types** | `NUMBER`, `VARCHAR2` or `DATE` don't exist with that name in the target | Map the types beforehand (`NUMBER`→`NUMERIC`, `VARCHAR2`→`VARCHAR`, `DATE`→`DATE` or `TIMESTAMP`) |
| **Foreign keys** | The target doesn't validate integrity | Validate with queries after importing |

## 6. Error messages and log files

Learning to read logs is the difference between solving a failure in five minutes or in five hours.

### 6.1 Method

1. **Read the whole log**, not just the last line.
2. Look for the **first** error: the following ones are usually a consequence.
3. Note down the **code** (`ORA-39002`, `SQL*Loader-500`...) and the text.
4. Look up the code in the official documentation ([Oracle Error Help](https://docs.oracle.com/en/error-help/db/)).
5. Fix **one** thing and repeat.

### 6.2 Common errors in backups and imports

| Message | Usual cause | Fix |
|---|---|---|
| `ORA-39002: invalid operation` / `ORA-39070: Unable to open the log file` | The directory doesn't exist or the user cannot write to it | Check `DBA_DIRECTORIES` and permissions |
| `ORA-39087: directory name DATA_PUMP_DIR is invalid` | The `DIRECTORY` object doesn't exist in the PDB | Create it or connect to `FREEPDB1` |
| `ORA-31655: no data or metadata objects selected for job` | The filter (`schemas`, `include`) matches nothing | Check upper case and names |
| `ORA-31684: Object type USER:"EDUGEST_COPY" already exists` | The target user already exists | It is a warning; you can ignore it if it is expected |
| `ORA-39151: Table "X"."Y" exists. All dependent metadata and data will be skipped` | The table already exists in the target | `table_exists_action=REPLACE` or `TRUNCATE` |
| `ORA-00001: unique constraint ... violated` (in `sqlldr`) | Duplicate key in the file | Check the `.bad` |
| `ORA-01722: invalid number` | Text where a number was expected | Check separators and decimals |
| `SQL*Loader-350: Syntax error` | Error in the `.ctl` file | Check commas, brackets and column names |

### 6.3 Other log files

- Oracle's **alert log** (`alert_FREE.log`): instance events. In the container, `docker logs oracle26ai` shows the startup.
- **Data Pump job history**: `SELECT owner_name, job_name, state FROM dba_datapump_jobs;`

## 7. Common errors

| Error | Consequence | Prevention |
|---|---|---|
| Storing the backup on the same disk/container | Everything is lost at once | 3-2-1 rule |
| Never testing the restore | The backup is useless when it is needed | Regular drill on another schema |
| Exporting without `UTF-8` | Corrupted characters | Set the encoding |
| Leaving unencrypted backups on a USB stick | Data leak | Encrypt and limit access |
| Restoring over the real data | Whatever happened since the backup is lost | Restore into another schema first |
| Not recording which backup is which | Nobody knows which one to restore | Names with dates and documentation |

## 8. Good practices

- Automate backups (a scheduled script) and **review the logs**.
- Name files with date and contents: `edugest_20271105_full.dmp`.
- Document the restore procedure step by step and test it.
- Keep several generations of backups, not just the latest.

## 9. Summary

- A backup is chosen according to the **RPO** and **RTO**; the **3-2-1** rule guides where it is stored.
- **Data Pump** makes logical backups of Oracle schemas; **RMAN** makes physical backups.
- Import and export use **CSV**, **JSON** or **SQL**: take care of encoding, dates, decimals and nulls.
- **SQL\*Loader** loads files with a control file and produces `.log` and `.bad`.
- Transferring between DBMSs = export → transform → import → **verify**.
- The **logs** tell you the cause: read the first error.

## 10. Self-assessment

{{< quiz >}}
- q: "You make a full backup on Sunday and an incremental one every night. On Thursday the server is lost. What do you need to restore?"
  options: ["Only Wednesday's backup", "Sunday's full backup and all the incrementals up to Wednesday", "Only Sunday's full backup", "Only the most recent incremental"]
  answer: 1
  explain: "Each incremental stores the changes since the previous backup, so they are all applied in order on top of the full one."
- q: "If an application's RPO is 1 hour, which of these strategies works?"
  options: ["A full backup every night", "A weekly backup", "Frequent backups (at least every hour) or continuous archiving", "None, the RPO doesn't affect the strategy"]
  answer: 2
  explain: "The RPO is the acceptable data loss. With 1 hour you have to back up at least every hour."
- q: "What does `impdp ... remap_schema=EDUGEST:EDUGEST_COPY` do?"
  options: ["Deletes EDUGEST and creates EDUGEST_COPY", "Imports the objects in the dump into the EDUGEST_COPY schema instead of EDUGEST", "Changes the user's password", "Exports EDUGEST_COPY"]
  answer: 1
  explain: "It lets you restore into another user, which is the safe way to test a backup without touching the real data."
- q: "After a SQL*Loader load, where do you look for the rows the database rejected?"
  options: ["In the `.log` file only", "In the `.bad` file", "In the alert log", "In the target table"]
  answer: 1
  explain: "The `.bad` contains the rejected rows; the `.log` explains why."
- q: "You export a CSV from Oracle and when you import it into another DBMS `Ramón` shows up as `RamÃ³n`. What is the most likely cause?"
  options: ["A primary key error", "An encoding difference (UTF-8 versus another one)", "An RPO problem", "Lack of privileges"]
  answer: 1
  explain: "It is the typical symptom of reading a UTF-8 file as if it had another encoding."
- q: "Which backup is **physical**?"
  options: ["A Data Pump `.dmp` dump", "A screenshot of the schema", "Copying the data volume with the service stopped", "An exported CSV"]
  answer: 2
  explain: "A physical backup copies the database files; the others are logical (objects and data)."
{{< /quiz >}}

## References

- [Oracle AI Database 26ai: Utilities, *Oracle Data Pump*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/) — `expdp`, `impdp` and their parameters.
- [Oracle AI Database 26ai: Utilities, *SQL\*Loader*](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/) — control file, `.log` and `.bad`.
- [Oracle AI Database 26ai: Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/) — RMAN and backup strategies.
- [Oracle SQLcl: documentation](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/) — `SET SQLFORMAT`, `SPOOL`.
- [Oracle Database Error Help](https://docs.oracle.com/en/error-help/db/).
- [Royal Decree 1629/2009, of 30 October (module 0372 Database Management)](https://www.boe.es/eli/es/rd/2009/10/30/1629) (Spanish).
