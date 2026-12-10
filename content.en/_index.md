---
title: "Databases"
bookToc: true
---

# Database Management · Module 0372

Notes for the vocational module **0372. Database Management** (*Gestión de bases de datos*), taught in the **first year** of the Spanish higher vocational qualification **Network Computer Systems Administration (ASIR)**. Academic year **2026/27**.

| Feature | Value |
|---|---|
| **Curriculum reference** | Real Decreto 1629/2009, of 30 October (ASIR qualification and minimum teaching content) |
| **Length** | 160 classroom hours (5 a week) · the Royal Decree sets a minimum of 105 hours |
| **Learning outcomes** | 6 (LO1 to LO6) with 47 assessment criteria |
| **Relational DBMS** | Oracle AI Database 26ai Free (23.26) |
| **Common project** | [EduGest: managing a school](/guia/proyecto-edugest) |

> [!NOTE]
> **About this English version.** The original notes are in Spanish. In this version table and column names are in English (for example `STUDENT`, `birth_date`). Data values (names of people, modules, towns) stay as in the original Spanish school. The [identifier glossary](/guia/glosario) lists every equivalence. Units not yet translated are available in Spanish from the language menu.

> [!NOTE]
> These notes are **not a SQL manual**. They are organised so that you reach the official learning outcomes of the module, and they follow the full life cycle of a database:
> **analysis → conceptual model → logical model → normalisation → physical design → queries → modification → scripts → backups, import and export.**

## The database work cycle

```mermaid
flowchart LR
    A[Requirements] --> B[Logical design<br/>Unit 2]
    B --> C[Physical design<br/>Unit 3]
    C --> D[Queries<br/>Unit 4]
    D --> E[Modification<br/>Unit 5]
    E --> F[Backups and import<br/>Unit 6]
    S[DBMS<br/>Unit 1] -.-> B
```

## Course guide 2026/27

The module has **160 classroom hours** (5 hours a week, one per teaching day) between **9 September 2026** and **24 May 2027**. It is organised in **6 units, one per learning outcome (LO)**: unit 1 covers LO1, unit 2 covers LO2, and so on up to unit 6 and LO6.

| Unit | LO | Learning outcome (summary) | Hours | From | To |
|---|---|---|:-:|---|---|
| [Unit 1](/tema1-introduccion) · Storage systems and DBMSs | **LO1** | Elements of databases and usefulness of management systems | 19 | 09/09/2026 | 05/10/2026 |
| [Unit 2](/tema2-diseno-logico) · Logical database design | **LO2** | Designing normalised logical models from E/R diagrams | 29 | 06/10/2026 | 17/11/2026 |
| [Unit 3](/tema3-diseno-fisico) · Physical design (DDL) | **LO3** | Physical design with wizards, graphical tools and DDL | 29 | 18/11/2026 | 19/01/2027 |
| | | *1st term test and review* | 3 | 11/12/2026 | 15/12/2026 |
| [Unit 4](/tema4-consultas) · Queries | **LO4** | Querying information with SQL | 23 | 20/01/2027 | 24/02/2027 |
| | | *2nd term test and review* | 3 | 08/02/2027 | 10/02/2027 |
| [Unit 5](/tema5-modificacion) · Modifying information | **LO5** | Modifying information, transactions and scripts | 26 | 25/02/2027 | 14/04/2027 |
| [Unit 6](/tema6-aseguramiento) · Information assurance | **LO6** | Backups, data import, export and transfer | 25 | 15/04/2027 | 19/05/2027 |
| | | *3rd term and final test and review* | 3 | 20/05/2027 | 24/05/2027 |
| | | **Total** | **160** | | |

> [!NOTE]
> Royal Decree 1629/2009 sets **105 hours** as the minimum for the module; the Valencian Community curriculum extends it to **160 hours** (5 a week in the first year of ASIR). Every assessment criterion is covered in the units. The hours are a guide and can be adjusted to each group.

{{< calendario >}}

### How the plan was built

- **One unit per LO.** Each learning outcome has its own unit, so each LO is assessed when its unit ends. The hours of each unit are proportional to the number of assessment criteria in its LO (151 teaching hours for 47 criteria, about 3.2 hours per criterion).
- **Terms.** By the 1st term LO1 and LO2 are complete; by the 2nd, LO3; by the 3rd, LO4, LO5 and LO6.
- **Theory and practice in the same unit.** Each theory page includes a *schedule* that splits the sessions into theory (T) and practice (P). In units with several parts, the parts add up to the hours of the unit.
- **Guided practice in class, independent practice outside it.** Guided practicals and the EduGest project task are done in class. Independent practicals and challenges are personal work, and questions are dealt with in the practice sessions.
- **Tests.** Each term sets aside 3 hours for the test and its review.
- **One teaching day is one hour.** Public holidays and non-teaching days do not count. Lost days are made up by trimming the practice sessions of the latest unit.

> [!CAUTION]
> **Provisional plan.** The dates come from the provisional 2026/27 school calendar and have not yet been adjusted to the real ASIR timetable. When the final timetable is set, `data/planificacion.json` and each unit's *schedule* must be reviewed; the table and calendar update themselves and the build fails if a unit's hours stop adding up.

## Units

Each unit has **theory** pages (concepts, examples and self-assessment) and **practicals** pages (guided, independent, challenges and the EduGest project task), numbered with the unit number (practical 4.3 = unit 4).

<div class="bd-cards">
  <div class="bd-card"><span class="bd-card-ra">LO1</span><h3>Unit 1 · Storage systems and DBMSs</h3><p>Files versus databases, the architecture and functions of a DBMS, and how management systems are classified.</p><div class="bd-card-links"><a href="tema1-introduccion/">Open the unit</a></div></div>
  <div class="bd-card"><span class="bd-card-ra">LO2</span><h3>Unit 2 · Logical database design</h3><p>The entity/relationship model, the relational model and normalisation.</p><div class="bd-card-links"><a href="tema2-diseno-logico/">Open the unit</a></div></div>
  <div class="bd-card"><span class="bd-card-ra">LO3</span><h3>Unit 3 · Physical design (DDL)</h3><p>DDL in Oracle: tables, types, constraints, sequences, indexes and the data dictionary.</p><div class="bd-card-links"><a href="tema3-diseno-fisico/">Open the unit</a></div></div>
  <div class="bd-card"><span class="bd-card-ra">LO4</span><h3>Unit 4 · Queries</h3><p>SELECT, row functions, grouping, joins, subqueries and execution plans.</p><div class="bd-card-links"><a href="tema4-consultas/">Open the unit</a></div></div>
  <div class="bd-card"><span class="bd-card-ra">LO5</span><h3>Unit 5 · Modifying information</h3><p>INSERT, UPDATE, DELETE, MERGE, transactions, locks, integrity and scripts.</p><div class="bd-card-links"><a href="tema5-modificacion/">Open the unit</a></div></div>
  <div class="bd-card"><span class="bd-card-ra">LO6</span><h3>Unit 6 · Information assurance</h3><p>Backups, importing and exporting data, and transfer between management systems.</p><div class="bd-card-links"><a href="tema6-aseguramiento/">Open the unit</a></div></div>
</div>

## How to read these notes

The notes use coloured boxes to highlight information:

> [!TIP]
> **Tip.** A more convenient or professional way of doing something.

> [!WARNING]
> **Watch out.** A common mistake or something that can cause problems.

> [!IMPORTANT]
> **Key.** A concept that is essential for the learning outcome.

> [!CAUTION]
> **Danger.** An operation that can destroy or expose data.

{{% details title="Hint (expand me)" %}}
Hints and **solutions** to the exercises are folded. Try to solve the exercise before opening them.
{{% /details %}}

Code snippets always say which system they belong to, for example {{< sgbd "Oracle 26ai" >}}, {{< sgbd "PostgreSQL 17" >}} or {{< sgbd "Standard SQL" >}}.

See also the [module guide](/guia): the EduGest project, setting up the environment and the conventions used in the practicals.

## Sources

- [Real Decreto 1629/2009, of 30 October](https://www.boe.es/eli/es/rd/2009/10/30/1629) (in Spanish), which establishes the qualification of Higher Technician in Network Computer Systems Administration.
- [Oracle AI Database 26ai documentation](https://docs.oracle.com/en/database/oracle/oracle-database/26/).
- [PostgreSQL documentation](https://www.postgresql.org/docs/).
