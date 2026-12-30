# IKEA Gifting: Customer Analytics and RFM Segmentation

### An End-to-End Data Analytics Project Using SQL, Python, and Power BI

**Author:** Mansi Goel  

> **Disclaimer:** IKEA Gifting is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's actual performance. The IKEA visual branding used in the dashboard is for design and storytelling purposes only.

---

## 📌 Project Overview

This project simulates a real-world analytics engagement for a fictional UK-based gifting and home decor e-commerce brand, **IKEA Gifting**.

The objective was to transform raw, messy transactional data into a decision-ready business intelligence dashboard using an end-to-end data analytics workflow.

The project follows the typical workflow of a data analyst:

- Define business requirements and identify key business problems.
- Clean, transform, and validate transactional data using SQL.
- Perform customer analytics and RFM segmentation using Python.
- Build interactive dashboards and communicate business insights using Power BI.

The project demonstrates how SQL, Python, and Power BI can work together as an integrated analytics solution rather than as three isolated technical skills.

## 🧠 My Thinking Process

Most portfolio projects start with a dataset and work backward to identify a business question. I reversed this approach.

I started by creating a **Business Requirements Document (BRD)** before working with the data. This helped define the business problem, analytical objectives, key metrics, and expected outcomes.

Every technical step in the project was designed to answer a specific business question.

I also deliberately selected the **Online Retail II dataset** instead of more commonly used datasets such as Olist. Rather than working with pre-cleaned data, I performed actual data cleaning and validation to handle real-world data quality challenges, including:

- Mixed date formats.
- Invalid data types.
- Duplicate transactions.
- Missing customer identifiers.
- Inconsistent and unusable records.

Handling these challenges is a significant part of what this project demonstrates.

## 🎯 Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving.

Currently, leadership does not have a structured understanding of customer value, making retention efforts reactive rather than targeted.

### Business Questions Answered

1. Who are our most valuable customers, and how much revenue do they contribute?
2. Which customers have become inactive and are at risk of churning?
3. How do customer value and retention trends change across months, quarters, and years?
4. How does customer value and churn differ across geographic markets?
5. What specific actions should the business take for each customer segment?

## 📊 Key Findings

- **Pareto Concentration:** Champions represent approximately **22% of the customer base** but generate close to **68% of total revenue**, highlighting a significant concentration of revenue among high-value customers.
- **Retention Risk:** Overall churn stands at **50.86%**, using a 90-day inactivity threshold, indicating a significant customer retention challenge.
- **Segment Value Gap:** Average customer value varies considerably across segments, ranging from a few hundred for Lost customers to several thousand for Champions.
- **Seasonality:** Revenue demonstrates clear seasonal spikes during Q4, consistent with the gifting-focused product category.

## 📁 Data Source

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository  
**Donated by:** Daqing Chen

The dataset contains real, anonymized transactional records from a UK-based, non-store online retailer selling all-occasion giftware.

| Dataset Details | Information |
|---|---|
| Time Period | December 2009 – December 2011 |
| Raw Records | 1,067,371 transaction rows |
| Sheets | 2 |
| License | Creative Commons Attribution 4.0 International |

**Dataset Link:** https://archive.ics.uci.edu/dataset/502/online+retail+ii

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| SQL Server / SSMS | Data import, cleaning, deduplication, and exploratory analysis of the 1M+ row dataset |
| Python | RFM calculation, customer scoring, segmentation, and churn flagging |
| Pandas | Data manipulation and customer-level aggregation |
| Jupyter Notebook | Interactive Python development and analysis |
| Power BI Desktop | Interactive dashboard development and business reporting |
| DAX | Calculating customer counts, revenue, average customer value, and other KPIs |

## 📚 Core Concepts Demonstrated

- **RFM Analysis:** Scoring customers based on Recency, Frequency, and Monetary value to quantify customer worth.
- **Customer Segmentation:** Categorizing customers into six meaningful groups: Champions, Loyal, At Risk, New, Needs Attention, and Lost.
- **Churn Definition and Flagging:** Applying a fixed 90-day inactivity threshold to identify inactive customers.
- **Data Quality Handling:** Resolving mixed date formats, invalid data types, and duplicate records using SQL.
- **Dimensional Modeling for BI:** Creating a unified analysis-ready table that supports multiple dashboard pages.
- **Interactive BI Design:** Implementing slicers, bookmark-based toggles, and multi-page navigation in Power BI.

## 🔄 Project Workflow

### 1. Business Requirements Document

- Defined the business problem and project objectives.
- Identified key business questions.
- Established analytical metrics and definitions.
- Defined the expected dashboard outcomes and success criteria.

### 2. SQL – Data Cleaning and Exploration

- Imported both raw dataset sheets into SQL Server.
- Corrected data types and handled inconsistent date formats.
- Resolved a mixed date format issue affecting more than half of the dataset.
- Removed **32,907 exact duplicate rows**.
- Validated row counts at every stage against the published UCI dataset total.
- Performed exploratory SQL queries to understand the dataset.

### 3. Python – RFM Analysis and Customer Segmentation

- Imported the cleaned transactional data into Python using Pandas.
- Aggregated transaction-level data into customer-level metrics.
- Calculated Recency, Frequency, and Monetary values.
- Assigned customers scores from 1 to 5 for each RFM dimension.
- Created six customer segments based on RFM scores.
- Implemented a 90-day inactivity-based churn flag.

**Final Output:** 5,881 customers segmented into six customer groups.

### 4. Power BI – Dashboard Development

- Merged customer segmentation results back into transaction-level data.
- Created a unified analysis-ready dataset.
- Developed a three-page interactive Power BI report.
- Created DAX measures for business KPIs.
- Implemented interactive slicers, navigation buttons, and bookmark-based toggles.

## 📈 Dashboard Structure

The Power BI dashboard consists of three pages:

### Page 1 – Home

- Project title and introduction.
- Navigation buttons to the report pages.
- Glossary explaining Recency, Frequency, Monetary, and Churn.

### Page 2 – Business Overview

- Total Customers.
- Total Revenue.
- Customer Churn Percentage.
- Average Customer Value.
- Revenue and customer toggle.
- Customer segment breakdown.
- Monthly, quarterly, and yearly trends.
- Interactive filters for month, quarter, year, country, segment, and churn status.

### Page 3 – RFM Analysis

- Customer segment performance summary.
- Customer count by segment.
- Revenue contribution by segment.
- Average RFM scores by segment.
- Average customer value comparison.
- Customer churn percentage trends over time.

## 💻 Code Samples

### SQL – Handling Mixed Date Formats

The following SQL query uses `TRY_CONVERT()` and `COALESCE()` to handle multiple date formats while safely converting transaction dates.

```sql
SELECT
    Invoice,
    StockCode,
    Description,
    Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID,
    Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

### Python – RFM Scoring

The following Python code assigns customers a score from 1 to 5 for each RFM dimension using Pandas `qcut()`.

```python
rfm['R_Score'] = pd.qcut(
    rfm['Recency'],
    5,
    labels=[5, 4, 3, 2, 1]
).astype(int)

rfm['F_Score'] = pd.qcut(
    rfm['Frequency'].rank(method='first'),
    5,
    labels=[1, 2, 3, 4, 5]
).astype(int)

rfm['M_Score'] = pd.qcut(
    rfm['Monetary'],
    5,
    labels=[1, 2, 3, 4, 5]
).astype(int)
```

## 🚀 How to Reproduce This Project

Follow these steps to reproduce the analysis:

**Step 1 – Download the Dataset**

Download the Online Retail II dataset from the UCI Machine Learning Repository.

**Step 2 – SQL Data Cleaning**

Run the SQL scripts available in the `01_sql/` directory in the correct order to recreate the cleaned `RetailCleaned` table.

**Step 3 – Python Analysis**

- Export the cleaned SQL table to CSV.
- Open the Jupyter Notebook in the `02_python/` directory.
- Run the notebook to calculate RFM metrics, assign customer scores, and generate customer segments.

**Step 4 – Power BI Dashboard**

- Open the Power BI file in the `03_powerbi/` directory.
- Update the data source path to the exported Excel file.
- Refresh the dataset to load the latest analysis results.

## 📂 Project Structure

```text
IKEA-Gifting-Customer-Analytics/
│
├── 01_sql/
│   ├── data_import.sql
│   ├── data_cleaning.sql
│   └── exploratory_analysis.sql
│
├── 02_python/
│   └── RFM_Analysis.ipynb
│
├── 03_powerbi/
│   └── IKEA_Gifting_Dashboard.pbix
│
├── README.md
└── LICENSE
```

*Note: Update the file names above to match your actual repository structure.*

## 🎯 Business Impact and Recommendations

Based on the analysis, the business can implement targeted customer retention strategies:

| Customer Segment | Recommended Action |
|---|---|
| Champions | Reward loyalty, offer exclusive benefits, and encourage referrals. |
| Loyal | Introduce loyalty programs and personalized recommendations. |
| At Risk | Launch targeted re-engagement campaigns and special offers. |
| New | Build engagement through onboarding offers and product recommendations. |
| Needs Attention | Encourage repeat purchases through personalized promotions. |
| Lost | Run win-back campaigns with targeted discounts and incentives. |

## 📌 Conclusion

This project demonstrates an end-to-end data analytics workflow, starting from raw transactional data and progressing through data cleaning, customer segmentation, and interactive business intelligence reporting.

By combining SQL, Python, and Power BI, the project transforms over one million raw transaction records into actionable customer insights.

The analysis helps the business understand customer value, identify retention risks, recognize revenue concentration, and develop targeted marketing strategies based on customer behaviour.

**The ultimate goal is to move from reactive customer management to data-driven customer retention and business decision-making.**

---

**Tools Used:** SQL Server | Python | Pandas | Jupyter Notebook | Power BI | DAX

**Dataset:** UCI Online Retail II
