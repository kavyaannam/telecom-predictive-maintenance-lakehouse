# Telecom Predictive Maintenance Lakehouse

## Problem
Give operations teams a consolidated view of tower health so they can prioritize maintenance and respond to outages faster.

## Approach
- Ingested CRM records, IoT sensor readings, and weather API data with Azure Data Factory and Apache Airflow.
- Built Bronze, Silver, and Gold layers with Azure Databricks and Delta Lake.
- Optimized PySpark workloads with adaptive query execution and partition tuning.
- Validated missing readings, duplicates, and schema inconsistencies using Python, SQL, and Delta Lake.
- Correlated sensor and weather data to flag potential failures and delivered Gold-layer tables, Power BI dashboards, and Synapse reports.

## Results
Processed 5M+ records daily, improved data freshness by 40%, reduced ETL failures by 30%, and shortened outage response time by 15%.
