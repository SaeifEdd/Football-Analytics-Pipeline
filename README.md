# Sports Analytics Pipeline

## Overview
This project implements a **simple end-to-end football analytics data pipeline**.  
It ingests data from a sports API, stores raw data as Parquet files, loads it into DuckDB for analytics, and exposes insights through a Streamlit dashboard.

The project focuses on **clean architecture, incremental ingestion, and SQL-based analytics**, without overengineering.

---

## Architecture
![Architecture Diagram](docs/architecture.png)
---

## Tech Stack
- **DLT** – API ingestion and incremental loading  
- **Parquet** – efficient columnar storage  
- **DuckDB** – lightweight analytical database  
- **SQL** – data transformations and aggregations  
- **Streamlit** – interactive analytics dashboard  

---

## How to Run (High Level)
1. Obtain an API key from the data provider  
2. Create a `.env` file based on `.env.example`  
3. Run ingestion pipelines to generate Parquet files  
4. Load data into DuckDB and run SQL transformations  
5. Start the Streamlit dashboard  

---

## Purpose
This project is designed as a **learning project** to practice data engineering skills:
- API ingestion
- Incremental data loading
- Analytical data modeling
- SQL-driven insights
- Lightweight data visualization