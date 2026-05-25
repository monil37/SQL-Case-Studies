# 🏥 Hospital Data Cleaning and Analysis (SQL Case Study)

## 📖 Project Overview
This project is an end-to-end SQL case study focused on hospital data management. It involves cleaning raw dimensional data, consolidating partitioned yearly fact tables, and performing comprehensive exploratory data analysis (EDA). The primary goal is to extract actionable insights regarding patient demographics, hospital revenue, departmental performance, and quality of care.

## 🛠️ Tech Stack
- **Database Engine:** MySQL (utilizes functions like `TIMESTAMPDIFF`, `DAYNAME`, and `DATE_FORMAT`)
- **Language:** SQL (CTEs, Window Functions, Aggregations, Data Definition Language)

## 🗄️ Database Schema

![Hospital Database ER Diagram](database_diagram.png)

The database follows a Star Schema design with the following key tables:
- **Fact Table:** `PatientVisits` (Consolidated from 2020-2025 records)
- **Dimension Tables:** `Dim_Patient`, `Dim_Doctor`, `Dim_Department`, `Dim_Diagnosis`, `Dim_Treatment`, `Dim_PaymentMethod`

## 🧹 Phase 1: Data Cleaning & Integration
The data preprocessing logic is handled in `Hospital_DataCleaning.sql`:
- **Patient Data Standardization:** 
  - Removed records with missing first names.
  - Formatted names into Title Case and merged them into a clean `FullName` column.
  - Standardized `Gender` values to 'Male' or 'Female'.
  - Parsed the comma-separated `CityStateCountry` string into three distinct columns (`City`, `State`, and `Country`).
- **Department Data Cleanup:** 
  - Filtered out records with missing categories.
  - Reorganized the schema by dropping unused fields and elevating `Specialization` to act as the primary `DepartmentName`.
- **Data Consolidation (ETL):** 
  - Merged four separate yearly visit tables (`PatientVisits_2020_2021`, `2022_2023`, `2024`, `2025`) into a single unified `PatientVisits` fact table using `UNION ALL`.
  - Established Primary and Foreign Key constraints to ensure strict referential integrity.

## 📊 Phase 2: Exploratory Data Analysis (EDA)
The analysis phase is located in `Hospital_DataExploration.sql` and contains 10 complex queries designed to answer critical business questions:
1. **Patient Volume:** Counted the distinct number of patients treated by each doctor.
2. **Financial Reporting:** Analyzed revenue and total visits segmented by payment methods.
3. **Demographic Analysis:** Categorized patients into dynamic age groups (Teen, Young Adult, Adult, Senior) based on their DOB at the time of visit, calculating the average bill amount per group.
4. **Departmental Performance:** Calculated total generated revenue and visit volumes for each medical department.
5. **Revenue Ranking:** Ranked departments by total revenue strictly within their specific medical categories using Window Functions (`RANK() OVER`).
6. **Quality of Service:** Evaluated average satisfaction scores and wait times per department.
7. **Operational Trends:** Compared hospital footfall between weekdays and weekends to assess capacity requirements.
8. **Growth Tracking:** Calculated total monthly visits alongside a rolling cumulative total (Running Total) using Window Functions.
9. **Doctor Evaluations:** Identified top-rated doctors based on average satisfaction scores, filtering for those with a minimum of 100 patient visits.
10. **Medical Insights:** Found the most commonly prescribed treatment for each distinct diagnosis using Common Table Expressions (CTEs) and ranking functions.

### 📸 Query Outputs
Below are the snapshots of the insights generated from SQL queries:

- **Q1: Patient Volume** <br> ![Q1](Query_Outputs/Q1.png)
- **Q2: Financial Reporting** <br> ![Q2](Query_Outputs/Q2.png)
- **Q3: Demographic Analysis** <br> ![Q3](Query_Outputs/Q3.png)
- **Q4: Departmental Performance** <br> ![Q4](Query_Outputs/Q4.png)
- **Q5: Revenue Ranking** <br> ![Q5](Query_Outputs/Q5.png)
- **Q6: Quality of Service** <br> ![Q6](Query_Outputs/Q6.png)
- **Q7: Operational Trends** <br> ![Q7](Query_Outputs/Q7.png)
- **Q8: Growth Tracking** <br> ![Q8](Query_Outputs/Q8.png)
- **Q9: Doctor Evaluations** <br> ![Q9](Query_Outputs/Q9.png)
- **Q10: Medical Insights** <br> ![Q10](Query_Outputs/Q10.png)

---

## 🚀 How to Run the Project
1. **Insert Base Data:** Execute `Hospital_Insert_Dept_Treatment_Diagnosis_PayMethod_Data.sql` to populate the foundational dimension tables.
2. **Clean & Merge:** Run `Hospital_DataCleaning.sql` to apply transformation rules and create the consolidated `PatientVisits` fact table.
3. **Analyze:** Execute the queries within `Hospital_DataExploration.sql` to extract the business insights.

---

**Thank you and have a great day!**
