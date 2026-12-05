---
title: "Theory · Entity/Relationship Model"
weight: 10
bookToc: true
math: true
---

# Unit 2 · Entity/Relationship Model (E/R and EER)


## Unit summary

**Overview:**
The **Enhanced Entity-Relationship (EER) model**, originally introduced by Peter Chen in 1976 and later refined with powerful semantic data-abstraction mechanisms, is the undisputed industry standard for **conceptual database design**.

Its main objective is to model and structure the semantics of real-world information in a completely abstract way, independent of the software or Database Management System (DBMS) used in the implementation phase. This unit analyses in depth the data design workflow, the basic components of the model (**strong and weak entities, classified attributes and relationships**), the detailed rules of **cardinality and integrity**, **generalisation and specialisation** hierarchies with attribute inheritance, the concept of **aggregation**, the formal calculation of cardinalities in **ternary relationships** and a structured 5-step methodology backed by complete real case studies.

{{< ra "RA2:a,b,e,f,i" >}}

### Schedule

This part of the unit takes **11 classroom hours** (7 of theory and 4 of practice). Each session is marked on the page with a coloured band.

{{< sesiones unidad="T2" horas="11" parte="Entity/Relationship model" >}}
items:
  - {h: 2, tipo: T, t: "The design life cycle. Strong and weak entities", ref: "§1 and §2.1"}
  - {h: 1, tipo: T, t: "Attributes and relationships: degree and roles", ref: "§2.2 and §2.3"}
  - {h: 1, tipo: T, t: "Minimum and maximum cardinalities", ref: "§2.4 · interactive lab"}
  - {h: 1, tipo: P, t: "Reading and writing cardinalities", ref: "Practical 2.2"}
  - {h: 1, tipo: P, t: "Municipal library: from requirements to diagram", ref: "Practical 2.1"}
  - {h: 1, tipo: T, t: "Advanced constraints and EER hierarchies", ref: "§3, §4.1 and §4.2 · interactive classifier"}
  - {h: 1, tipo: T, t: "Aggregation and ternary relationships", ref: "§4.3 and §4.4"}
  - {h: 1, tipo: T, t: "Methodology, worked examples, notations and tools", ref: "§5, §6 and §7"}
  - {h: 1, tipo: P, t: "Streaming platform", ref: "Practical 2.3"}
  - {h: 1, tipo: P, t: "EduGest conceptual model", ref: "§8 and EduGest-2 project"}
autonomo:
  - "Practical 2.4 (veterinary clinic with hierarchies)"
  - "Challenges 2.5 and 2.6, advanced challenges 2.7 to 2.10 (ambiguous interview, history, reverse engineering and comparing designs) and requirements challenges 2.11 to 2.14 (festival, publisher, aeronautical workshop and residents' association)"
  - "Exercise bank (30 problems)"
{{< /sesiones >}}

> [!NOTE]
> **How to study this unit.** Each theory session ends with a short check or an interactive lab. Use them **before** moving on to the practicals: if you cannot explain why a result comes out, read the section again.

### Learning objectives

When you finish this unit you will be able to:

- Analyse a requirements statement and identify entities, attributes, identifiers and relationships.
- Determine the degree and the (minimum and maximum) cardinalities of a relationship and justify them.
- Tell strong and weak entities apart, and model recursive and ternary relationships.
- Apply the EER extensions: generalisation/specialisation and aggregation.
- Represent the model with graphical tools and in different notations.
- Document the assumptions and constraints that the diagram cannot express.

{{< diagrama src="er-components.svg" caption="Main components of the Entity-Relationship model" >}}

---


{{< sesion n="1" h="2" tipo="t" >}}The design life cycle and entities{{< /sesion >}}

## 1. Stages in data analysis and design

### 1.1 The database design life cycle

Designing a database is not an improvised activity but a structured software engineering process that turns a real-world problem into efficient information structures without redundancy.

Trying to build a database directly in the DBMS (writing SQL `CREATE TABLE` code) without first doing rigorous conceptual modelling inevitably leads to **serious architectural mistakes**: badly structured tables, duplicated keys, loss of essential relationships and uncontrolled redundancy.

---

### 1.2 The four levels of abstraction

The full design process is divided into four successive, interconnected phases:

```mermaid
graph TD
    MR[1. Real world / Business requirements] --> MC[2. Conceptual model / EER schema]
    MC --> ML[3. Logical model / Relational schema]
    ML --> MF[4. Physical model / Tables and indexes in the DBMS]
```

1. **Real-world environment (requirements phase):**
   It consists of collecting, analysing and interpreting the organisation's information needs through interviews with users, existing forms, delivery notes and business rules. The result of this phase is a natural-language document called the **Software Requirements Specification (SRS)**.

2. **Conceptual model (EER conceptual schema):**
   The real-world specifications are summarised in a standardised graphical diagram (Enhanced Entity-Relationship diagram). This schema represents the semantic structure of the data completely **independently of the DBMS** and of the technology that will be used.

3. **Logical model (logical / relational schema):**
   The EER conceptual schema is transformed into the structures of the chosen DBMS paradigm. In relational databases, this means applying formal rules for mapping E/R to tables, primary keys (`PK`), foreign keys (`FK`) and **normalisation** processes (1NF, 2NF, 3NF).

4. **Physical model (SQL physical schema):**
   The logical tables are translated into executable code in the target DBMS (SQL DDL statements), defining the specific physical data types (`VARCHAR`, `NUMERIC`), storage methods, packing factor, partitioning and B-Tree/Hash indexes.

---

## 2. The Entity-Relationship (E/R) conceptual model

{{% curiosidad titulo="A 1976 paper that is still cited" %}}
Peter Chen published "The Entity-Relationship Model: Toward a Unified View of Data" in 1976 in the journal *ACM Transactions on Database Systems*. Almost half a century later, his rectangles, diamonds and ellipses are still the common language of conceptual design.
{{% /curiosidad %}}

### 2.1 Entities: strong, weak and instances

An **entity** is any object, person, place, abstract concept or event in the real world that has a distinguishable existence and about which the organisation needs to store information in the database.

- **Entity type (class or entity set):** The generic abstraction that defines the common structure of a group of homogeneous objects. It is drawn as a **rectangle** with the name in capital letters, singular and without abbreviations (e.g. `STUDENT`, `EMPLOYEE`, `INVOICE`).
- **Instance or occurrence:** A specific individual element that belongs to that entity type (e.g. within the entity `STUDENT`, one specific instance is the student with ID card `12345678A` called *Juan Pérez*).

#### Classifying entities by existence dependency

- **Strong entity (regular or main):**
  It has its own independent existence in the system. Its instances are uniquely identified by their own identifying attributes (primary key) without needing other entities (e.g. `CUSTOMER`, `PRODUCT`, `BOOK`).

- **Weak entity:**
  It cannot exist on its own in the database. Its presence depends on the prior existence of a main strong entity (called the *Owner* or *Parent entity*). If an instance of the strong entity is deleted, all the weak entity instances linked to it become meaningless and must be deleted in cascade. It is drawn with a **double rectangle**.

> [!NOTE]
> **Example of a weak entity:**
> The entity `COPY` with respect to the strong entity `BOOK`. The library owns the intellectual work "Don Quixote" (`BOOK`, strong), but physically has 5 copies on the shelf (`COPY`, weak). If the work stops being lent and is deleted from the database, all its associated physical copies disappear automatically.

{{< quiz >}}
- q: "In EduGest, which of these options should be modelled as an **entity** and not as an attribute?"
  options: ["The shift (M/A)", "The vocational module", "The academic year (2025-26)", "The final mark"]
  answer: 1
  explain: "A module has its own properties (code, name, hours) and many instances. The shift and the academic year are **values**, and the mark depends on the student-module pair."
- q: "If a `BOOK` is deleted, its `COPY` instances disappear. What dependency does this describe?"
  options: ["Existence dependency", "Identification dependency", "Inheritance", "Aggregation"]
  answer: 0
  explain: "The dependent rows make no sense without the strong row: it is an **existence** dependency. Identification dependency also requires the weak entity's key to include the strong one's."
{{< /quiz >}}

---

{{< sesion n="2" h="1" tipo="t" >}}Attributes and relationships{{< /sesion >}}

### 2.2 Attributes: classification, structure and domain

An **attribute** is each of the qualitative or quantitative properties, characteristics or qualities that describe an entity type or a relationship.

The **domain** of an attribute is the set of all the valid atomic values that the attribute can legally take (e.g. the domain of `birth_date` is the set of valid dates that are not in the future).

#### Full classification of attributes

1. **Main identifying attribute (primary key - PK):**
   An attribute or minimal set of attributes whose values guarantee that each instance in the entity can be told apart uniquely. It is shown by **underlining the attribute name**. An identifier can never take null values (`NOT NULL`).

2. **Alternative identifying attribute (alternative key):**
   A candidate attribute that could also uniquely identify each instance but has not been chosen as the primary key. It is shown with a **dashed underline** (e.g. in `PERSON`, if `person_id` is the PK, the `id_card` or the `social_security_number` are alternative keys).

3. **Descriptive attribute (simple or scalar):**
   A conventional attribute that gives descriptive, non-identifying information and stores a single atomic value (e.g. `name`, `price`, `age`).

4. **Composite (structured) attribute:**
   An attribute that can be broken down hierarchically into several simple sub-attributes with their own meaning. It is drawn as a tree of ellipses (e.g. the attribute `address` is divided into `street`, `number`, `floor`, `postcode` and `city`).

5. **Multivalued attribute:**
   An attribute that can hold a list of several values for the same entity instance. It is shown with a label $N$ on the attribute line or with a double ellipse (e.g. a person who has several `phone` numbers or several `email` addresses).

6. **Derived (calculated) attribute:**
   An attribute whose value is not stored physically but calculated dynamically from other attributes stored in the database (e.g. the attribute `age` is calculated by subtracting the `birth_date` from the current date). It is drawn with a **dashed ellipse**.

{{% details title="Hint: multivalued attribute or entity?" %}}
If for each value you need to store **information of its own** (for a phone, its type or whether it is the main one; for an address, the date it was added), it is no longer a simple multivalued attribute: it is a **weak entity** related to the original one. A multivalued attribute only works when each value is an isolated piece of data.
{{% /details %}}

---

### 2.3 Relationships: degree, meaning and role names

A **relationship** is a semantic association that connects two or more entity types in the model. It is drawn as a **diamond** labelled with a descriptive verb in capitals (e.g. `BUYS`, `WORKS`, `BELONGS`).

#### The degree of the relationship

The **degree** is the number of different entities that take part in the association:

- **Degree 1 — recursive (reflexive) relationship:** It links instances of an entity with the same entity. In these relationships you must give the **role name** that each participant plays in the association.
  - *Example:* The relationship `SUPERVISES` on the entity `EMPLOYEE`. One employee plays the role of *Boss* and other employees play the role of *Subordinates*.
- **Degree 2 — binary relationship:** It links two different entities (the most common form in modelling, e.g. `CUSTOMER` `PLACES` `ORDER`).
- **Degree 3 — ternary relationship:** It links three different entities at once (e.g. `TEACHER`, `SUBJECT` and `STUDENT_GROUP` in the relationship `TEACHES`).

---

{{< sesion n="3" h="1" tipo="t" >}}Minimum and maximum cardinalities{{< /sesion >}}

### 2.4 Cardinality constraints (minimum and maximum)

The **cardinality** of a relationship expresses the quantitative limits on how the entity instances take part in the association.

For each entity in a relationship, the cardinality is defined as a pair of values written in the format:
$$(Minimum\_cardinality, Maximum\_cardinality)$$

```text
ENTITY_A ──────(min_a, max_a)────── < RELATIONSHIP > ──────(min_b, max_b)────── ENTITY_B
```

#### 1. Minimum cardinality ($0$ or $1$)

- **$0$ (optional or partial participation):** An instance of the entity can exist in the database without being associated with any instance of the other entity.
- **$1$ (mandatory, total or existential participation):** Every instance of the entity must be associated with at least one instance of the other entity.

#### 2. Maximum cardinality ($1$ or $N$)

- **One-to-one relationship ($1:1$):** An instance of $A$ is related to at most one instance of $B$, and vice versa.
- **One-to-many relationship ($1:N$):** An instance of $A$ can be related to many instances of $B$, but an instance of $B$ can only be related to one of $A$.
- **Many-to-many relationship ($N:M$):** An instance of $A$ is related to many instances of $B$, and one of $B$ is related to many instances of $A$.

> [!TIP]
> **Mnemonic for reading cardinalities:**
> To determine the cardinality of `ENTITY_A` with respect to `ENTITY_B` in relationship `R`, ask yourself two questions while imagining you are an instance of `ENTITY_A`:
>
> 1. *With how many instances of `ENTITY_B` can an instance of `ENTITY_A` be associated at MINIMUM?* $\rightarrow$ **Minimum cardinality**.
> 2. *With how many instances of `ENTITY_B` can an instance of `ENTITY_A` be associated at MAXIMUM?* $\rightarrow$ **Maximum cardinality**.

> [!WARNING]
> **The most common mistake in the unit: reading the cardinality the wrong way round.** The same $(min, max)$ pair can go next to one entity or next to the opposite one depending on the book or the tool (see section 7.1). Before interpreting a diagram, **always turn it into a sentence**: "each ... is related to ... instances of ...".

#### Lab: read and build cardinalities

Change the values and watch how the diagram, the sentences, the type of relationship and the Mermaid syntax change.

{{< er-lectura >}}

{{< quiz >}}
- q: "In `WORKS_IN`, each employee is in exactly 1 department and each department has 0 or many employees. What type of relationship is it?"
  options: ["1:1", "1:N with DEPARTMENT on the \"1\" side", "1:N with EMPLOYEE on the \"1\" side", "N:M"]
  answer: 1
  explain: "Many employees share a single department: the '1' side is DEPARTMENT and the 'N' side is EMPLOYEE. The foreign key will go to EMPLOYEE (Unit 2)."
- q: "In crow's foot notation, which symbol next to `STUDENT` expresses \"a group has zero or many students\"?"
  options: ["`||`", "`|o`", "`o{`", "`|{`"]
  answer: 2
  explain: "The circle means minimum zero and the crow's foot maximum many. The symbol next to an entity counts **how many instances of that entity** are associated with one of the other."
{{< /quiz >}}

{{< sesion n="4" h="1" tipo="p" practica="2.2" >}}Reading and writing cardinalities{{< /sesion >}}

{{< sesion n="5" h="1" tipo="p" practica="2.1" >}}Municipal library: from requirements to diagram{{< /sesion >}}

Sessions 4 and 5 are done with the [unit practicals (Spanish)](https://lorenalresusta.github.io/GBD/tema2-diseno-logico/er-practicas/). Come prepared: you must have read up to here and tried the lab.

---

{{< sesion n="6" h="1" tipo="t" >}}Advanced constraints and EER hierarchies{{< /sesion >}}

## 3. Advanced constraints on relationships

In complex conceptual models with many crossing relationships between entities, advanced semantic constraints can be specified:

### 3.1 Exclusivity and exclusion

- **Exclusivity constraint:**
  It applies between two or more relationships ($R_1$ and $R_2$) that start from the same entity $A$. It says that an instance of $A$ can take part in relationship $R_1$ or in relationship $R_2$, but **never in both at the same time**.

  - *Real example:* A `TEACHER` can take part in the relationship `TEACHES` with a `COURSE` or in the relationship `ATTENDS` (as a student), but if they teach a course in a term, they cannot attend it as a student at the same time.
- **Exclusion constraint:**
  It says that if a specific pair of instances $(A_1, B_1)$ is linked through relationship $R_1$, that exact same pair is not allowed to be linked through relationship $R_2$.

---

### 3.2 Inclusiveness and inclusion

- **Inclusiveness constraint:**
  It says that for an instance of entity $A$ to take part in relationship $R_1$, it must also take part in relationship $R_2$.

- **Inclusion constraint:**
  It applies to the pairs of related instances. If the pair $(A_1, B_1)$ is associated through relationship $R_1$, that pair $(A_1, B_1)$ must already be related in $R_2$.

---

## 4. Model extensions (EER)

### 4.1 Generalisation and specialisation (inheritance)

The Enhanced Entity-Relationship (EER) model adds object-oriented concepts to manage hierarchies of entity classes:

{{< diagrama src="generalization-hierarchy.svg" caption="EER hierarchies: generalisation and specialisation" >}}

- **Supertype (generic entity):** The higher-level entity that holds the common attributes (including the primary key) and the general relationships shared by all the variants.
- **Subtype (specialised entity):** A lower-level entity that represents a specific subclass or variant of the supertype.
- **The inheritance principle:** Every subtype automatically inherits **all the attributes** (identifiers and descriptors) and **all the relationships** of the supertype. Subtypes only need to define their own attributes and relationships.
- **Specialisation (top-down approach):** A top-down design process that starts from a supertype entity and identifies specialised subgroups with their own properties.
- **Generalisation (bottom-up approach):** A bottom-up design process in which you notice several entities with repeated attributes and abstract a common supertype entity.

---

### 4.2 Classifying hierarchies (total/partial, disjoint/overlapping)

Depending on the rules for how supertype instances belong to the subtypes, there are two independent dimensions:

#### Dimension 1: coverage (total or partial)

- **Total ($T$):** Every instance of the supertype MUST belong to at least one of the subtypes.
- **Partial ($P$):** There can be instances of the supertype that do not belong to any specialised subtype.

#### Dimension 2: overlap (disjoint or overlapping)

- **Disjoint ($D$):** An instance of the supertype can belong to AT MOST one subtype (mutually exclusive subtypes).
- **Overlapping ($O$):** An instance of the supertype can belong to SEVERAL subtypes AT THE SAME TIME.

#### The four kinds of hierarchy

1. **Total and disjoint $(T, D)$:** Every instance of the supertype belongs to **one and only one** subtype.
   - *Example:* The entity `PERSON` divided into `MAN` and `WOMAN`.
2. **Partial and disjoint $(P, D)$:** An instance of the supertype may be in no subtype, but if it is, it can only belong to **one**.
   - *Example:* The entity `VEHICLE` specialised into `CAR` and `LORRY` (there may be vehicles in the database that are motorbikes with no specific subtype).
3. **Partial and overlapping $(P, O)$:** An instance may be in no subtype or belong to **several** at once.
   - *Example:* The entity `EMPLOYEE` specialised into `PROGRAMMER` and `MANAGER` (an employee can be just a programmer, or a programmer and a manager at the same time).
4. **Total and overlapping $(T, O)$:** Every instance must belong to at least one subtype and can be in **several** at the same time.

#### Lab: which hierarchy is it?

Set the rules (coverage and overlap) and tick which subtypes each employee belongs to: the table will tell you who breaks the hierarchy and which mapping strategies are valid.

{{< jerarquia >}}

{{< quiz >}}
- q: "Which mapping strategy is **not** valid for a partial, overlapping hierarchy?"
  options: ["A supertype table and one table per subtype", "A single table with a flag per subtype", "Only subtype tables", "All three are valid"]
  answer: 2
  explain: "With partial coverage there are supertype instances with no subtype, which would have no table to be stored in. \"Subtypes only\" is only allowed if the hierarchy is **total and disjoint**."
{{< /quiz >}}

---

{{< sesion n="7" h="1" tipo="t" >}}Aggregation and ternary relationships{{< /sesion >}}

### 4.3 Aggregation: modelling associations as entities

{{< diagrama src="aggregation-ternary.svg" caption="Aggregation and ternary relationship" >}}

**Aggregation** is an abstraction that lets you treat a relationship between two entities, together with those entities, as if it were a **higher-order entity (aggregate entity)**, so that this whole structure can in turn be related to a third entity.

#### Why is aggregation needed?

When you try to model a situation where a relationship only makes sense for certain combinations, without forcing a full ternary relationship.

> [!NOTE]
> **Classic example of aggregation:**
> Consider the relationship `MARRIED_TO` between the entities `MAN` and `WOMAN`. A civil marriage has to be registered at a `COURT`. Not every couple has a civil wedding (some marry in church). If we created a ternary relationship between `MAN`, `WOMAN` and `COURT`, we would wrongly force *every* marriage to record a court.
> **Solution with aggregation:** We wrap the relationship `MARRIED_TO` in an **aggregate entity** box called `MARRIAGE`. Then we relate the aggregate entity `MARRIAGE` to the entity `COURT` through the optional relationship `REGISTERED_AT`.

> [!TIP]
> **Aggregation or ternary?** Ask yourself: *can the relationship between the first two entities exist without the third one taking part?* If the answer is yes (not every marriage is registered at a court), you need **aggregation**. If the three participants are always inseparable in the fact you record (which teacher teaches which module to which group), it is a **ternary**.

---

### 4.4 Ternary relationships and formal cardinality analysis

A **ternary relationship** links three entities inseparably. To determine its cardinalities rigorously, you use the method of **fixing a pair of entities and analysing the range of the free end**:

#### Formal calculation method

We fix an instance of $A$ and an instance of $B$ at the same time, and ask:

- *With how many instances of $C$ can the pair $(A, B)$ be associated at minimum and at maximum?* $\rightarrow$ the $(min, max)$ pair on $C$.

#### Classification by maximum connectivity

1. **Connectivity $1:1:1$:**
   Any combination of two entities is associated with at most **one** instance of the third entity.

2. **Connectivity $1:1:N$:**
   The pair of entities $(A, B)$ is associated with **many** instances of $C$. However, the pairs $(A, C)$ and $(B, C)$ are associated with at most **one** instance of the remaining entity.

3. **Connectivity $1:N:M$:**
   The pair $(A, B)$ is associated with many instances of $C$, and the pair $(A, C)$ is associated with many instances of $B$. Only the pair $(B, C)$ is limited to a single instance of $A$.

4. **Connectivity $N:M:P$:**
   Any combination of pairs of two entities can be associated with **many** instances of the third, free entity.

---

{{< sesion n="8" h="1" tipo="t" >}}Methodology, examples and notations{{< /sesion >}}

## 5. Phases in building the conceptual schema

To produce a professional EER conceptual schema from a requirements text, apply a 5-step methodology:

1. **Step 1: Identify and select the entities:**
   Look for common nouns that represent objects with properties of interest. Discard nouns that represent simple values or instances.

2. **Step 2: Define primary keys and identifiers:**
   Give each entity unique identifying attributes (`PK`). Check whether there are weak entities that need composite keys with the strong entity.

3. **Step 3: Establish relationships and cardinalities:**
   Identify action verbs that connect the entities. For each relationship, carefully work out the $(min, max)$ cardinalities in both directions.

4. **Step 4: Assign attributes and domains:**
   Place the descriptive attributes in their entities. If an attribute depends on the combination of two entities (e.g. `rental_date` or `exam_mark`), it must be placed directly on the **relationship**.

5. **Step 5: Optimise and remove redundancy:**
   Review the diagram to detect redundant transitive relationships (relationships that can be deduced by combining other associations) and simplify the model.

---

{{% paso-a-paso titulo="From a requirements statement to an E/R diagram" %}}
{{% etapa titulo="1. Read the statement" %}}
"The library lends books to members. Several physical copies of each book are kept. A book can have several authors." Underline the **nouns** (candidate entities) and the **verbs** (candidate relationships).
{{% /etapa %}}
{{% etapa titulo="2. Entities" %}}
Candidates: library, book, member, copy, author. Is the library an entity? If there is only one, it is the context, not an entity: it is discarded. That leaves **BOOK, COPY, MEMBER, AUTHOR**.
{{% /etapa %}}
{{% etapa titulo="3. Identifiers" %}}
BOOK is identified by `isbn`; MEMBER by `member_number`; AUTHOR by `author_id`. COPY can only be told apart within its book: it is a **weak entity** with partial key `copy_number`.
{{% /etapa %}}
{{% etapa titulo="4. Relationships" %}}
AUTHOR–BOOK (*writes*), BOOK–COPY (*identifies*), MEMBER–COPY (*borrows*).
{{% /etapa %}}
{{% etapa titulo="5. Cardinalities" %}}
An author writes (0,N) books and a book is written by (1,N) authors → **N:M**. A book has (1,N) copies and each copy belongs to (1,1) book → **1:N**. A member borrows (0,N) copies and a copy is lent to (0,N) members over time → **N:M** with a `loan_date` attribute.
{{% /etapa %}}
{{% etapa titulo="6. Review" %}}
Does every entity have an identifier? Are there attributes that are really entities? Is any relationship missing? Compare it with the library diagram above.
{{% /etapa %}}
{{% /paso-a-paso %}}

## 6. Complete worked examples

### 6.1 Example 1: Bookshop and publishers

**Requirements statement:**
Design the conceptual schema to manage a bookshop. For each `BOOK` we know its ISBN (primary key), title, number of pages and price. Each book is published by a single `PUBLISHER` (code, name, address and phone). A publisher can publish many books. A book can be written by several `AUTHOR`s (code, name, nationality) and an author can write several books.

```mermaid
erDiagram
    PUBLISHER ||--o{ BOOK : PUBLISHES
    AUTHOR }|--|{ BOOK : WRITES

    PUBLISHER {
        int publisher_code PK
        string name
        string address
        string phone
    }
    BOOK {
        string isbn PK
        string title
        int num_pages
        decimal price
    }
    AUTHOR {
        int author_code PK
        string name
        string nationality
    }
```

---

### 6.2 Example 2: A company and its departments

**Requirements statement:**
Design a company's database. It stores information on each `EMPLOYEE` (employee number, ID card, name, address and start date). Employees are assigned to a `DEPARTMENT` (department code, name). An employee belongs to a single department and several employees work in a department. An employee can be the head of a department. The employees' `CHILD` records (a weak entity with child number and name) are kept to manage social benefits.

```mermaid
erDiagram
    DEPARTMENT ||--|{ EMPLOYEE : BELONGS_TO
    EMPLOYEE ||--o| DEPARTMENT : MANAGES
    EMPLOYEE ||--o{ CHILD : HAS

    DEPARTMENT {
        int dept_code PK
        string dept_name
    }
    EMPLOYEE {
        int emp_number PK
        string id_card
        string name
        date start_date
    }
    CHILD {
        int child_number PK
        string child_name
    }
```

---

### 6.3 Example 3: Organising a scientific conference

**Requirements statement:**
A scientific conference needs to organise its activities. Each `PARTICIPANT` is recorded (code, name, address, country). Participants can present a `PAPER` (identifying title, number of pages). A paper is written by one or more participants. Several participants are assigned to each paper as reviewers. Papers are presented in a `SESSION` (session number, date, time). A session hosts several papers but a paper is only presented in one session.

---

### 6.4 Example 4: The pastry company "PAVA S.A."

{{< diagrama src="eer-example-pava.svg" caption="EER diagram for PAVA S.A." >}}

#### PAVA S.A. model specification

1. **PRODUCT and INGREDIENT:** An $N:M$ relationship called `MADE_OF` with the descriptive attribute `percentage` to show how much of each ingredient goes into the recipe.
2. **FORMATS:** The entity `PRODUCT` is sold in different `PRODUCT_FORMAT`s (weight in grams and specific selling price).
3. **CUSTOMER and ORDER:** A `CUSTOMER` places many `ORDER`s. Each order includes several detail lines asking for specific units of a product in a given format.
4. **COMPETITORS:** A relationship tracking similar products launched by rival brands on the market.

---

## 7. Notations and modelling tools

The E/R model is **one**, but there are several ways of drawing it. It is important to recognise them because each tool uses its own (RA2.b).

| Notation | How it represents relationships | Cardinality | Where you will find it |
|---|---|---|---|
| **Chen** (original, 1976) | Diamond between the entities. Attributes in ovals | (min, max) pairs or 1/N next to each entity | Textbooks, exams, these notes |
| **Crow's foot** (Martin/IE) | A line between entities. Attributes inside the rectangle | Symbols at the ends: `\|` one, `o` zero, `<` many | draw.io, MySQL Workbench, Mermaid, Lucidchart |
| **Barker** | A solid (mandatory) or dashed (optional) line with a crow's foot | Line style and crow's foot | Oracle SQL Developer Data Modeler |
| **UML (class diagram)** | Associations between classes | Multiplicity `0..1`, `1`, `0..*`, `1..*` | Software engineering, CASE tools |

### 7.1 Equivalence between Chen and crow's foot notation

Always read the cardinality **from one entity towards the other**. In crow's foot notation, the symbol **next to an entity** shows how many instances of **that** entity are related to one instance of the entity at the other end.

| Chen (participation of the opposite entity) | Crow's foot | Reading |
|---|---|---|
| (0, 1) | `\|o` | zero or one |
| (1, 1) | `\|\|` | exactly one |
| (0, N) | `o{` | zero or many |
| (1, N) | `\|{` | one or many |

Example: "a **group** has **zero or many** students and a **student** belongs to **zero or one** group".

```mermaid
erDiagram
    STUDENT_GROUP |o--o{ STUDENT : "belongs to"
    STUDENT_GROUP {
        string group_code PK
        string shift
    }
    STUDENT {
        int student_id PK
        string student_number UK
        string name
    }
```

> [!WARNING]
> In Chen notation, some books place the (min, max) pair **next to the entity itself** and others **next to the opposite entity**. Before reading a diagram, check which convention it uses. In these notes, the (min, max) cardinality next to an entity indicates **how many instances of that entity** one instance of the other is related to.

### 7.2 Tools

| Tool | Type | Recommended use |
|---|---|---|
| **draw.io / diagrams.net** | Free, web and desktop | E/R diagrams in Chen and crow's foot notation. Integrates with VS Code and Git |
| **Oracle SQL Developer Data Modeler** | Free | Logical and relational model; generates Oracle DDL automatically (Unit 2 and Unit 3) |
| **ERDPlus** | Free web tool | Chen diagrams and automatic conversion to the relational model |
| **Mermaid** | Text to diagram | Diagrams in Markdown inside the repository (like the ones in these notes) |
| **Pencil and paper** | — | First sketches and exams. Still the fastest way to think |

> [!TIP]
> A graphical tool **does not design for you**. First reason out entities, relationships and cardinalities from the requirements; then move it to the tool. Keep the source file (`.drawio`, `.dmd`, `.md`) in the repository as well as the exported image.

---

{{< sesion n="9" h="1" tipo="p" practica="2.3" >}}Streaming platform{{< /sesion >}}

{{< sesion n="10" h="1" tipo="p" practica="EduGest-2" >}}EduGest conceptual model{{< /sesion >}}

## 8. Guided Case: the EduGest E/R Model

We apply the methodology from section 5 to part of the [EduGest requirements](/guia/proyecto-edugest#1-requirements-interview-with-the-head-of-studies): programmes, modules, groups and students.

### Step 1. Candidate entities

We underline the nouns in the requirements and ask whether each one has **its own properties** and **distinct instances**:

| Noun | Entity? | Reason |
|---|---|---|
| vocational programme | Yes | Has a code, name, level and hours |
| professional module | Yes | Has a code, name, year and hours |
| group | Yes | Has a code, shift, tutor |
| student | Yes | Many attributes of its own |
| academic year (2025-26) | No | It is a **value** that describes an enrolment. It becomes an attribute |
| shift | No | It is a value (M/A) of a group attribute |
| tutor | No (role) | It is a **teacher** playing a role: modelled as a relationship |

### Step 2. Identifiers

- `PROGRAMME`: `programme_code` (DAM, DAW...).
- `MODULE`: the official code **is not enough**, because 0484 appears in DAM and in DAW with different groups and teachers. Options: an artificial identifier `module_id`, or treat `MODULE` as a **weak entity** of `PROGRAMME` (identifier `code` + `programme_code`). Both are correct; we choose the artificial identifier and note that (`code`, `programme_code`) must be **unique**.
- `STUDENT_GROUP`: `group_code`. `STUDENT`: `student_number` (or an internal identifier).

### Step 3. Relationships and cardinalities

| Relationship | Question | Cardinality |
|---|---|---|
| PROGRAMME — *is made up of* — MODULE | How many modules does a programme have? How many programmes does a module belong to? | A programme has (0, N) modules (SMR has none yet); a module belongs to (1, 1) programme |
| PROGRAMME — *organises* — STUDENT_GROUP | | A programme has (0, N) groups; a group belongs to (1, 1) programme |
| STUDENT_GROUP — *belongs to* — STUDENT | | A group has (0, N) students; a student is in (0, 1) group |
| STUDENT — *enrols in* — MODULE | Can a student enrol in several modules? Can a module have several students? | N:M. Relationship attributes: academic year, date, exam sitting, mark |

### Step 4. Relationship attributes

The **mark** does not belong to the student (who has many) or to the module (taken by many): it depends on the student-module **pair** **and** on the academic year. That is why it goes in the *enrols in* relationship. Also, since a student can repeat a module in another year, the academic year is part of what identifies each enrolment.

### Step 5. Review

- Are there cycles? If a student belongs to a group and the group to a programme, a direct STUDENT-PROGRAMME relationship is **not** needed: it would be **redundant** (it can be deduced).
- Are there constraints the diagram does not capture? Yes: a student should only enrol in modules of their group's programme. It is recorded as a **textual constraint** (RA2.i).

```mermaid
erDiagram
    PROGRAMME ||--o{ MODULE : "is made up of"
    PROGRAMME ||--o{ STUDENT_GROUP : "organises"
    STUDENT_GROUP |o--o{ STUDENT : "belongs to"
    STUDENT ||--o{ ENROLMENT : "makes"
    MODULE ||--o{ ENROLMENT : "is the subject of"
    ENROLMENT {
        string academic_year
        date enrolment_date
        int sitting
        decimal final_mark
    }
```

> [!NOTE]
> Crow's foot notation has no diamonds, so the N:M relationship *enrols in*, which has attributes, is drawn as an intermediate entity `ENROLMENT`. In Chen notation it would be a diamond with the four attributes. Both represent the same thing.

---

## 9. Common Mistakes and Good Practice

| Common mistake | Why it is a mistake | How to avoid it |
|---|---|---|
| Modelling a value as an entity (`SHIFT`, `COLOUR`) | An entity needs properties and instances of interest of its own | Ask yourself what attributes it would have. If none, it is an attribute |
| Putting a relationship attribute in an entity (`mark` in `STUDENT`) | The attribute depends on both entities at once | If the value changes with the pair, it goes in the relationship |
| Using the name as identifier | Names repeat and change | Use stable codes or artificial identifiers |
| Redundant relationships (cycles in the diagram) | They create duplicated and inconsistent data | Check whether the relationship can be deduced from others |
| Cardinalities "by eye" | They produce badly designed tables in unit 2 | Always ask both questions (minimum and maximum) in both directions |
| Derived attributes (`age`) stored as normal attributes | They become out of date | Store `birth_date` and calculate the age |
| Inventing requirements | The design no longer answers the client | Record doubts as **assumptions** and validate them with the client |

**Good practice:** entity names in singular and capitals, relationships with verbs, a data dictionary with the meaning of each attribute and a list of **semantic assumptions** explaining the decisions the requirements leave unclear.

---

{{< tarjetas titulo="Review the unit 2 terms" >}}
- t: "Entity"
  d: "Real-world object about which information is stored."
- t: "Weak entity"
  d: "Entity that cannot be identified on its own: it depends on another."
- t: "Multivalued attribute"
  d: "Attribute that can have several values for the same instance."
- t: "Cardinality (min,max)"
  d: "Minimum and maximum number of instances with which an entity takes part in a relationship."
- t: "Generalisation"
  d: "Grouping similar entities into a supertype with the common attributes."
- t: "Aggregation"
  d: "Treating a relationship as if it were an entity so it can be related to another."
{{< /tarjetas >}}

## 10. Summary and Conclusions

- The **EER model** is the standard conceptual graphical language for abstracting real-world requirements into a rigorous database schema.
- **Weak entities** depend on a strong entity and form composite keys to guarantee existential integrity.
- **Generalisation/specialisation hierarchies** avoid duplication through the principle of **attribute inheritance**.
- **Aggregation** and **ternary relationships** make it possible to resolve complex association semantics without distorting cardinalities.
- A rigorous 5-step methodology ensures that the later translation to the **relational model** produces well-structured, normalised tables.
- The same model can be drawn in **Chen**, **crow's foot**, Barker or UML notation. Graphical tools help to represent it, but design decisions are reasoned from the requirements.
- Rules the diagram cannot express are documented as **textual constraints** to be implemented later.

---

## 11. Worked Exercises

### 1. Theory Question: Weak Entities

**Question:** Explain the difference between existence dependency and identification dependency in a weak entity.
{{% details title="Explained Solution" %}}
- *Existence dependency:* Occurs when the instances of the weak entity cannot survive in the database if the related strong entity instance is deleted (e.g. if a `CONTRACT` is deleted, its associated `PAYMENTS` disappear).
- *Identification dependency:* Occurs when the weak entity does not have an identifying attribute of its own sufficient to be a primary key, so it must combine its partial identifier (discriminator) with the primary key of the owning strong entity.
{{% /details %}}

---

### 2. EER Hierarchy Analysis

**Question:** In a company, the entity `EMPLOYEE` is specialised into `IT_STAFF` and `ADMIN_STAFF`. Classify the hierarchy by its constraints if it is established that:

- a) Every employee must be either IT staff or administrative staff.
- b) An employee can do IT and administrative work at the same time.

{{% details title="Explained Solution" %}}
- a) Since every employee must be in at least one subclass, the coverage is **Total ($T$)**.
- b) Since they can belong to both subclasses at once, the overlap is **Overlapping ($O$)**.
- **Resulting classification:** **Total and Overlapping $(T, O)$** hierarchy.
{{% /details %}}

---

### 3. EER Design Exercise

**Problem:** Design the conceptual schema for a hospital. It records `PATIENT` (social security number, name) and `DOCTOR` (registration number, name, speciality). A doctor sees many patients and a patient can be seen by different doctors. For each consultation, the `consultation_date` and the `diagnosis` must be recorded.

{{% details title="Explained Solution" %}}
- **Entities:** `PATIENT` (PK: `ssn`) and `DOCTOR` (PK: `registration_number`).
- **Relationship:** `SEES` between `DOCTOR` and `PATIENT`.
- **Cardinalities:**
  - `DOCTOR` with respect to `SEES`: $(0, N)$ (a doctor may not have seen any patients yet or may see many).
  - `PATIENT` with respect to `SEES`: $(1, N)$ (a patient must have been seen at least once and can be seen by several doctors).
- **Relationship attributes:** Since the same doctor can see the same patient on different dates with different diagnoses, the attributes `consultation_date` and `diagnosis` are placed directly on the $N:M$ relationship `SEES`.
{{% /details %}}

---

## 12. Self-Assessment

Answer the questions and press **Check**. Each answer includes an explanation.

{{< quiz >}}
- q: "In the E/R model, which design phase are we in?"
  options: ["Physical design", "Logical design", "Conceptual design", "Implementation"]
  answer: 2
  explain: "The E/R model represents reality **independently of the DBMS**: it is conceptual design. Moving to tables (Unit 2) is logical design."
- q: "An employee's date of birth is stored and we want to know their age. How is age modelled?"
  options: ["Composite attribute", "Derived attribute", "Multivalued attribute", "Weak entity"]
  answer: 1
  explain: "Age is **calculated** from the date of birth. Storing it as a normal attribute would make it go out of date."
- q: "A `COPY` is identified by its number within each `BOOK` (copy 1, 2, 3 of each book). What is `COPY`?"
  options: ["A weak entity by identification", "A strong entity", "A specialisation of BOOK", "A multivalued attribute"]
  answer: 0
  explain: "Its number is only unique **within** a book: it needs the key of `BOOK` to be identified. It is a weak entity by identification (and also by existence)."
- q: "A student enrols in several modules and each module has several students. Where does the `mark` attribute go?"
  options: ["In STUDENT", "In MODULE", "In the enrolment relationship", "In an independent MARK entity with no relationships"]
  answer: 2
  explain: "The mark depends on the student-module **pair** (and on the academic year). That is why it is an attribute of the relationship."
- q: "Every vehicle in a fleet is a car or a van, never both. What kind of hierarchy is it?"
  options: ["Partial and overlapping", "Total and disjoint", "Partial and disjoint", "Total and overlapping"]
  answer: 1
  explain: "**Total** because every vehicle belongs to some subclass; **disjoint** because it cannot belong to both at once."
- q: "In crow's foot notation, what does the symbol `o{` next to an entity indicate?"
  options: ["Exactly one", "Zero or one", "One or many", "Zero or many"]
  answer: 3
  explain: "The circle indicates the minimum is **zero** (optional participation) and the crow's foot that the maximum is **many**."
- q: "A company records which doctor sees which patient in which consulting room and on which date. Each doctor-patient pair can repeat in different rooms. Which type of relationship fits best?"
  options: ["Three independent binary relationships", "A ternary relationship", "A hierarchy", "A recursive relationship"]
  answer: 1
  explain: "The fact we want to record links doctor, patient and room **at the same time**. Three binary relationships would lose which doctor saw which patient in which room."
- q: "A diagram includes STUDENT–GROUP, GROUP–PROGRAMME and also STUDENT–PROGRAMME. What problem might it have?"
  options: ["None, more relationships give more information", "A redundant relationship that can be deduced from the other two", "A badly identified weak entity", "A hierarchy is missing"]
  answer: 1
  explain: "If a student's programme can be deduced from their group, the direct relationship is **redundant** and can cause inconsistencies (the student being in a DAM group and in the DAW programme)."
{{< /quiz >}}

## References

- Chen, P. P. (1976). "The Entity-Relationship Model: Toward a Unified View of Data". *ACM Transactions on Database Systems*, 1(1).
- Elmasri, R. and Navathe, S. B. *Fundamentals of Database Systems*. Pearson.
- [Mermaid: entity-relationship diagram syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html).
