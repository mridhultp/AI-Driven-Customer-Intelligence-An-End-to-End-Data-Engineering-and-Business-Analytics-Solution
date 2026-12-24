# InsightRetail India
## AI-Powered Customer Voice Intelligence and Business Decision Platform

**M.Sc. Data Science Project**

An end-to-end customer intelligence solution that combines customer feedback, sentiment analysis, customer segmentation and business analytics using Azure, Databricks, PySpark, Delta Lake and Power BI.

## 1. Project Overview

Retail businesses receive customer feedback through surveys, reviews and support interactions. However, connecting this unstructured feedback with customer behaviour, revenue and service performance can be challenging.

InsightRetail India brings these data points together through a data engineering and analytics platform. It processes data through Bronze, Silver and Gold layers, generates sentiment insights, segments customers using K-means clustering and presents business KPIs through dashboards.

## 2. Project Objectives

- Build an end-to-end data ingestion and transformation workflow.
- Organize data using the Medallion Architecture and Delta Lake.
- Clean and transform data using PySpark.
- Analyse customer feedback using NLP-based sentiment prediction.
- Segment customers using K-means clustering.
- Create a Gold-layer star schema for analytics.
- Develop Power BI dashboards to connect customer experience with business performance.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Storage | Databricks-managed storage provided with the Free Edition workspace |
| Data engineering | Azure Databricks, PySpark |
| Data storage | Delta Lake |
| Ingestion | Databricks Auto Loader (`cloudFiles`) |
| Change processing | Delta Change Data Feed (CDF) |
| Machine learning | K-means clustering |
| Text analytics | NLP sentiment analysis |
| Data modelling | Star schema |
| Reporting | Power BI, Databricks SQL |

## 4. Solution Architecture

**Environment note:** This project was developed using the Databricks Free Edition environment and its available storage. Azure Data Lake Storage Gen2 was not used, so this README does not describe the solution as an ADLS Gen2 or Azure-integrated deployment.


```mermaid
flowchart TD
    A["Source customer and business data"] --> B["Databricks-managed storage - raw_landing"]
    B --> C["Databricks Auto Loader"]
    C --> D["Bronze Delta"]
    D --> E["Silver transformation"]
    E --> F["NLP sentiment analysis"]
    E --> G["K-means segmentation"]
    E --> H["Gold analytical layer"]
    F --> H
    G --> H
    H --> I["Star schema"]
    I --> J["Power BI dashboards"]
    I --> K["Databricks SQL"]
```

## 5. Data Engineering Workflow

The project follows a Medallion-style architecture using the storage available within the Databricks Free Edition workspace:

| Layer | Database / table | Purpose |
|---|---|---|
| Landing | `raw_landing` | Stores incoming source files in ADLS Gen2 |
| Bronze | `customer_intelligence_db.retail_bronze` | Ingests source data using Auto Loader |
| Silver | `customer_intelligence_db.retail_silver` | Holds cleaned and transformed data |
| Gold | `fact_customer_feedback`, `gold_nlp_sentiment_predictions` and six dimension tables | Provides curated data for analytics |

Auto Loader uses the `cloudFiles` mechanism, with `availableNow=True` for processing available files in a run. Delta CDF supports downstream change processing.

**Schedule note:** The documented run schedule is Saturday at 10:00 AM IST. Verify the active Databricks Job configuration before treating this as a live schedule.

## 6. NLP Sentiment Analysis

The project generates sentiment predictions from customer feedback and stores the output in `gold_nlp_sentiment_predictions`.

These results support analysis of sentiment patterns by region, channel, product category and issue category, and help examine how negative experiences relate to customer and revenue outcomes.

*Add the exact model, preprocessing steps and evaluation metrics from the implemented notebook before publication.*

## 7. Customer Segmentation

K-means clustering was applied to approximately **2,400 records**, using the following features:

- `Customer_Revenue_INR`
- `Order_Count`
- `CSAT_Score`
- `Resolution_Time_Hours`

The selected value was **k = 3**.

| Cluster | Segment interpretation |
|---|---|
| Cluster 0 | Satisfied Occasional Buyers |
| Cluster 1 | High-Frequency Loyalists |
| Cluster 2 | High-Value At-Risk Customers |

**Cluster 0 profile**

| Metric | Result |
|---|---:|
| Records | 897 |
| Average revenue | ₹6,104.11 |
| Average orders | 3.45 |
| Average CSAT | 4.03 |
| Average resolution time | 8.82 hours |
| Negative sentiment share | 1.45% |
| Repeat-purchase rate | 66.33% |

Add the final measured statistics for Clusters 1 and 2 from the clustering output.

## 8. Gold Model and Power BI

The Gold layer provides a star-schema analytical model built around `fact_customer_feedback`, the sentiment output and six dimension tables.

Power BI dashboards use this curated data to analyse customer experience and commercial performance. Key measures include:

- Total Revenue
- Revenue at Risk
- Average CSAT Score
- Repeat Purchase Rate
- SLA Resolution Latency

Report filters include Region, Channel, Product Category and Issue Category.

Ensure that the final **Revenue at Risk** measure applies the intended business definition: negative sentiment together with non-repeat-purchase criteria. A measure filtering only negative sentiment should be labelled accordingly, rather than being presented as Revenue at Risk.

## 9. Business Value

The platform helps business users:

- Identify recurring customer complaints and negative sentiment patterns.
- Understand how customer experience relates to revenue and repeat purchases.
- Recognize customer segments that may require retention attention.
- Monitor service-resolution performance and customer satisfaction.
- Use consolidated dashboards to support data-driven decisions.

## 10. Repository Contents

A suggested repository structure:

```text
InsightRetail-India/
├── README.md
├── notebooks/
│   ├── bronze_ingestion
│   ├── silver_transformation
│   ├── sentiment_analysis
│   ├── customer_segmentation
│   └── gold_modelling
├── powerbi/
│   └── dashboard.pbix
└── docs/
    └── project_report.pdf
```

Update this structure to match the files actually included in the repository.

## 11. Notes Before Publishing

Complete or verify the following from the final implementation:

- Exact names of the six dimension tables.
- Source dataset details and data dictionary.
- NLP model, preprocessing and evaluation results.
- Full clustering statistics for Clusters 1 and 2.
- Actual notebook names, storage paths and job schedule.
- Final Power BI measures and connection configuration.

**Project:** AI-Powered Customer Voice Intelligence and Business Decision Platform  
**Organization:** InsightRetail India  
**Programme:** M.Sc. Data Science
