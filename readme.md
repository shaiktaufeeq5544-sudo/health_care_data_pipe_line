# Healthcare DLT Medallion Pipeline

## 📌 Project Overview
This project implements a  for healthcare data using **Databricks DLT**.  
Data flows through **Bronze → Silver → Gold layers**, with data quality checks, transformations, and aggregations applied at each stage.  
The pipeline is designed to handle **streaming and batch data**, while maintaining **historical and clean datasets** for analytics.

---

## 🛠 Tech Stack
- **Databricks DLT**  
- **Delta Lake**  
- **SQL**  
- **Unity Catalog**  
- **Databricks Expectations** (for data quality)  
- **Databricks Workflows**  

---

## 🔹 Project Workflow
![Workflow](images/workflow.png)

1. **Bronze Layer** – Ingest raw data (`raw_patients`, `raw_diagnosis_map`)  
2. **Silver Layer** – Cleanse, validate, and enrich data using **constraints / Expectations**  
3. **Gold Layer** – Aggregate patient statistics for analytics (by diagnosis and gender)  
4. **Automation** – Orchestrate the full pipeline using **Databricks Workflows**  

---


