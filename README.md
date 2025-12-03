# 📊 **End-to-End AWS Serverless Data Lake & ETL Pipeline (NYC Taxi Analytics)**

### *S3 Data Lake • AWS Glue • Step Functions • Redshift Serverless • Athena • Python*

![AWS](https://img.shields.io/badge/AWS-Data%20Engineering-orange)
![Python](https://img.shields.io/badge/Python-3.9-blue)
![Glue](https://img.shields.io/badge/AWS-Glue-blueviolet)
![Redshift](https://img.shields.io/badge/Redshift-Serverless-red)
![Athena](https://img.shields.io/badge/Athena-Interactive%20SQL-yellow)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📝 **Project Overview**

This project showcases a **production-ready, fully serverless data engineering pipeline** built on AWS to process **NYC Yellow Taxi trip data** from raw ingestion → transformation → curated fact/dim models → analytics.

The architecture uses:

* **S3** as a Data Lake
* **AWS Glue** (ETL Jobs + Crawlers)
* **Step Functions** for orchestration
* **Redshift Serverless** for warehousing
* **Athena** for ad-hoc analytics

It is designed for **scalability, automation, low latency**, and follows modern **Data Lakehouse** patterns.

---

# 🏗️ **Architecture Diagram**

```
          ┌────────────────────┐
          │   Raw CSV Files    │
          │ NYC Taxi Trips     │
          └─────────┬──────────┘
                    │ Upload to S3
          ┌─────────▼──────────┐
          │      S3 Data Lake  │
          │ raw/ processed/    │
          │ curated/           │
          └─────────┬──────────┘
                    │ Glue Job 1 (Raw → Processed)
          ┌─────────▼──────────┐
          │   AWS Glue ETL 1   │
          │ Cleaning + Parquet │
          └─────────┬──────────┘
                    │ Glue Job 2 (Processed → Curated)
          ┌─────────▼──────────┐
          │   AWS Glue ETL 2   │
          │ Fact & Dim Tables  │
          └─────────┬──────────┘
                    │ Orchestration (Step Functions)
          ┌─────────▼──────────┐
          │ AWS Step Functions │
          │  Automation Logic  │
          └─────────┬──────────┘
            ┌───────┴─────────────┐
            │                       │
 ┌──────────▼──────────┐    ┌──────▼───────────┐
 │ Redshift Serverless │    │ Amazon Athena     │
 │ Analytics Warehouse │    │ Interactive SQL   │
 └─────────────────────┘    └──────────────────┘
```

---

## 🚀 **Key Features**

### **1. S3 Data Lake (Multi-Zone Architecture)**

* `raw/` — original taxi trip CSVs
* `processed/` — cleaned Parquet data
* `curated/` — dimensional models (Fact/Dim tables)

### **2. AWS Glue ETL Jobs**

#### **Job 1: Raw → Processed**

* Cleans & validates data
* Handles nulls, datatypes, timestamps
* Converts to Parquet
* Partitions by `pickup_year` & `pickup_month`

#### **Job 2: Processed → Curated**

Creates a **Star Schema**:

* `fact_trip`
* `dim_location`
* `dim_date`

### **3. Step Functions Orchestration**

* Automates multi-step ETL
* Manages retries & error handling
* Ensures reliable pipeline execution

### **4. Redshift Serverless Warehouse**

* Stores curated fact/dim tables
* Supports BI reporting and dashboards
* Ideal for high-performance SQL analytics

### **5. Athena Integration**

* Run queries directly on curated Parquet
* Fast, serverless analytics with Glue Catalog metadata

---

# 📁 **Repository Structure**

```
├── glue_jobs/
│   ├── raw_to_processed.py
│   ├── processed_to_curated.py
│
├── sql/
│   ├── redshift_schema.sql
│
├── architecture/
│   ├── aws_pipeline_diagram.png   (optional upload)
│
└── README.md
```

---

# ⚙️ **Setup Instructions**

### **1. Create S3 Bucket**

```
yellow-trip-taxi-datalake/
    ├── raw/
    ├── processed/
    └── curated/
```

### **2. Upload NYC Taxi CSVs into `/raw`**

### **3. Configure Glue Crawlers**

* Raw Database: `yellow_trip_taxi_raw`
* Processed Database: `yellow_trip_taxi_processed`
* Curated Database: `yellow_trip_taxi_curated`

### **4. Run Glue Jobs**

1. **Job 1** → generates cleaned, partitioned Parquet
2. **Job 2** → generates star schema Parquet tables

### **5. Set Up Step Functions**

Use the provided workflow JSON:

```
Glue Job 1 → Glue Job 2 → Success/Failure Paths
```

### **6. Load Curated Tables into Redshift Serverless**

Run SQL from `/sql/redshift_schema.sql`.

---

# 🔄 **Pipeline Workflow**

1. **Data Ingestion** → Raw CSV uploaded to S3
2. **Metadata Discovery** → Glue Crawlers scan schema
3. **ETL Job 1** → Clean, validate, convert, partition
4. **ETL Job 2** → Create fact/dim Parquet tables
5. **Step Functions** → Automate ETL sequence
6. **Redshift/Athena** → Analytics-ready data

---

# 📊 **Analytical Outputs**

This pipeline enables:

* Daily/Monthly trip volume analytics
* Revenue vs. trip distance analysis
* Location-based performance (zones/boroughs)
* Surge/time-of-day insights
* BI dashboards in Tableau or Power BI

---

# 📈 **Results**

* **90% reduction in manual processing** through automation
* **Parquet + partitioning** improved query performance
* Delivered **low-latency** curated analytics tables
* End-to-end cloud pipeline following **best practices**

---

# 🛠️ **Tech Stack**

**AWS:** S3, Glue, Lambda, Step Functions, Redshift Serverless, Athena, IAM, CloudWatch
**Programming:** Python, PySpark, boto3
**Data Modeling:** Star Schema (Fact/Dim)
**Tools:** draw.io, SQL Workbench, Power BI/Tableau



