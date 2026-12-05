---
title: "How the practicals work"
weight: 4
---

# How the practicals work

Each unit has a **practicals** page. The practicals are the core of the module: the assessment criteria from LO2 to LO6 are shown by **doing**, not by memorising.

## 1. Types of practical

| Type | What it is | How it is done |
|---|---|---|
| **Guided** | The procedure is given step by step. The aim is to learn the technique. | In class. Checked at the end of the session with the checklist. |
| **Independent** | A similar problem without the procedure. The aim is to apply the technique. | Individually. Handed in and assessed. |
| **Challenge** | An open problem or one with extra difficulty. It requires analysis and decisions. | Optional or to raise your mark. Defended orally. |
| **Project** | The EduGest task for the unit. | Individually or in pairs. Part of the final project. |

Difficulty is shown with three dots: ●○○ basic, ●●○ intermediate and ●●● advanced.

## 2. Structure of a practical

All practicals follow the same outline, so you know what is expected in each section:

{{< practica num="X.Y" tipo="Guiada" duracion="Estimated time" nivel="2" ra="RAx: criteria" sgbd="Software and version" entrega="What to hand in" >}}

1. **Objective.** The competence or outcome you are developing.
2. **Context.** The professional situation.
3. **Requirements.** Software, versions and prior knowledge.
4. **Task.** The problem you have to solve.
5. **Procedure.** The guided procedure (guided practicals only).
6. **Check.** Tests that let you verify the result is correct.
7. **Common mistakes.** Frequent problems and how to diagnose them.
8. **Extension.** A change that makes you apply what you have learnt on your own.

> [!TIP]
> Read the **Check** section before you start. It tells you exactly what result you must get and saves you time.

## 3. Repository layout

Create a private Git repository for the module with this structure:

```text
bbdd-<your-username>/
├── README.md                 # name, group and status of each practical
├── tema1/
│   └── p1.1-analysis.md
├── tema2/
│   ├── p2.1-library.drawio
│   └── p2.1-library.png
├── tema3/
│   ├── p3.1-shop.sql
│   └── evidence/p3.1-output.txt
├── ...
└── edugest/                  # the cross-unit project
    ├── 01_schema.sql
    ├── 02_data.sql
    ├── 03_security.sql
    └── docs/design.md
```

## 4. Rules for SQL scripts

A script you hand in must **run from start to finish** on a clean database without unexpected errors. Therefore:

```sql
-- =============================================================
-- Practical 3.2 · Online shop · Creation script
-- Author: First name Surname (1ASIR)
-- DBMS: Oracle AI Database 26ai Free 23.26
-- Date: 2026-11-10
-- =============================================================

-- 1. Clean-up so the script can be re-run
DROP TABLE order_line CASCADE CONSTRAINTS PURGE;

-- 2. Create tables (every constraint named)
CREATE TABLE customer (
    customer_id NUMBER(6) CONSTRAINT pk_customer PRIMARY KEY
    -- ...
);

-- 3. Checks
SELECT constraint_name, constraint_type FROM user_constraints WHERE table_name = 'CUSTOMER';
```

- One statement per block, ending in `;`.
- Comments that explain **why**, not just what.
- **Named** constraints (`pk_`, `fk_`, `uq_`, `ck_`, `nn_`).
- Identifiers in lower case with underscores (`birth_date`), with no accents or spaces.
- Execution evidence is saved with `SPOOL` or with screenshots in the `evidence/` folder.

## 5. Self-assessment of practicals

Independent and project practicals are self-assessed with this common rubric. Each practical states which assessment criteria it works on.

| Aspect | Excellent (4) | Adequate (3) | Needs work (2) | Insufficient (1) |
|---|---|---|---|---|
| **Result** | Works and passes every check | Minor errors that do not affect the result | Partly works | Does not work or does not run |
| **Design and decisions** | Justifies every decision and weighs alternatives | Correct decisions with little justification | Debatable decisions without justification | Wrong decisions |
| **Quality of code or diagram** | Readable, commented, consistent names | Readable with few comments | Hard to follow | Messy |
| **Checks and evidence** | Own tests as well as the required ones | Includes the required checks | Incomplete checks | No evidence |

> [!WARNING]
> **Academic integrity.** You may use documentation, forums and AI assistants, but you must **understand and be able to defend** everything you hand in. In the oral defence you may be asked to change your solution live. List the sources and tools you used in your `README.md`.
