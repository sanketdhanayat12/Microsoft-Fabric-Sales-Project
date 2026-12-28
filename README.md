# Microsoft-Fabric-Sales-Project
Developed an end-to-end Sales Analytics solution using Microsoft Fabric, implementing a complete data engineering and business intelligence workflow to transform raw sales data into actionable business insights.

Key Responsibilities & Implementation: 

Data Ingestion: Configured automated data ingestion from an HTTP source (RawSalesCSV) using Microsoft Fabric Data Pipeline (pl_ingest_sales).

Medallion Architecture: Designed and implemented a three-layer Medallion Architecture (Bronze, Silver, and Gold) using Microsoft Fabric Lakehouse.

Data Transformation: Developed PySpark notebooks to perform data cleansing, handling missing values, removing duplicates, standardizing data formats, and applying business transformation logic.

Data Enrichment: Integrated and enriched sales datasets to improve data consistency, reliability, and analytical readiness.

Data Modelling: Designed a Star Schema consisting of one Fact Table and four Dimension Tables to support efficient analytical queries and reporting.

Data Warehousing: Implemented the dimensional data model in Microsoft Fabric Data Warehouse, using T-SQL for data transformation, table creation, and analytical data preparation.

Power BI Integration: Connected the Fabric Warehouse to Power BI using DirectLake mode to enable efficient reporting on the underlying analytical data.

DAX & KPI Development: Created DAX measures for key business metrics, including Total Revenue, Total Orders, Average Order Value (AOV), and other sales performance indicators.

Interactive Dashboard: Developed an interactive Sales Analytics Dashboard featuring:

KPI cards for overall sales performance.

Regional revenue analysis using map visualizations.

Monthly and yearly sales trend analysis.

Product category and subcategory performance.

Region-wise sales comparisons and business insights.

Security Implementation: Configured Row-Level Security (RLS) to ensure Regional Managers can access only the sales data associated with their respective regions.

End-to-End Integration: Connected data ingestion, transformation, warehousing, semantic modelling, and reporting into a unified analytics solution.

Business Value:

Built a scalable analytics solution that enables business stakeholders to monitor sales performance, identify regional trends, evaluate product performance, and make data-driven decisions through interactive dashboards.

Tech Stack:

Microsoft Fabric | Fabric Data Pipeline | Lakehouse | Data Warehouse | Medallion Architecture | PySpark | Python | T-SQL | Star Schema | Delta Lake | Power BI | DirectLake | DAX | Semantic Model | Row-Level Security (RLS).
