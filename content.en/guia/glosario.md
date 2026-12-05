---
title: "Identifier glossary"
weight: 5
---

# Identifier glossary (Spanish → English)

The original notes are in Spanish. In this version, table, column, constraint and field names have been translated into English so the code reads naturally. If you compare with the Spanish notes, with classmates who use them, or with scripts written in class, use this table.

> [!IMPORTANT]
> **What is translated and what is not.**
> - **Translated:** names of tables, columns, constraints, indexes, MongoDB collections and fields.
> - **Not translated:** data values (names of people, modules, towns, `'SUPERIOR'`, `'M'`/`'T'`, `'S'`/`'N'`…). That is why query results are the same in every language.
> - **SQL and PL/SQL keywords** are never translated: they are the same in every language.

## Class notation for relational schemas

| Spanish | English | Meaning |
|---|---|---|
| CP | PK | Primary key |
| CAj | FK | Foreign key |
| VNN | NN | Not null |
| UNI | UQ | Unique (alternative key) |
| CAlt | AK | Alternative key |
| RA | RA (learning outcome) | *Resultado de aprendizaje* |
| CE | AC (assessment criterion) | *Criterio de evaluación* |

## EduGest tables

| Spanish | English |
|---|---|
| `CICLO` | `PROGRAMME` |
| `DEPARTAMENTO` | `DEPARTMENT` |
| `PROFESOR` | `TEACHER` |
| `MODULO` | `MODULE` |
| `GRUPO` | `STUDENT_GROUP` (`GROUP` is a reserved word in SQL) |
| `ALUMNO` | `STUDENT` |
| `MATRICULA` | `ENROLMENT` |
| `IMPARTE` | `TEACHES` |
| `FALTA_ASISTENCIA` | `ABSENCE` |

## EduGest columns

| Spanish | English | | Spanish | English |
|---|---|---|---|---|
| `cod_ciclo` | `programme_code` | | `id_alumno` | `student_id` |
| `nombre` | `name` | | `nia` | `student_number` |
| `grado` | `programme_level` | | `dni` | `id_card` |
| `horas_totales` | `total_hours` | | `apellidos` | `surnames` |
| `id_departamento` | `department_id` | | `fecha_nacimiento` | `birth_date` |
| `id_jefe` | `head_id` | | `telefono` | `phone` |
| `id_profesor` | `teacher_id` | | `localidad` | `town` |
| `fecha_alta` | `start_date` | | `id_matricula` | `enrolment_id` |
| `especialidad` | `specialism` | | `curso_academico` | `academic_year` |
| `id_modulo` | `module_id` | | `fecha_matricula` | `enrolment_date` |
| `codigo` | `code` | | `convocatoria` | `attempt` |
| `curso` | `course_year` | | `nota_final` | `final_mark` |
| `horas` | `hours` | | `horas_semanales` | `weekly_hours` |
| `cod_grupo` | `group_code` | | `id_falta` | `absence_id` |
| `turno` | `shift` | | `fecha` (absence) | `absence_date` |
| `id_tutor` | `tutor_id` | | `justificada` | `justified` |

> [!WARNING]
> Some obvious translations are **reserved words** in Oracle and cannot be used as column names: `LEVEL` (hierarchical queries), `DATE`, `GROUP`, `ORDER`, `USER`, `SIZE`… That is why you will see `programme_level`, `absence_date`, `student_group` or `orders`. If you invent your own names, check them against the list of [Oracle reserved words](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Oracle-SQL-Reserved-Words.html).

## Other examples

The exercises in each unit (library, shop, hospital, festival…) use their own English names. Each page shows the full schema of its example, so you do not need a table for them.
