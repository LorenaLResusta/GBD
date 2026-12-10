---
title: "Theory · Relational model"
weight: 20
bookToc: true
math: true
---

# Unit 2 · The relational model


## Unit summary

**Overview:**
The **Relational Model**, devised by Edgar F. Codd at IBM in 1970, is the most widespread and commercially used logical data model in the world of databases. Unlike the Entity-Relationship model (EER), which is a conceptual abstraction tool for representing real-world information independently of the software, the Relational Model represents the logical structure of data through **relations (tables)** made up of **tuples (rows)** and **attributes (columns)**.

This unit studies in detail the mathematical and practical concepts that underpin the relational model: the formal structure of a table, the domain and typing of attributes, degree and cardinality, keys (candidate, primary, alternate and foreign), the semantics of null values (`NULL`) and the integrity rules (inherent and semantic). It also sets out a complete catalogue of **transformation rules for converting conceptual EER schemas into logical relational schemas**, illustrated with plenty of real examples, formal schemas and tables with real data.

{{< ra "RA2:b,c,d,e,f,g,i" >}}

### Schedule

This part of the unit takes **11 classroom hours** (6 of theory and 5 of practice).

{{< sesiones unidad="T2" horas="11" parte="Relational model" >}}
items:
  - {h: 1, tipo: T, t: "Relation, attribute, domain, tuple, degree and cardinality. Keys", ref: "§1 and §2 · keys lab"}
  - {h: 2, tipo: T, t: "Constraints and referential integrity", ref: "§3 · integrity simulator"}
  - {h: 1, tipo: P, t: "Referential integrity simulator", ref: "Practical 2.16"}
  - {h: 1, tipo: T, t: "Transformation rules (I): entities, weak entities and attributes", ref: "§4.1 to §4.3 · transformer"}
  - {h: 1, tipo: T, t: "Transformation rules (II): relationships and hierarchies. Examples", ref: "§4.4 to §4.9 and §5"}
  - {h: 1, tipo: P, t: "Library: from E/R to tables", ref: "Practical 2.15"}
  - {h: 1, tipo: T, t: "Constraints that cannot be represented, and tools", ref: "§6 and §7"}
  - {h: 1, tipo: P, t: "Three ways of transforming a hierarchy", ref: "Practical 2.17"}
  - {h: 1, tipo: P, t: "Constraint catalogue for a hotel", ref: "Practical 2.19"}
  - {h: 1, tipo: P, t: "EduGest logical model", ref: "§8 and EduGest-2 project"}
autonomo:
  - "Transformation tasks 1 to 7 (E/R → relational)"
  - "Practical 2.18 (reverse engineering) and practical 2.20"
  - "Bank of 20 exercises"
{{< /sesiones >}}

> [!IMPORTANT]
> This unit is the **bridge** between design and implementation: what you decide here (keys, nulls, delete policies) determines how the tables are created in unit 3. A design error you do not detect now is paid for later with wrong data.

### Learning objectives

When you finish this unit you will be able to:

- Describe the elements of the relational model: relation, attribute, domain, tuple, degree and cardinality.
- Identify candidate, primary, alternate and foreign keys, and the semantics of the `NULL` value.
- Apply the entity, referential and domain integrity rules, and choose the right delete policy.
- Transform an extended E/R diagram into a relational schema by applying systematic rules.
- Document the constraints that the logical model cannot express.

{{< diagrama src="relational-table-anatomy.svg" caption="Anatomy of a relation in the relational model" >}}

---


{{< sesion n="1" h="1" tipo="t" >}}Elements of the model and keys{{< /sesion >}}

## 1. Fundamental Concepts of the Relational Model

### 1.1 Definition of Relation (Table)

In the Relational Model, the basic unit of storage is the **relation**, a mathematical term that in computing practice is called a **table**.

A relation is defined as a subset of the Cartesian product of a family of domains $D_1 \times D_2 \times \dots \times D_n$. Graphically, a relation is a two-dimensional structure made up of rows and columns:

- **A crucial difference in terms:** In the Entity-Relationship model (EER), the word *"Relationship"* refers to an association or link between two entities (e.g. the customer `BUYS` products). In the Relational Model, by contrast, the word *"Relation"* designates a **complete table of data**.

---

### 1.2 Attributes, Domains, Degree and Cardinality

The following concepts are used to characterise a table mathematically:

1. **Attribute (Field or Column):** Represents a property or characteristic of the entity or relationship the table describes. Each column has a unique name in the table and a specified data type.
2. **Domain:** The finite set of all valid atomic values of the same type that an attribute can hold. Several different attributes can share the same domain (for example, `contract_date` and `birth_date` share the `DATE` domain).
3. **Degree:** The total number of attributes (columns) that make up the table. A table with 5 columns has a **degree of 5**.
4. **Cardinality:** The total number of tuples (rows or records) stored in the table at a given moment. Unlike the degree (which is fixed once the schema is designed), cardinality is dynamic and changes constantly as rows are inserted or deleted.

---

{{% curiosidad titulo="Codd and the two kinds of \"missing data\"" %}}
Codd himself later proposed distinguishing between a value that is **missing but applicable** and one that is **not applicable**. Real DBMSs kept a single null value (`NULL`), and many surprises come from that: two nulls cannot be considered equal to each other.
{{% /curiosidad %}}

### 1.3 Tuples (Rows) and the Semantics of Null Values (NULL)

- **Tuple (Row, Record or Occurrence):** Each individual row of the table represents a specific instance of the real-world entity or relationship. Each tuple is made up of an ordered list of values, where each value corresponds to a specific attribute.
- **Null values (`NULL`):** Represent the **absence of a value**, an unknown or not applicable value.
  - *Important semantic difference:* The `NULL` value is not the same as the number zero (`0`) or an empty text string (`""`). A zero in `balance` means the balance is 0 euros; a `NULL` in `balance` means the balance is unknown.

---

{{% curiosidad titulo="Codd's rules" %}}
In 1985 Codd published a list of 12 rules (numbered 1 to 12, plus a "rule 0") that a system had to meet to be truly called relational. Hardly any commercial DBMS meets them all, but they are still the reference benchmark.
{{% /curiosidad %}}

## 2. Keys in Depth

Keys are the fundamental pillar for guaranteeing that rows are unique and for establishing integrity links between tables.

{{< diagrama src="eer-to-relational-rules.svg" caption="EER to relational transformation rules" >}}

### 2.1 Candidate Key and Primary Key (PK)

- **Candidate key:** An attribute or minimal set of attributes whose values uniquely identify each tuple of a relation, with no proper subset of those attributes able to identify it.
- **Primary Key (PK):** The candidate key explicitly chosen by the database designer as the main identifier of the table's tuples. As an absolute rule of the relational model, **no primary key attribute can contain null values (`NOT NULL`) or duplicates**.

---

### 2.2 Alternate Keys

Any candidate key that has not been chosen as the primary key becomes an **alternate key**. In the relational schema, alternate keys are marked with the uniqueness constraint (UK, *unique key*): they prevent two rows from repeating the same value.

> [!NOTE]
> **Example:** In the `CUSTOMER` table, if we have the field `customer_id` (internal auto-increment) and the field `id_card`, both are candidate keys. We choose `customer_id` as the **Primary Key (PK)** and state that `id_card` is an **Alternate Key (UK)**.

---

### 2.3 Foreign Key (FK)

A **Foreign Key (FK)** is an attribute (or set of attributes) in a table whose values must match the values of the primary key of another table (or of the same table in recursive relationships), or else be null if participation is optional.

Foreign keys represent the relationships of the EER model in the logical relational schema.

---

### 2.4 Composite Primary Keys

When a single column is not enough to identify a row uniquely, the primary key is made up of two or more attributes combined.

> [!NOTE]
> **Example of a composite key:**
> In a university enrolment table `ENROLMENT`, the primary key is made up of `(student_id, subject_id)`. A student can enrol in several subjects and a subject has several students, but the combination of a specific student in a specific subject is unique.

> [!CAUTION]
> **A key is not discovered by looking at today's data.** The fact that no value repeats in the sample does not prove it cannot repeat tomorrow. The key is decided by the **meaning** of the problem: can two students have the same name? Can the value change over time? Can it be missing?

#### Lab: is it a key?

With real data from the EduGest `STUDENT` table, test which sets of columns identify each row. Notice the `NULL` in `dni` and the repeated surnames.

{{< claves >}}

{{< quiz >}}
- q: "In the sample above, `(nombre, apellidos)` does not repeat. Is it a good primary key for `STUDENT`?"
  options: ["Yes, it identifies every row", "No: two different students can have the same name and names change", "Yes, as long as it is declared mandatory", "Only if `localidad` is added as well"]
  answer: 1
  explain: "Not repeating **today** does not make it a key. A primary key must be stable, not null and unique by meaning. That is why `id_alumno` (artificial) is used and the student number is protected with a uniqueness constraint (UK)."
- q: "`dni` contains some `NULL` values in the sample. What role can that column have?"
  options: ["Primary key", "Alternate key (UK), but not primary key", "None: it cannot be a key of any kind", "Foreign key"]
  answer: 1
  explain: "A primary key does not allow nulls (entity integrity). An alternate key (UK) does allow nulls, although in practice the ID card number should be mandatory if it is business data."
{{< /quiz >}}

---

{{< sesion n="2" h="2" tipo="t" >}}Constraints and referential integrity{{< /sesion >}}

## 3. Constraints of the Relational Model

### 3.1 Constraints Inherent to the Model

These are structural rules imposed automatically by the mathematical definition of the relational model itself:

1. **Uniqueness of tuples:** There cannot be two identical tuples in the same relation (they must differ at least in the primary key).
2. **Tuples are unordered:** The order in which rows are stored is not significant. A query returns the same data regardless of how it is laid out on disk.
3. **Attributes are unordered:** The order of the columns does not change the semantic meaning of the relation.
4. **Atomicity of attributes (scalar attributes):** Each cell of the table, at the intersection of a row and a column, can only hold a **single atomic value** belonging to the domain (lists or arrays are not allowed inside a cell).

---

### 3.2 Semantic or User Constraints (PK, UK, mandatory, row rules)

These are business rules explicitly defined by the database designer (later, in unit 3, you will learn to declare them in a DBMS):

- **Primary key (PK):** identifies each row (guarantees uniqueness and non-nullity).
- **Alternate key (UK):** guarantees there are no duplicate values (allows nulls unless stated otherwise).
- **Mandatory attribute:** the attribute must always have a value.
- **Row rule:** a logical condition each row must meet on its own (for example, "the price is greater than 0" or "the age is at least 18").

---

### 3.3 Referential Integrity and Delete/Update Policies

**Referential integrity** requires that the values stored in a foreign key (`FK`) already exist in the primary key (`PK`) of the referenced table.

When you try to delete or update a row in the parent table (the table containing the `PK`), the DBMS can apply one of the following 4 **referential integrity policies**:

1. **Cascade:**
   When a tuple in the parent table is deleted or modified, the DBMS automatically deletes or updates all the tuples in the child table that contained that foreign key.

2. **Restrict:**
   The DBMS prevents and rejects the deletion or modification of the parent tuple while there are child tuples referencing it.

3. **Set null:**
   When the parent tuple is deleted or updated, the DBMS automatically sets the foreign key value to `NULL` in all the affected child tuples.

4. **Set default:**
   When the parent tuple is deleted or updated, the DBMS assigns a previously configured default value to the foreign key in the child tuples.

---

> [!WARNING]
> **Not every DBMS offers every policy.** Almost all allow cascade delete and set null, but many do not allow a change of primary key to be propagated. That is why primary keys should be **stable**. In unit 3 you will check what the DBMS we use offers.

> [!TIP]
> **Which policy do I choose?** Ask yourself this about the child row: *does it make sense for it to go on existing without the parent row?*
> - **No** (an enrolment without a student) → `CASCADE`.
> - **Yes, but it needs reviewing** (a student whose group disappears) → `SET NULL`, with the column optional.
> - **It must never happen by accident** (a department with employees) → reject (the most prudent option).

#### Lab: referential integrity simulator

Change the foreign key policy, try to delete, change and insert rows, and read the messages explaining why each operation is rejected. Then repeat the experiment making the attribute mandatory.

{{< integridad >}}

{{< quiz >}}
- q: "The FK `matricula.id_alumno` must delete the enrolment when the student is deleted. Which policy do you declare?"
  options: ["Restrict", "Cascade delete", "Set null", "Set default"]
  answer: 1
  explain: "The enrolment means nothing without its student: it is deleted in cascade. Set null would leave enrolments without a student and restrict would prevent the student from being deleted."
- q: "In the simulator, why does set null fail if `cod_grupo` is mandatory?"
  options: ["Because no DBMS supports set null", "Because the policy requires putting NULL in a column that does not allow it", "Because the group does not exist", "Because the changes have not been committed"]
  answer: 1
  explain: "Set null and mandatory contradict each other: the DBMS cannot meet both rules at once. You have to choose one or the other."
{{< /quiz >}}

---

{{< sesion n="3" h="1" tipo="p" practica="2.16" >}}Referential integrity simulator{{< /sesion >}}

Practical 2.16 is done on the [practicals page (Spanish)](https://lorenalresusta.github.io/GBD/tema2-diseno-logico/relacional-practicas/), with pencil and paper, and will be implemented in unit 3.

---

{{< sesion n="4" h="1" tipo="t" >}}Transformation rules (I){{< /sesion >}}

## 4. Transformation Rules from the EER Model to the Relational Model

To transform a conceptual EER diagram into a logical relational schema methodically, the following standard rules are applied:

---

### 4.1 Transforming Strong Entities

- **Rule:** Each strong entity in the EER diagram becomes an independent **table (relation)**.
  - The simple attributes of the entity become **columns** of the table.
  - The main identifying attribute of the entity becomes the **Primary Key (PK)** of the table.
  - Alternate keys are protected with a uniqueness constraint (UK).

#### Formal notation

$$\text{ENTITY}(\underline{\text{entity\_id}}, \text{attribute1}, \text{attribute2})$$

---

### 4.2 Transforming Weak Entities (by Identification and by Existence)

- **Rule:** A weak entity becomes an **independent table**.
  - **Weak by identification:** The primary key of the resulting table is a **composite key** made up of the primary key of the owning strong entity (propagated as an `FK`) combined with the partial discriminator of the weak entity.
  - **Weak by existence:** If the weak entity has its own unique identifier, the primary key of the strong entity is propagated as a mandatory FK (no nulls) with a cascade delete policy.

#### Formal notation (weak by identification)

$$\text{WEAK\_ENTITY}(\underline{\text{parent\_id}}, \underline{\text{partial\_weak\_id}}, \text{attribute1})$$
$$\text{FK: parent\_id } \rightarrow \text{PARENT\_ENTITY}(\text{parent\_id}) \text{ (cascade delete)}$$

---

### 4.3 Transforming Composite and Multivalued Attributes

1. **Composite attributes:** They are removed by spreading each of their simple sub-attributes out as individual columns of the table itself.
2. **Multivalued attributes ($N$):** A **new independent table** is created to hold the multivalued attribute. The primary key of this new table is the combination of the primary key of the original entity and the multivalued attribute itself.

#### Formal notation (multivalued attribute)

$$\text{PHONE\_ENTITY}(\underline{\text{person\_id}}, \underline{\text{phone\_number}}, \text{line\_type})$$
$$\text{FK: person\_id } \rightarrow \text{PERSON}(\text{person\_id}) \text{ (cascade delete)}$$

#### Lab: from E/R to tables

This transformer applies the rules of section 4 and produces the formal relational schema. Start with the cases from this session (weak, multivalued) and come back to it in the next one.

{{< er-a-relacional >}}

---

{{< sesion n="5" h="1" tipo="t" >}}Transformation rules (II): relationships and hierarchies{{< /sesion >}}

### 4.4 Transforming 1:N Binary Relationships

- **Rule (key propagation):** No new table is created. The primary key of the entity on the "1" side is taken and **propagated as a foreign key (`FK`)** to the table resulting from the entity on the "N" side.
- If the relationship had descriptive attributes of its own, they are also moved as columns to the table on the "N" side.
- If participation on the "N" side is mandatory (minimum cardinality 1), the FK must be mandatory (no nulls).

---

{{% paso-a-paso titulo="From N:M to tables: STUDENT and SUBJECT" %}}
{{% etapa titulo="1. The diagram" %}}
A student enrols in many subjects and a subject has many students: an **N:M** relationship with the attribute `mark`.
{{% /etapa %}}
{{% etapa titulo="2. The entities become tables" %}}
`STUDENT(student_id PK, name)` and `SUBJECT(subject_id PK, title)`. Each strong entity becomes a table with its key.
{{% /etapa %}}
{{% etapa titulo="3. The N:M relationship becomes a table" %}}
You cannot put an FK in either table without repeating rows, so an **intermediate table** `ENROLMENT` is created.
{{% /etapa %}}
{{% etapa titulo="4. Its key" %}}
The two foreign keys together form the composite PK `(student_id, subject_id)`. That way a student does not enrol twice in the same subject.
{{% /etapa %}}
{{% etapa titulo="5. The relationship attributes" %}}
`mark` and `date` go in `ENROLMENT`: they depend on the student-subject pair, not on just one of them.
{{% /etapa %}}
{{% etapa titulo="6. Result" %}}
`ENROLMENT(student_id PK,FK → STUDENT · subject_id PK,FK → SUBJECT · mark)`
{{% /etapa %}}
{{% /paso-a-paso %}}

### 4.5 Transforming N:M Binary Relationships

- **Rule (intermediate / junction table):** A **new relationship table** must be created.
  - The primary key of this new table is a **composite key** formed by joining the primary keys of both participating entities.
  - Each of these keys works separately as a foreign key (`FK`) to its corresponding table.
  - The attributes of the $N:M$ relationship itself are added as columns of this new table.

---

### 4.6 Transforming 1:1 Binary Relationships

There are 3 alternatives depending on the minimum participation cardinalities:

1. **Optional participation on both sides:** there are two valid solutions. The simplest propagates the key of one entity to the table of the other as an FK with a uniqueness constraint (UK) that **allows nulls** (this is what EduGest uses for tutoring). If you want to avoid nulls, an intermediate table is created with the key of one entity as PK and the key of the other as a mandatory UK.
2. **Mandatory participation on one side and optional on the other:** the foreign key goes in the table of the entity whose participation is **mandatory**, referencing the other, as a mandatory and unique FK (UK). That way it does not need to allow nulls.
3. **Mandatory participation on both sides:** both entities can be merged into a **single table** that groups all the attributes, as long as they really describe the same object.

> [!NOTE]
> In the interactive transformer, rule 2 shows up like this: if "each A must have a B" (minimum 1) and not the other way round, the foreign key is in A.

---

### 4.7 Transforming Reflexive / Recursive Relationships

1. **Recursive 1:N:** A foreign key column (`FK`) is added to the table itself that **points to the primary key of the same table** (self-reference).
2. **Recursive N:M:** An **intermediate table** is created whose primary key is made up of two columns that are foreign keys to the primary key of the table itself (representing the source role and the target role).

---

### 4.8 Transforming Ternary Relationships

- **Ternary N:N:N:** An intermediate table is created whose `PK` is the combination of the primary keys of the three participating entities.
- **Ternary 1:1:1 or 1:1:N:** An intermediate relationship table is created by propagating the three primary keys, and the composite `PK` is determined by the sides with maximum cardinality $N$.

---

### 4.9 Transforming Generalisation / Specialisation Hierarchies

There are 3 relational strategies for transforming EER hierarchies:

1. **Option A (single table for the whole hierarchy):** A single table is created with all the attributes of the supertype and the subtypes, adding a type discriminator column (`subtype`). Valid for disjoint specialisations.
2. **Option B (tables for the supertype and each subtype):** A table is created for the supertype (with the main `PK`) and one table per subtype (whose `PK` and `FK` is the supertype's key). It is the cleanest and most flexible solution.
3. **Option C (tables only for the subtypes):** Tables are created only for the specialised entities, duplicating the supertype's attributes in each one. Only valid if the hierarchy is Total and Disjoint $(T,D)$.

{{< quiz >}}
- q: "Every `PASSPORT` belongs to a person, but not every `PERSON` has a passport. Where does the foreign key go?"
  options: ["In `PERSON`, mandatory and unique", "In `PASSPORT`, mandatory and unique", "In both tables", "Necessarily in a new table"]
  answer: 1
  explain: "The foreign key goes in the table of the entity with mandatory participation (`PASSPORT`): it is never null and uniqueness guarantees the \"1\" on the other side."
- q: "`ROOM` is weak by identification with respect to `BUILDING`. What is its primary key?"
  options: ["`room_number`", "`building_id`", "`(building_id, room_number)`", "It has no primary key"]
  answer: 2
  explain: "The room number is only unique within each building: the primary key includes the owner's key (which is also a foreign key)."
{{< /quiz >}}

---

## 5. A Wide Collection of Complete Transformation Examples

Below are 5 complete practical examples that illustrate each of the transformation rules in detail.

---

### 5.1 Complete Example 1: Department and Employee Management

#### Requirements (5.1)

A `DEPARTMENT` (identified by `dept_id`, with `dept_name`) employs many `EMPLOYEE`s (identified by `emp_id`, with `name`, `salary` and `start_date`). An employee works in a single department ($1:N$ relationship).

#### Formal Relational Schema (5.1)

- $\text{DEPARTMENT}(\underline{\text{dept\_id}}, \text{dept\_name})$
- $\text{EMPLOYEE}(\underline{\text{emp\_id}}, \text{name}, \text{salary}, \text{start\_date}, \text{dept\_id*})$
  - $\text{FK: dept\_id } \rightarrow \text{DEPARTMENT}(\text{dept\_id}) \text{ (restricted delete)}$

#### Real Data in Tables (5.1)

**Table: `department`**

| `dept_id` (PK) | `dept_name` |
| :--- | :--- |
| `10` | `'Technology and Innovation'` |
| `20` | `'Human Resources'` |
| `30` | `'Finance and Accounting'` |

**Table: `employee`**

| `emp_id` (PK) | `name` | `salary` | `start_date` | `dept_id` (FK) |
| :--- | :--- | :--- | :--- | :--- |
| `101` | `'Ana Torres'` | `2400.00` | `'2024-01-15'` | `10` |
| `102` | `'Carlos Ruiz'` | `1950.00` | `'2024-03-01'` | `20` |
| `103` | `'Lucía Vega'` | `3100.00` | `'2022-06-10'` | `10` |

---

### 5.2 Complete Example 2: Academic System (Students, Subjects and Enrolment)

#### Requirements (5.2)

A `STUDENT` (`student_id`, `name`, `email`) enrols in many `SUBJECT`s (`subject_id`, `subject_name`, `credits`). A subject has many students ($N:M$ relationship). For each enrolment the `final_mark` obtained is stored.

#### Formal Relational Schema (5.2)

- $\text{STUDENT}(\underline{\text{student\_id}}, \text{name}, \text{email})$
- $\text{SUBJECT}(\underline{\text{subject\_id}}, \text{subject\_name}, \text{credits})$
- $\text{ENROLMENT}(\underline{\text{student\_id*}}, \underline{\text{subject\_id*}}, \text{final\_mark})$
  - $\text{FK1: student\_id } \rightarrow \text{STUDENT}(\text{student\_id}) \text{ (cascade delete)}$
  - $\text{FK2: subject\_id } \rightarrow \text{SUBJECT}(\text{subject\_id}) \text{ (cascade delete)}$

#### Real Data in Tables (5.2)

**Table: `student`**

| `student_id` (PK) | `name` | `email` |
| :--- | :--- | :--- |
| `1` | `'Juan Pérez'` | `'juan@universidad.edu'` |
| `2` | `'María López'` | `'maria@universidad.edu'` |

**Table: `subject`**

| `subject_id` (PK) | `subject_name` | `credits` |
| :--- | :--- | :--- |
| `501` | `'Databases'` | `6` |
| `502` | `'Operating Systems'` | `6` |

**Table: `enrolment` (N:M intermediate table)**

| `student_id` (PK,FK) | `subject_id` (PK,FK) | `final_mark` |
| :--- | :--- | :--- |
| `1` | `501` | `8.50` |
| `1` | `502` | `7.00` |
| `2` | `501` | `9.25` |

---

### 5.3 Complete Example 3: Buildings and Rooms (Weak Entity by Identification)

#### Requirements (5.3)

A `BUILDING` (`building_id`, `building_name`, `address`) contains many `ROOM`s (`room_number`, `capacity`). The room is a **weak entity by identification** with respect to the building: the room number `room_number` (101, 102...) repeats in different buildings, so its relational primary key is made up together with the building code.

#### Formal Relational Schema (5.3)

- $\text{BUILDING}(\underline{\text{building\_id}}, \text{building\_name}, \text{address})$
- $\text{ROOM}(\underline{\text{building\_id*}}, \underline{\text{room\_number}}, \text{capacity})$
  - $\text{FK: building\_id } \rightarrow \text{BUILDING}(\text{building\_id}) \text{ (cascade delete)}$

#### Real Data in Tables (5.3)

**Table: `building`**

| `building_id` (PK) | `building_name` | `address` |
| :--- | :--- | :--- |
| `1` | `'Multipurpose Building A'` | `'South Campus, Av. Universidad 1'` |
| `2` | `'Laboratory Building'` | `'North Campus, C/ Ciencia 4'` |

**Table: `room` (weak entity)**

| `building_id` (PK,FK) | `room_number` (PK) | `capacity` |
| :--- | :--- | :--- |
| `1` | `101` | `45` |
| `1` | `102` | `30` |
| `2` | `101` | `60` |

---

### 5.4 Complete Example 4: Employee and Manager Hierarchy (Recursive Relationship)

#### Requirements (5.4)

In a company, each `EMPLOYEE`'s (`emp_id`, `name`, `job_title`) direct manager is known. An employee has at most one direct manager (who is in turn another employee of the same company) and a manager can supervise several employees (**recursive $1:N$ relationship**).

#### Formal Relational Schema (5.4)

- $\text{EMPLOYEE}(\underline{\text{emp\_id}}, \text{name}, \text{job\_title}, \text{manager\_id*})$
  - $\text{FK: manager\_id } \rightarrow \text{EMPLOYEE}(\text{emp\_id}) \text{ (set null)}$

#### Real Data in Tables (5.4)

**Table: `employee` (with recursive self-reference)**

| `emp_id` (PK) | `name` | `job_title` | `manager_id` (FK -> `employee.emp_id`) |
| :--- | :--- | :--- | :--- |
| `1` | `'Elena Blanco'` | `'Managing Director'` | `NULL` |
| `2` | `'Roberto Gómez'` | `'Head of Development'` | `1` |
| `3` | `'Marta Vidal'` | `'Senior Developer'` | `2` |
| `4` | `'Santi Castro'` | `'Junior Developer'` | `2` |

---

### 5.5 Complete Example 5: Car Sales and Workshop Services

#### Requirements (5.5)

A dealership sells `CAR`s (`plate`, `model`, `price`) to `CUSTOMER`s (`customer_id`, `name`, `phone`). A customer can buy several cars ($1:N$). Each car has periodic `SERVICE`s at the workshop. The service is identified weakly by a `service_number` relative to the car's plate (`plate`, `service_number`), recording `service_date` and `cost`.

#### Formal Relational Schema (5.5)

- $\text{CUSTOMER}(\underline{\text{customer\_id}}, \text{name}, \text{phone})$
- $\text{CAR}(\underline{\text{plate}}, \text{model}, \text{price}, \text{customer\_id*})$
  - $\text{FK: customer\_id } \rightarrow \text{CUSTOMER}(\text{customer\_id}) \text{ (restricted delete)}$
- $\text{SERVICE}(\underline{\text{plate*}}, \underline{\text{service\_number}}, \text{service\_date}, \text{cost})$
  - $\text{FK: plate } \rightarrow \text{CAR}(\text{plate}) \text{ (cascade delete)}$

#### Real Data in Tables (5.5)

**Table: `customer`**

| `customer_id` (PK) | `name` | `phone` |
| :--- | :--- | :--- |
| `10` | `'Gonzalo Navarro'` | `'600112233'` |

**Table: `car`**

| `plate` (PK) | `model` | `price` | `customer_id` (FK) |
| :--- | :--- | :--- | :--- |
| `'1234-BBB'` | `'Family Saloon'` | `22500.00` | `10` |

**Table: `service` (weak entity by identification)**

| `plate` (PK,FK) | `service_number` (PK) | `service_date` | `cost` |
| :--- | :--- | :--- | :--- |
| `'1234-BBB'` | `1` | `'2025-02-10'` | `120.00` |
| `'1234-BBB'` | `2` | `'2026-02-15'` | `250.00` |

---

{{< sesion n="6" h="1" tipo="p" practica="2.15" >}}Library: from E/R to tables{{< /sesion >}}

{{< sesion n="7" h="1" tipo="t" >}}Constraints that cannot be represented, and tools{{< /sesion >}}

## 6. Constraints the Logical Model Cannot Express

The relational model expresses **single-row** constraints (mandatory attribute, row rule) and **key** constraints (primary key, alternate key, foreign key) very well. But many business rules affect **several rows or several tables** and cannot be declared like that. Criterion RA2.i requires them to be **analysed and documented** so they are not lost between design and implementation.

| Business rule (EduGest) | Why is a declarative constraint not enough? | Where it will be implemented |
|---|---|---|
| The head of a department must belong to that department | It compares a row of `DEPARTMENT` with a row of `TEACHER` | Checking script (Unit 5) |
| A student only enrols in modules of their group's programme | It involves `STUDENT`, `STUDENT_GROUP` and `MODULE` | Enrolment script with a check (Unit 5) |
| A teacher does not exceed 20 teaching hours a week | It is a **sum** over several rows of `TEACHES` | Checking query (Unit 5) |
| There are no absences before the enrolment date | It compares two tables | Checking script (Unit 5) |
| The final mark is given in multiples of 0.25 | It is a **single-row** rule | Row rule: `final_mark` a multiple of 0.25 (declared in unit 3) |
| A group does not exceed 30 students | It is a **count** over several rows | Enrolment script with a check (Unit 5) |

Each constraint is documented with a fixed format:

```text
R1. Head of department
    Description: the teacher who heads a department must belong to it.
    Tables: DEPARTMENT(head_id), TEACHER(teacher_id, department_id)
    When checked: when the head is assigned or changed and when a teacher
                  changes department.
    Planned implementation: checking script (Unit 5).
```

> [!IMPORTANT]
> A rule that is only checked in the application (in Java, Kotlin or PHP code) can be bypassed by inserting data directly into the database or from another application. Whenever possible, integrity rules should live **in the database**.

---

## 7. Graphical Tools for Logical Design

Logical design is represented with a **relational diagram**: a rectangle per table with its columns, the primary key marked and arrows from each foreign key to the primary key it references (RA2.b).

| Tool | What it offers |
|---|---|
| **Oracle SQL Developer Data Modeler** | Designs the logical (Barker) and relational models. Later it will also allow reverse engineering of an existing schema |
| **draw.io** | Table templates (*Entity Relation* → *Table*) |
| **dbdiagram.io / DBML** | Diagram from a text description |
| **Mermaid** | `erDiagram` diagrams in Markdown, ideal for documenting in the repository |

> [!TIP]
> When you finish the project in unit 3, draw the diagram of the tables you have created and compare it with your logical design. If they do not match, there is an error in one of them.

{{% details title="Hint: where is a business rule checked?" %}}
Ask yourself three questions, in this order: is it decided by looking at **a single row**? → row rule (declared in the schema itself). Does it compare a column with the **key of another table**? → foreign key. Does it need to **add up, count or compare several rows** or tables? → checking query or script (Unit 5). Only if none of the three works should it live in the application.
{{% /details %}}

---

{{< sesion n="8" h="1" tipo="p" practica="2.17" >}}Three ways of transforming a hierarchy{{< /sesion >}}

{{< sesion n="9" h="1" tipo="p" practica="2.19" >}}Constraint catalogue for a hotel{{< /sesion >}}

## 8. Guided Case: EduGest from the E/R Model to the Relational Model

We apply the rules of section 4 to the diagram from unit 2. Each step cites the rule applied.

| E/R model element | Rule | Result in the relational model |
|---|---|---|
| Entity `PROGRAMME` | 4.1 Strong entity | PROGRAMME(<u>programme_code</u>, name, programme_level, total_hours) |
| Entity `MODULE` with unique (code, programme) | 4.1 + alternate key | MODULE(<u>module_id</u>, code, name, course_year, hours, *programme_code*) · UK(code, programme_code) |
| PROGRAMME 1:N MODULE | 4.4 The FK goes to the N side | `programme_code` in MODULE, mandatory because participation is (1, 1) |
| PROGRAMME 1:N STUDENT_GROUP | 4.4 | STUDENT_GROUP(<u>group_code</u>, *programme_code*, course_year, shift, ...) |
| STUDENT_GROUP 1:N STUDENT, participation (0, 1) | 4.4 with optional FK | STUDENT(..., *group_code*) **allows NULL** |
| TEACHER 1:1 STUDENT_GROUP (tutoring), optional on both sides | 4.6 | `tutor_id` in STUDENT_GROUP, allows nulls and is a **UK** |
| STUDENT N:M MODULE with attributes and academic year | 4.5 | ENROLMENT(<u>enrolment_id</u>, *student_id*, *module_id*, academic_year, ...) · UK(student_id, module_id, academic_year) |
| TEACHER–MODULE–STUDENT_GROUP (teaches) | 4.8 Ternary | TEACHES(<u>*module_id*, *group_code*, academic_year</u>, *teacher_id*, weekly_hours) |

> [!NOTE]
> `ENROLMENT` uses an **artificial key** (`enrolment_id`) instead of the composite key (student_id, module_id, academic_year). Both options are correct. The artificial key simplifies the foreign keys that point to the enrolment (such as absences), but it **forces** you to declare the natural key as an alternate key (UK); otherwise enrolments could be duplicated.

{{% details title="See the complete EduGest relational diagram" %}}
```mermaid
erDiagram
    DEPARTMENT ||--|{ TEACHER : "department_id"
    TEACHER |o--o| DEPARTMENT : "head_id"
    PROGRAMME ||--o{ MODULE : "programme_code"
    PROGRAMME ||--o{ STUDENT_GROUP : "programme_code"
    TEACHER |o--o| STUDENT_GROUP : "tutor_id"
    STUDENT_GROUP |o--o{ STUDENT : "group_code"
    STUDENT ||--o{ ENROLMENT : "student_id"
    MODULE ||--o{ ENROLMENT : "module_id"
    ENROLMENT ||--o{ ABSENCE : "enrolment_id"
    MODULE ||--o{ TEACHES : "module_id"
    STUDENT_GROUP ||--o{ TEACHES : "group_code"
    TEACHER ||--o{ TEACHES : "teacher_id"
```
{{% /details %}}

---

{{< sesion n="10" h="1" tipo="p" practica="EduGest-2" >}}EduGest logical model{{< /sesion >}}

{{< tarjetas titulo="Review the unit 2 terms" >}}
- t: "Relation"
  d: "Table in the relational model: a set of tuples with the same attributes."
- t: "Tuple"
  d: "Row of a relation."
- t: "Degree"
  d: "Number of attributes (columns) of a relation."
- t: "Cardinality"
  d: "Number of tuples (rows) of a relation."
- t: "Candidate key"
  d: "Minimal set of attributes that identifies each tuple."
- t: "Foreign key"
  d: "Attribute(s) referencing the primary key of another relation."
{{< /tarjetas >}}

## 9. Summary and Conclusions

- The **Relational Model** structures information logically through relations (tables), tuples (rows) and attributes (columns), based on mathematical set theory.
- **Primary keys (PK)** and **alternate keys (UK)** guarantee that tuples are unique, while **foreign keys (FK)** represent the links and enforce referential integrity.
- Referential integrity policies (`CASCADE`, `RESTRICT`, `SET NULL`) determine how the DBMS responds to deletions or changes of primary keys.
- Moving from EER to relational follows a strict catalogue of transformation rules that maps entities to tables, $1:N$ relationships to key propagation, $N:M$ relationships to intermediate link tables and weak entities to composite keys.

---

## 10. Worked Exercises

### 1. Theory Question: Keys in the Relational Model

**Question:** What is the difference between a candidate key, a primary key and a foreign key?
{{% details title="Explained Solution" %}}
- *Candidate key:* Any minimal set of attributes that uniquely identifies each tuple of a table.
- *Primary key (PK):* The candidate key chosen by the designer as the main identifier. It does not allow null or repeated values.
- *Foreign key (FK):* An attribute in a table whose values refer to the primary key of another table to represent a link.
{{% /details %}}

---

### 2. Analysing Referential Integrity Policies

**Question:** If we delete the row of a `DEPARTMENT` with `dept_id = 10` and the foreign key in the `EMPLOYEE` table is configured with the cascade delete policy, what happens to the employees in that department?
{{% details title="Explained Solution" %}}
The DBMS will automatically delete from the `EMPLOYEE` table all the tuples with `dept_id = 10`.
{{% /details %}}

---

### 3. Relational Transformation Exercise

**Problem:** An `AUTHOR` (`author_id`, `name`) writes many `BOOK`s (`isbn`, `title`, `price`). A book can be written by several authors. Give the resulting formal relational schema and justify where the foreign keys go and which delete policy suits this $N:M$ relationship.

**Step-by-step solution:**

1. **Formal relational schema:**
   - $\text{AUTHOR}(\underline{\text{author\_id}}, \text{name})$
   - $\text{BOOK}(\underline{\text{isbn}}, \text{title}, \text{price})$
   - $\text{WRITES}(\underline{\text{author\_id*}}, \underline{\text{isbn*}})$

2. **Foreign keys and delete policies:** `author_id` and `isbn` are foreign keys in `WRITES` and form its composite primary key. If an author or a book is deleted, it makes sense to delete their rows in `WRITES` too (cascade delete). In addition, `price` must meet a row rule: be greater than 0.

---

## 11. Self-Assessment

Answer the questions and press **Check**. Each answer includes an explanation.

{{< quiz >}}
- q: "A table has 6 columns and 250 rows. What are its degree and cardinality?"
  options: ["Degree 250 and cardinality 6", "Degree 6 and cardinality 250", "Degree 6 and cardinality 6", "It depends on the primary key"]
  answer: 1
  explain: "The **degree** is the number of attributes (columns) and the **cardinality** the number of tuples (rows)."
- q: "In the CUSTOMER table, both `customer_id` and `id_card` identify each customer. `customer_id` is chosen as the primary key. What is `id_card`?"
  options: ["A foreign key", "An alternate key", "A non-minimal superkey", "A derived attribute"]
  answer: 1
  explain: "It is a **candidate** key that has not been chosen as primary: an alternate key. It is marked as UK."
- q: "Which integrity rule prevents a primary key from taking the value NULL?"
  options: ["Referential integrity", "Entity integrity", "Domain integrity", "Business rule"]
  answer: 1
  explain: "**Entity integrity** requires the primary key to be unique and not null, because it identifies each row."
- q: "When transforming a 1:N relationship between DEPARTMENT (1) and EMPLOYEE (N), where does the foreign key go?"
  options: ["In DEPARTMENT", "In EMPLOYEE", "In a new table", "In both tables"]
  answer: 1
  explain: "The foreign key goes on the **N** side: each employee stores the identifier of their single department."
- q: "An N:M relationship between STUDENT and SUBJECT with the attribute mark is transformed into..."
  options: ["A foreign key in STUDENT", "A foreign key in SUBJECT", "A new table with both foreign keys and the mark", "A multivalued attribute"]
  answer: 2
  explain: "Every N:M relationship creates **its own table** with the keys of both entities (usually as a composite primary key) and the attributes of the relationship."
- q: "A department that has employees is deleted. The FK in EMPLOYEE has the set null policy. What happens?"
  options: ["The deletion is rejected", "The employees are deleted too", "The employees are left with dept_id set to NULL", "The employees move to another department"]
  answer: 2
  explain: "Set null keeps the child rows and empties their foreign key. It is only possible if the column allows nulls."
- q: "Why should primary keys be **stable** (never change)?"
  options: ["Because they cannot be written twice", "Because changing a referenced key forces every foreign key pointing to it to be updated, and many DBMSs do not propagate it", "Because primary keys do not allow text", "Because that avoids nulls"]
  answer: 1
  explain: "Changing a referenced primary key breaks referential integrity if the DBMS does not propagate the change. That is why **stable** keys, which never change, are preferred."
- q: "The rule \"a teacher cannot teach more than 20 hours a week\" should be..."
  options: ["Expressed with a row rule on the TEACHES table", "Documented as a constraint that cannot be represented and implemented with server-side programming (Unit 5)", "Ignored, since it is not part of the model", "Solved with a foreign key"]
  answer: 1
  explain: "It affects the **sum** of several rows. A row rule only sees the current row. It is documented (RA2.i) and checked with a query or a script (Unit 5)."
{{< /quiz >}}

## References

- Codd, E. F. (1970). "A Relational Model of Data for Large Shared Data Banks". *Communications of the ACM*, 13(6).
