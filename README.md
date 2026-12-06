# Entity Relationship Diagram (ERD)

**File:** `ERD_FINAL_1.pdf`
**Database:** Hospital Database (MySQL 8.0, exported as `hospital_database.sql`)

## Purpose
The ERD is the planning and design document for the hospital database. It illustrates the database tables, their attributes, primary keys, foreign keys and the relationships between different entities. The diagram helps explain how information relating to hospitals, doctors, patients, appointments, diseases, medications, prescriptions and laboratory results is organised and connected.

## How the ERD was created
1. The database was imported into MySQL Workbench 8.0.
2. The schema containing the hospital tables was selected.
3. **Database → Reverse Engineer** was used to generate the ERD from the existing database, so the diagram matches the implemented tables, keys and relationships.
4. The tables, columns and keys were reviewed, and the relationship lines were checked against the brief.
5. The tables were arranged so the relationships are easy to read, and a title and legend were added.
6. The diagram was exported as `ERD_FINAL_1.pdf` and saved in the repository.

## Tables

| Table | Purpose | Keys |
|---|---|---|
| `hospitals` | Name (unique), address, bed count, type, accreditation status and date, emergency service availability | PK `hospital_id` |
| `doctors` | Doctor details and the hospital they work at | PK `doctor_id`; FK `hospital_id` |
| `patients` | Patient details and the one doctor they are registered with | PK `patient_id`; FK `doctor_id` |
| `medications` | List of medications | PK `medication_id` |
| `prescriptions` | One medication for one patient, prescribed by one doctor on a date | PK `prescription_id`; FKs `patient_id`, `doctor_id`, `medication_id` |
| `diseases` | List of diseases | PK `disease_id` |
| `doctor_disease` | Which doctors specialise in which diseases | Composite PK (`doctor_id`, `disease_id`) |
| `disease_medication` | Which medications treat which diseases | Composite PK (`disease_id`, `medication_id`) |
| `appointments` | Scheduled appointments for a patient with a doctor | PK `appointment_id`; FKs `patient_id`, `doctor_id` |
| `lab_results` | Test type, result and date for a patient, requested by a doctor | PK `lab_result_id`; FKs `patient_id`, `doctor_id` |

## 4. Relationships
Every relationship is enforced in MySQL as a foreign key constraint.

**One-to-many**

| One | Many | Foreign key |
|---|---|---|
| `hospitals` | `doctors` | `hospital_id` |
| `doctors` | `patients` | `doctor_id` |
| `patients` | `appointments` | `patient_id` |
| `doctors` | `appointments` | `doctor_id` |
| `patients` | `lab_results` | `patient_id` |
| `doctors` | `lab_results` | `doctor_id` |
| `patients` | `prescriptions` | `patient_id` |
| `doctors` | `prescriptions` | `doctor_id` |
| `medications` | `prescriptions` | `medication_id` |

Each doctor works at one hospital, and each patient is registered with one doctor.

**Many-to-many (through junction tables)**
- **Doctors ↔ Diseases** through `doctor_disease`.
- **Diseases ↔ Medications** through `disease_medication`.

A many-to-many relationship cannot be stored directly in one table. Each junction table splits it into two one-to-many relationships, using its two foreign keys together as a composite primary key.

## 5. Data types and naming
- Table names are lowercase snake_case (for example `lab_results`).
- Primary keys are named `<table>_id`, and foreign keys use the same name as the key they reference.
- IDs are `VARCHAR(10)`, names and addresses are `VARCHAR`, dates are `DATE`, appointment times are `DATETIME`, bed count is `INT`, and the emergency service flag is `TINYINT(1)` (1 = available, 0 = unavailable).
- `hospital_name` is `UNIQUE`, and all columns are `NOT NULL` except `accreditation_date`.

## 6. Reading the diagram

| Symbol | Meaning |
|---|---|
| Yellow key | Primary key (PK) |
| Red diamond | Foreign key (FK) |
| Blue diamond | Regular attribute |
| Solid line | Identifying relationship: the foreign key is part of the child's primary key (junction tables) |
| Dashed line | Non-identifying relationship: the foreign key is not part of the child's primary key |
| Crow's foot | The "many" side of a relationship |

## 7. Relationships in the database
The ERD shows that the relationships required by the brief are set up in MySQL. All 9 one-to-many relationships are implemented as foreign key constraints, and the two many-to-many relationships use the junction tables `doctor_disease` and `disease_medication`. Because the diagram was generated from the database, it confirms that the implemented relationships match the design.
