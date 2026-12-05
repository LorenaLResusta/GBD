---
title: "Learning outcomes and assessment criteria"
weight: 1
---

# Learning outcomes and assessment criteria

The module **0372. Database Management** (first year of Network Computer Systems Administration, ASIR) is governed by **Royal Decree 1629/2009, of 30 October**, which establishes the qualification and its minimum teaching content. The module has **6 learning outcomes (LO)** with **47 assessment criteria (AC)**. These notes are taught in **160 classroom hours** (5 a week): the decree sets a minimum of 105 hours, and the Valencian Community curriculum extends the module to 160.

> [!IMPORTANT]
> A **learning outcome** describes what you will be able to do when you finish the module. An **assessment criterion** is a specific piece of evidence showing that you have achieved it. Every unit, practical and exercise in these notes says which criteria it works on.

> [!NOTE]
> The codes RA (*resultado de aprendizaje*) and CE (*criterio de evaluación*) are kept as in the official Spanish text, so RA2.h is criterion h of learning outcome 2. The English wording is an unofficial translation.

## Hours per learning outcome

The module is organised in **6 units, one per LO** (unit 1 covers RA1, unit 2 covers RA2, and so on up to unit 6 and RA6). All the content of the units matches the assessment criteria of RD 1629/2009.

| LO | Learning outcome | Unit | Hours |
|---|---|---|:-:|
| **RA1** | Recognises the elements of databases, analysing their functions and assessing the usefulness of database management systems. | [Unit 1](/tema1-introduccion) | 19 |
| **RA2** | Designs normalised logical models by interpreting entity/relationship diagrams. | [Unit 2](/tema2-diseno-logico) | 29 |
| **RA3** | Carries out the physical design of databases using wizards, graphical tools and the data definition language. | [Unit 3](/tema3-diseno-fisico) | 29 |
| **RA4** | Queries the stored information using wizards, graphical tools and the data manipulation language. | [Unit 4](/tema4-consultas) | 23 |
| **RA5** | Modifies the stored information using wizards, graphical tools and the data manipulation language. | [Unit 5](/tema5-modificacion) | 26 |
| **RA6** | Carries out information assurance tasks, analysing them and applying safeguarding and transfer mechanisms. | [Unit 6](/tema6-aseguramiento) | 25 |
| | *Assessment tests (3 × 3 h)* | | 9 |
| | **Total** | | **160** |

```mermaid
flowchart LR
    T1["Unit 1 · RA1<br/>Database elements and DBMS"] --> T2
    T2["Unit 2 · RA2<br/>Normalised logical design"] --> T3
    T3["Unit 3 · RA3<br/>Physical design (DDL)"] --> T4
    T4["Unit 4 · RA4<br/>Queries"] --> T5
    T5["Unit 5 · RA5<br/>Modification, transactions and scripts"] --> T6
    T6["Unit 6 · RA6<br/>Security: backups, import and export"]
```

## Assessment criteria by learning outcome

The last column shows the unit where each criterion is worked on.

## RA1. Recognises the elements of databases, analysing their functions and assessing the usefulness of database management systems.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA1.a | The different logical storage systems and their functions have been analysed. | [Unit 1](/tema1-introduccion) |
| RA1.b | The different types of databases have been identified according to the data model used. | [Unit 1](/tema1-introduccion) |
| RA1.c | The different types of databases have been identified according to where the information is located. | [Unit 1](/tema1-introduccion) |
| RA1.d | The usefulness of a database management system has been recognised. | [Unit 1](/tema1-introduccion) |
| RA1.e | The function of each element of a database management system has been described. | [Unit 1](/tema1-introduccion) |
| RA1.f | Database management systems have been classified. | [Unit 1](/tema1-introduccion) |

## RA2. Designs normalised logical models by interpreting entity/relationship diagrams.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA2.a | The meaning of the symbols used in entity/relationship diagrams has been identified. | [Unit 2](/tema2-diseno-logico) |
| RA2.b | Graphical tools have been used to represent the logical design. | [Unit 2](/tema2-diseno-logico), [Unit 3](/tema3-diseno-fisico) |
| RA2.c | The tables of the logical design have been identified. | [Unit 2](/tema2-diseno-logico) |
| RA2.d | The fields that make up the tables of the logical design have been identified. | [Unit 2](/tema2-diseno-logico) |
| RA2.e | The relationships between the tables of the logical design have been identified. | [Unit 2](/tema2-diseno-logico) |
| RA2.f | The key fields have been defined. | [Unit 2](/tema2-diseno-logico) |
| RA2.g | The integrity rules have been applied. | [Unit 2](/tema2-diseno-logico), [Unit 3](/tema3-diseno-fisico), [Unit 5](/tema5-modificacion) |
| RA2.h | The normalisation rules have been applied up to a suitable level. | [Unit 2](/tema2-diseno-logico) |
| RA2.i | The constraints that cannot be expressed in the logical design have been identified and documented. | [Unit 2](/tema2-diseno-logico) |

## RA3. Carries out the physical design of databases using wizards, graphical tools and the data definition language.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA3.a | The physical storage structures have been defined. | [Unit 3](/tema3-diseno-fisico) |
| RA3.b | Tables have been created. | [Unit 3](/tema3-diseno-fisico) |
| RA3.c | Suitable data types have been chosen. | [Unit 3](/tema3-diseno-fisico) |
| RA3.d | The key fields have been defined in the tables. | [Unit 3](/tema3-diseno-fisico) |
| RA3.e | All the constraints in the logical design have been implemented. | [Unit 2](/tema2-diseno-logico), [Unit 3](/tema3-diseno-fisico) |
| RA3.f | A set of test data has been used to verify that the implementation matches the model. | [Unit 3](/tema3-diseno-fisico) |
| RA3.g | Wizards and graphical tools have been used. | [Unit 3](/tema3-diseno-fisico) |
| RA3.h | The data definition language has been used. | [Unit 3](/tema3-diseno-fisico) |
| RA3.i | The data dictionary has been defined and documented. | [Unit 3](/tema3-diseno-fisico) |

## RA4. Queries the stored information using wizards, graphical tools and the data manipulation language.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA4.a | The tools and statements for running queries have been identified. | [Unit 4](/tema4-consultas) |
| RA4.b | Simple queries on a single table have been run. | [Unit 4](/tema4-consultas) |
| RA4.c | Queries that produce summary values have been run. | [Unit 4](/tema4-consultas) |
| RA4.d | Queries on the contents of several tables have been run using inner joins. | [Unit 4](/tema4-consultas) |
| RA4.e | Queries on the contents of several tables have been run using outer joins. | [Unit 4](/tema4-consultas) |
| RA4.f | Queries with subqueries have been run. | [Unit 4](/tema4-consultas) |
| RA4.g | The advantages and drawbacks of the different valid ways of running a given query have been assessed. | [Unit 4](/tema4-consultas) |

## RA5. Modifies the stored information using wizards, graphical tools and the data manipulation language.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA5.a | The tools and statements for modifying the contents of the database have been identified. | [Unit 5](/tema5-modificacion) |
| RA5.b | Data has been inserted, deleted and updated in the tables. | [Unit 5](/tema5-modificacion) |
| RA5.c | The information resulting from running a query has been stored in a table. | [Unit 5](/tema5-modificacion) |
| RA5.d | Measures have been taken to keep the information whole and consistent. | [Unit 5](/tema5-modificacion) |
| RA5.e | Scripts of statements have been designed to carry out complex tasks. | [Unit 5](/tema5-modificacion) |
| RA5.f | How transactions work has been recognised. | [Unit 5](/tema5-modificacion) |
| RA5.g | The changes made by a transaction have been partly or fully undone. | [Unit 5](/tema5-modificacion) |
| RA5.h | The effects of the different record-locking policies have been identified. | [Unit 5](/tema5-modificacion) |

## RA6. Carries out information assurance tasks, analysing them and applying safeguarding and transfer mechanisms.

| AC | Assessment criterion | Unit |
|---|---|---|
| RA6.a | Graphical and command-line tools for managing backups have been identified. | [Unit 6](/tema6-aseguramiento) |
| RA6.b | Backups have been made. | [Unit 6](/tema6-aseguramiento) |
| RA6.c | Backups have been restored. | [Unit 6](/tema6-aseguramiento) |
| RA6.d | The tools for importing and exporting data have been identified. | [Unit 6](/tema6-aseguramiento) |
| RA6.e | Data has been exported to several formats. | [Unit 6](/tema6-aseguramiento) |
| RA6.f | Data in different formats has been imported. | [Unit 6](/tema6-aseguramiento) |
| RA6.g | The information given by error messages and log files has been interpreted correctly. | [Unit 6](/tema6-aseguramiento) |
| RA6.h | Information has been transferred between database management systems. | [Unit 6](/tema6-aseguramiento) |

## Learning evidence

Each assessment criterion is backed by different kinds of evidence:

| Type of evidence | Examples | Criteria where it is used most |
|---|---|---|
| Quizzes and reasoning questions | Self-assessment in every unit, justification questions | RA1 |
| Diagrams and design documents | E/R diagram, relational schema, normalisation report | RA2 |
| Runnable SQL scripts | DDL, query and modification scripts | RA3, RA4, RA5 |
| PL/SQL scripts with tests | Blocks with variables, flow control and exceptions, with their test suite | RA5.e |
| Screenshots and run logs | Execution plans, concurrent sessions, Data Pump and SQL*Loader `.log` files | RA4.g, RA5.h, RA6.g |
| EduGest project deliverables | A project task at the end of each unit | All |

## Source

- [Real Decreto 1629/2009, of 30 October, establishing the qualification of Higher Technician in Network Computer Systems Administration](https://www.boe.es/eli/es/rd/2009/10/30/1629) (in Spanish).
