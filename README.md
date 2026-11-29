# Hospital Business Intelligence Dashboard

> An end-to-end hospital analytics solution integrating **MySQL** with **Power BI**, consolidating data across **15 relational tables** into **5 interactive dashboards** for real-time operational, clinical, financial, and inventory insights.

---

## Project Overview

This project transforms raw hospital operational data stored in MySQL into a Power BI Business Intelligence solution. Two SQL views flatten 15 normalized tables into Power BI-ready datasets, which are then modeled using a star schema and visualized through 5 dashboards covering patient care, doctor performance, bed/room occupancy, billing & finance, and medical inventory.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Database | MySQL 8.0 |
| BI & Visualization | Microsoft Power BI Desktop |
| Data Connectivity | MySQL ODBC Connector |
| Query Language | SQL (Multi-table JOINs / Views) |
| Data Modeling | Star Schema (Power BI Relationships) |
| Measures | DAX (15+ calculated measures) |

---

## Repository Structure

```
Hospital-Dashboard/
│
├── Hospital_Dashboard.pbix    # Power BI file — all 5 dashboards + data model + DAX
├── patient_info.sql           # SQL view — joins 9 tables: patient, doctor, beds, rooms,
│                              #   department, satisfaction_score, surgery, appointment, hospital_bills
├── medical_stock.sql          # SQL view — joins medical_stock + supplier
└── README.md
```

---

## SQL Views

### `patient_info.sql` — Core Clinical & Operational View

Flattens **9 tables** into one Power BI-ready flat view using LEFT JOINs:

```
patient → satisfaction_score   (1:1 — one rating per patient)
patient → surgery               (1:1 — surgical record per patient)
patient → hospital_bills        (1:1 — billing record per patient)
patient → beds → rooms          (bed assignment → room details)
rooms   → department            (room belongs to a department)
patient → appointment → doctor  (patient's assigned doctor via appointment)
```

**Columns exposed:** patient demographics, admission/discharge dates, admission status (Admitted vs Discharged via CASE WHEN), doctor profile, bed details, room type & charges, department, satisfaction rating, surgery details, full billing breakdown (room/surgery/medicine/test/doctor fees, discount, payment status).

### `medical_stock.sql` — Inventory View

Joins `medical_stock` with `supplier` to produce a single inventory record per medicine including cost price, unit price, stock qty, expiry date, batch number, reorder level, and supplier name.

---

## Database Schema — 15 Tables

### Patient & Clinical (5 tables)

| Table | Key Columns |
|---|---|
| `patient` | patient_id, name, age, gender, blood_group, admission_date, discharge_date, status |
| `doctor` | doctor_id, name, specialization, department, experience_years, salary, availability |
| `appointment` | appointment_id, patient_id, doctor_id, appointment_date, status |
| `surgery` | surgery records linked to appointments — date, time, status, reason, notes |
| `satisfaction_score` | satisfaction_id, patient_id, rating (1–5 stars), feedback |

### Operational (3 tables)

| Table | Key Columns |
|---|---|
| `beds` | bed_id, patient_id, room_id, occupied_from, occupied_till, status |
| `rooms` | room_id, department_id, room_type, floor, capacity, daily_charge, maintenance_cost |
| `department` | department_id, name, total_staff |

### Financial & Inventory (4 tables)

| Table | Key Columns |
|---|---|
| `hospital_bills` | bill_id, patient_id, room_charges, surgery_charges, medicine_charges, test_charges, doctor_fees, discount, total_amount, paid_amount, payment_status |
| `medical_stock` | medicine_id, name, category, supplier_id, cost_price, unit_price, stock_qty, expiry_date, reorder_level |
| `supplier` | supplier_id, name, contact details |

### Additional (3 tables)
> `appointment`, `satisfaction_score`, `surgery` — referenced above but serve as bridge/detail tables in the schema

---

## Data Model — Star Schema

`patient` acts as the central fact hub; all clinical and financial tables radiate from it:

```
satisfaction_score ─┐
surgery            ─┤
hospital_bills     ─┼──► patient ──► appointment ──► doctor
beds               ─┘        │
                             └──► rooms ──► department

medical_stock ──► supplier
```

**Key Relationships:**
- `patient.patient_id` → `satisfaction_score`, `surgery`, `hospital_bills`, `beds` (1:Many)
- `beds.room_id` → `rooms.room_id` (Many:1)
- `rooms.department_id` → `department.department_id` (Many:1)
- `appointment.doctor_id` → `doctor.doctor_id` (Many:1)
- `medical_stock.supplier_id` → `supplier.supplier_id` (Many:1)

---

## KPIs & DAX Measures (15+)

### Patient Dashboard
| Measure | Logic |
|---|---|
| Total Patients | `COUNT(patient_id)` |
| Currently Admitted | Patients with active bed assignment (`CASE WHEN bed_id IS NULL`) |
| Avg Length of Stay | `AVG(discharge_date − admission_date)` |
| Avg Satisfaction Score | `AVG(satisfaction_rating)` |
| Discharge Rate % | `Discharged / Total × 100` |

### Operational Dashboard
| Measure | Logic |
|---|---|
| Bed Occupancy Rate % | `Occupied beds / Total beds × 100` |
| Room Utilization by Type | `Occupied rooms / Total rooms per type` |
| Surgery Completion Rate % | `Completed / Scheduled × 100` |
| Doctor Availability Rate % | `Available doctors / Total doctors × 100` |

### Financial Dashboard
| Measure | Logic |
|---|---|
| Total Revenue | `SUM(total_amount)` |
| Net Revenue | `SUM(total_amount − discount)` |
| Collection Efficiency % | `SUM(paid_amount) / SUM(total_amount) × 100` |
| Pending Receivables | `SUM` of unpaid/partial bills |
| Avg Bill per Patient | `Total Revenue / COUNT(billed patients)` |

### Inventory Dashboard
| Measure | Logic |
|---|---|
| Total Stock Value | `SUM(stock_qty × cost_price)` |
| Items Below Reorder Level | `stock_qty < reorder_level` |
| Expiry Alerts (90 days) | `expiry_date ≤ TODAY() + 90` |
| Gross Margin % | `(unit_price − cost_price) / unit_price × 100` |

---

## 5 Dashboards

| # | Dashboard | Key Visuals |
|---|---|---|
| 1 | **Patient Overview** | Total patients, demographics (age/gender/blood group), admission trends, satisfaction distribution, discharge rate |
| 2 | **Doctor & Department** | Doctor performance by department, appointment volume, availability rate, experience vs. patient load |
| 3 | **Bed & Room Occupancy** | Bed occupancy heatmap, room type utilization, floor-wise capacity, maintenance cost analysis |
| 4 | **Billing & Finance** | Revenue breakdown by category (surgery/room/medicine/test), collection efficiency, payment method split, What-If commission calculator |
| 5 | **Medical Inventory** | Stock levels vs reorder thresholds, expiry alerts, gross margin by medicine category, supplier analysis |

**Dashboard Features:** Dynamic slicers (date range, department, doctor, room type), conditional formatting, heatmaps, drill-through, and a What-If parameter for commission scenario modeling.

---

## Key Findings

- **Surgery charges** are the dominant revenue source, consistently outpacing room, medicine, test, and doctor fee categories.
- **ICU and private rooms** have significantly higher occupancy rates than general wards, indicating higher demand for specialized care.
- **Age group 31–60** represents the core patient demographic, particularly for surgical and specialist services.
- **Satisfaction ratings skew high** (4–5 stars most frequent), reflecting positive patient experience overall.
- **Medicine stock and admission peaks** are correlated — spikes in medicine sales align with seasonal admission surges.
- **Some test result fields** are blank/incomplete, indicating gaps in diagnostic data capture that need resolution.

---

## Setup & Usage

**Prerequisites:** MySQL 8.0+, Power BI Desktop, MySQL ODBC Connector

```sql
-- 1. Load your hospital database schema and seed data into MySQL

-- 2. Create the SQL views
SOURCE patient_info.sql;
SOURCE medical_stock.sql;
```

**3. Connect Power BI:**
Open `Hospital_Dashboard.pbix` → **Home → Transform Data → Data Source Settings** → update MySQL server name & credentials → **Refresh All**

---

> *Built to bring data-driven decision making to healthcare operations.*
