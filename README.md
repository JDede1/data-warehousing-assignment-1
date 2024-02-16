# INFO531 – Data Warehousing & Analytics in the Cloud

## Assignment 1: Conceptual, Logical, and Physical Data Models

**Course:** Master’s in MIS/ML, University of Arizona
**Due date:** **February 16, 2024**
**Repo:** `data-warehousing-assignment-1`

---

## What’s in this repository

```
├── Dataset
│   └── employee_data.xlsx
├── INFO531_Assignment_Weeks1_2.pdf
└── README.md
```

> **Submission requirement (per assignment brief):**
> “Submit your data models (Conceptual, Logical, and Physical) in a **Word document or PDF** file (screenshots from MS Visio / Lucidchart).”
> In this repo we place that file at `INFO531_Assignment_Weeks1_2.pdf`.

---

## Problem background (summary)

A small business wants to **organize employee–department–equipment–training data** now kept in a spreadsheet.
Notes captured in the workbook:

* Employees belong to **Functional Business Units (departments)**.
* Employees may need **multiple equipment items**; each equipment has an **estimated price**.
* Employees have **training needs** mapped to **Training Available**.
* **Trainers are not employees** (separate entity).

---

## Grading criteria mapping (how the repo meets Q1–Q3)

### Q1 — **Conceptual Model**

* **Entities** (minimum set derived from the spreadsheet):

  * `Employee`
  * `BusinessUnit`
  * `Equipment`
  * `Training`
  * `Trainer`
* **Relationships**

  * `BusinessUnit (1) —— (M) Employee`
  * `Employee (M) —— (M) Equipment` via *needs* (use junction in logical model)
  * `Employee (M) —— (M) Training` via *training needs* (junction in logical model)
  * `Training (M) —— (M) Trainer` (trainers deliver trainings; junction in logical model)

> Deliverable: **Conceptual ERD** (high-level, no attributes).

---

### Q2 — **Logical Model** (normalized, keys added)

* **Entities with key attributes**

  * `Employee(employee_id)`
  * `BusinessUnit(business_unit_id)`
  * `Equipment(equipment_id)`
  * `Training(training_id)`
  * `Trainer(trainer_id)`
* **Junction (associative) tables to resolve M:N**

  * `EmployeeEquipment(employee_id, equipment_id)`
  * `EmployeeTraining(employee_id, training_id)`
  * `TrainingTrainer(training_id, trainer_id)`
* **Non-key attributes (examples)**

  * `Employee`: first_name, last_name, phone, street_address, hire_date
  * `BusinessUnit`: unit_name
  * `Equipment`: equipment_name, estimate_price
  * `Training`: training_title, category
  * `Trainer`: first_name, last_name, organization (if external), phone/email
* **Normalization**

  * 3NF: catalogs separated (equipment/training/business_unit), junctions hold only FKs, no repeating groups or multi-valued fields from the spreadsheet remain.

> Deliverable: **Logical ERD** (entities + PK/FK + non-key attributes).

---

### Q3 — **Physical Model** (datatypes & constraints)

Use clear, conventional names (snake_case table/column names; singular table names; `_id` for keys).

**Suggested DDL (starter)** — place in `models/physical_model.sql`:

```sql
-- Catalogs
CREATE TABLE business_unit (
  business_unit_id SERIAL PRIMARY KEY,
  unit_name        VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE equipment (
  equipment_id   SERIAL PRIMARY KEY,
  equipment_name VARCHAR(100) NOT NULL UNIQUE,
  estimate_price DECIMAL(10,2) CHECK (estimate_price >= 0)
);

CREATE TABLE training (
  training_id    SERIAL PRIMARY KEY,
  training_title VARCHAR(150) NOT NULL UNIQUE,
  category       VARCHAR(80)
);

CREATE TABLE trainer (
  trainer_id  SERIAL PRIMARY KEY,
  first_name  VARCHAR(60) NOT NULL,
  last_name   VARCHAR(60) NOT NULL,
  phone       VARCHAR(25),
  email       VARCHAR(120)
);

-- Core
CREATE TABLE employee (
  employee_id       SERIAL PRIMARY KEY,
  first_name        VARCHAR(60)  NOT NULL,
  last_name         VARCHAR(60)  NOT NULL,
  phone             VARCHAR(25),
  street_address    VARCHAR(200),
  hire_date         DATE,
  business_unit_id  INT NOT NULL REFERENCES business_unit(business_unit_id)
);

-- Junctions
CREATE TABLE employee_equipment (
  employee_id  INT NOT NULL REFERENCES employee(employee_id) ON DELETE CASCADE,
  equipment_id INT NOT NULL REFERENCES equipment(equipment_id),
  PRIMARY KEY (employee_id, equipment_id)
);

CREATE TABLE employee_training (
  employee_id INT NOT NULL REFERENCES employee(employee_id) ON DELETE CASCADE,
  training_id INT NOT NULL REFERENCES training(training_id),
  PRIMARY KEY (employee_id, training_id)
);

CREATE TABLE training_trainer (
  training_id INT NOT NULL REFERENCES training(training_id) ON DELETE CASCADE,
  trainer_id  INT NOT NULL REFERENCES trainer(trainer_id),
  PRIMARY KEY (training_id, trainer_id)
);
```

**Datatype & constraint notes**

* `VARCHAR` sizes are conservative and can be tuned.
* Monetary values use `DECIMAL(10,2)` with a non-negative check.
* `ON DELETE CASCADE` is used on junctions to keep referential integrity.
* Add unique constraints where the spreadsheet codes in brackets (e.g., “Headsets [2]”) represent business keys.

---

## How to produce the final PDF for submission

1. **Build diagrams** in **MS Visio**, **Lucidchart**, or **draw.io/diagrams.net**:

   * Conceptual: entities + relationships only.
   * Logical: add attributes, PK/FK, and junction tables (normalized).
   * Physical: apply datatypes and constraints; keep naming conventions.
2. **Export each diagram** to PNG/SVG and paste screenshots into a **single Word doc or PDF**.

---

## How to use this repo

* Place the original Excel file in `data/` (done).
* Create your diagrams and SQL using the structure above.
* Export **one PDF** with all three models to `INFO531_Assignment_Weeks1_2.pdf`.
* Commit and push.

---

## Checklist before submission

* [ ] Conceptual ERD: entities & relationships match the problem.
* [ ] Logical ERD: PKs/FKs, non-key attributes, junction tables, normalized.
* [ ] Physical ERD: datatypes, constraints, naming conventions applied.