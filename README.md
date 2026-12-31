# Retail Customer Segmentation & Retention Analytics (RFM Analysis)

### An End-to-End Data Analytics Project Using SQL Server, Python, and Power BI

> **Disclaimer:** This is an independent portfolio case study styled with an IKEA-inspired Scandinavian UI theme. It uses the publicly available UCI Online Retail II dataset and is not affiliated with or endorsed by IKEA.

---

## 📌 Executive Summary

This end-to-end data analytics project transforms **1,067,371 raw retail transaction records** into an interactive Power BI dashboard designed to monitor revenue performance, customer retention, and customer segmentation using RFM (Recency, Frequency, Monetary) analysis.

Using **SQL Server, Python, and Power BI**, the analysis segments **5,881 unique customers** across **$17.37M in total revenue**, uncovering a significant Pareto concentration where 22.3% of customers generate 68.38% of revenue, alongside an overall 90-day customer churn rate of 50.9%.

The project demonstrates a complete analytics workflow, from raw data ingestion and cleaning to customer-level analysis, business intelligence reporting, and actionable retention recommendations.

---

## 🎯 Business Requirements Document (BRD)

### Problem Statement

The business lacked visibility into which customer segments drive sustainable revenue, how purchasing behaviour fluctuates across seasons, and where customer churn risk is concentrated.

As a result, marketing and customer retention efforts were previously untargeted, making it difficult to prioritize high-value customers and identify customers at risk of leaving.

### Project Objectives

**1. Revenue & Growth Visibility**
- Track overall revenue, customer volume, and average customer value.
- Analyse performance across months, quarters, years, and geographic markets.

**2. Customer Segmentation**
- Implement a quantitative RFM scoring model.
- Categorize customers into six actionable segments:
  - Champions
  - Loyal
  - At Risk
  - Needs Attention
  - New
  - Lost

**3. Churn Identification**
- Define and monitor customer churn using a 90-day inactivity threshold.
- Identify customers requiring retention and win-back campaigns.
- Prioritize high-value inactive customers.

---

## 📂 Dataset Details

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository  
**Donated by:** Daqing Chen

The dataset contains real, anonymized transactional records from a UK-based non-store online retailer selling all-occasion giftware.

| Attribute | Details |
|---|---|
| Source | UCI Machine Learning Repository – Online Retail II |
| Time Period | December 2009 – December 2011 |
| Raw Volume | 1,067,371 transaction rows |
| Original Sheets | Year 2009-2010 and Year 2010-2011 |
| Cleaned Scope | 5,881 unique customers |
| Total Revenue | $17.37M |
| Currency Display | USD ($) in Power BI |
| Snapshot Date | December 10, 2011 |
| Dataset License | CC BY 4.0 |

**Dataset Link:** https://archive.ics.uci.edu/dataset/502/online+retail+ii

**Snapshot Date Calculation:** MAX(InvoiceDate) + 1 day. This date was used as the reference point for Recency and 90-day churn calculations.

---

## 🛠️ Tools and Technologies

| Tool | Purpose in the Project |
|---|---|
| SQL Server (T-SQL) | Data ingestion, combining multi-year sheets using UNION ALL, data cleaning, filtering, and exporting cleaned data |
| Python | RFM feature engineering, customer scoring, segmentation, and churn identification |
| Pandas | Data manipulation, aggregation, and customer-level analysis |
| NumPy | Numerical operations and analytical calculations |
| Jupyter Notebook | Interactive Python development and analysis |
| Power BI Desktop | Data modelling, interactive dashboards, drill-down slicers, and visual storytelling |
| DAX | KPI calculations, revenue measures, customer metrics, and analytical measures |

---

## 🔄 Data Pipeline & Methodology

### 1. Data Consolidation & Cleaning – SQL Server

Both raw Excel sheets were imported into SQL Server and combined into a single staging table named `dbo.RetailCombined`.

The cleaned dataset was then created as `dbo.RetailCleaned` by applying the following data quality rules:

- Removed records with missing Customer IDs.
- Excluded cancelled invoices identified by the `C` prefix.
- Removed transactions with non-positive quantities.
- Removed transactions with non-positive unit prices.
- Calculated total transaction revenue using Quantity × Price.

**SQL Code Sample:**

```sql
-- Combine both yearly sheets into a single staging table

SELECT *
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010]

UNION ALL

SELECT *
FROM dbo.[Year 2010-2011];


-- Create cleaned transaction table

SELECT
    Invoice,
    StockCode,
    Description,
    Quantity,
    InvoiceDate,
    Price,
    [Customer ID] AS CustomerID,
    Country,
    (Quantity * Price) AS TotalRevenue

INTO dbo.RetailCleaned

FROM dbo.RetailCombined

WHERE [Customer ID] IS NOT NULL
  AND Invoice NOT LIKE 'C%'
  AND Quantity > 0
  AND Price > 0;
```

### 2. RFM Scoring & Churn Modelling – Python

The cleaned SQL table was exported to CSV and loaded into Python using Pandas.

Customer-level aggregation was performed to calculate:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Total number of unique transactions made by the customer.
- **Monetary:** Total revenue generated by the customer.

Each customer was assigned a score from 1 to 5 for all three RFM dimensions using quintile-based scoring.

A customer was flagged as churned (`IsChurned = True`) if their Recency exceeded 90 days.

**Python Code Sample:**

```python
import pandas as pd

# Assign RFM quintile scores
# Recency: 1 = least recent, 5 = most recent
# Frequency and Monetary: 1 = lowest, 5 = highest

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


# Define 90-day churn flag

rfm['IsChurned'] = rfm['Recency'] > 90


# Export final customer-level RFM output

rfm.to_excel('RFM_Final_Output.xlsx', index=False)
```

**Final Output:** 5,881 customers segmented into six customer groups.

### 3. Power BI – Dashboard Development

The final customer-level RFM output was integrated into the Power BI reporting workflow.

The dashboard includes:

- Data modelling and DAX measure development.
- Interactive KPI cards.
- Revenue vs. Customer bookmark toggle.
- Segment vs. Country bookmark toggle.
- Drill-down slicers and filters.
- Monthly, quarterly, and yearly performance analysis.
- Custom Scandinavian-inspired dashboard theme.

---

## 📊 Dashboard Structure

The Power BI report consists of three main pages.

### Page 1 – Home

- Executive navigation hub.
- Scandinavian-inspired branding and UI design.
- Quick navigation to analytical report pages.
- Overview of the project's analytical objectives.

### Page 2 – Business Overview

Provides a high-level view of business performance through:

**Key Performance Indicators:**
- Total Customers: 5,881
- Total Revenue: $17.37M
- Customer Churn: 50.9%
- Average Customer Value: $2,954

**Interactive Analysis:**
- Revenue vs. Customer view toggle.
- Customer segment breakdown.
- Segment retention analysis.
- Monthly revenue and customer trends.
- Quarterly performance comparison.
- Yearly performance trends.

### Page 3 – RFM Analysis

Provides a deeper understanding of customer segments and their contribution to business performance.

**Key Visualisations:**
- Segment vs. Country performance tables.
- Average Recency, Frequency, and Monetary scores.
- Average Customer Value by segment.
- Customer churn trends over time.
- Segment-level revenue contribution.

> **Dashboard Screenshots:** Add screenshots of the Business Overview and RFM Analysis pages here to showcase the interactive Power BI report.

---

## 🔍 Key Findings & Business Insights

### 1. Extreme Revenue Concentration – Pareto Effect

Champions account for just **22.3% of the customer base (1,311 customers)** but generate **$11.88M, representing 68.38% of total revenue**.

Together with Loyal customers, the top two customer segments represent 47.2% of customers and approximately 84.0% of total revenue.

This highlights the importance of retaining high-value customers.

### 2. Massive Customer Value Gap

Average Customer Value varies significantly across customer segments.

- Champions: $9,062
- Lost: $438
- Needs Attention: $527

Champions generate approximately **20.7 times more average revenue per customer** than Lost customers.

This demonstrates why customer segmentation is important when allocating retention and marketing resources.

### 3. High Customer Churn Exposure

Overall 90-day churn stands at **50.9%**.

Key observations:

- 1,593 Lost customers are classified as churned.
- 752 At Risk customers are classified as churned.
- 432 Loyal customers are churned.
- 214 Needs Attention customers are churned.

The business has a significant opportunity to improve retention through targeted re-engagement campaigns.

### 4. Strong Q4 Seasonality

Revenue performance shows a clear seasonal pattern, with Q4 generating the highest quarterly revenue.

| Quarter | Revenue |
|---|---:|
| Q1 | $3.4M |
| Q2 | $3.6M |
| Q3 | $4.2M |
| Q4 | $6.2M |

November is the highest-performing month, generating approximately **$2.32M**, followed by December at $1.77M.

December revenue is partially affected by the dataset ending on December 9, 2011.

### 5. Geographic Performance

The United Kingdom dominates overall transaction volume and revenue.

| Country | Customer Count / Revenue |
|---|---|
| United Kingdom | 5,353 customers / $14.39M |
| Germany | $425K revenue |
| France | $349K revenue |

However, several smaller international markets show significantly higher Average Customer Value:

| Country | Average Customer Value |
|---|---:|
| EIRE | $123,314 |
| Singapore | $25,317 |
| Netherlands | $25,184 |

These markets may represent opportunities for targeted customer acquisition and retention strategies.

---

## 📋 Segment Performance Summary

| Segment | Customers | % of Customers | Total Revenue | Avg Customer Value | Avg R | Avg F | Avg M |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 1,311 | 22.3% | $11,880,164 | $9,062 | 4.71 | 4.87 | 4.84 |
| Loyal | 1,465 | 24.9% | $2,717,374 | $1,855 | 3.49 | 3.99 | 3.88 |
| At Risk | 752 | 12.8% | $1,542,194 | $2,051 | 1.72 | 3.89 | 3.89 |
| Lost | 1,593 | 27.1% | $698,050 | $438 | 1.46 | 1.56 | 2.13 |
| New | 356 | 6.1% | $324,099 | $910 | 4.52 | 1.80 | 2.21 |
| Needs Attention | 404 | 6.9% | $212,864 | $527 | 3.00 | 1.61 | 2.53 |
| **Total / Overall** | **5,881** | **100%** | **$17,374,745** | **$2,954** | — | — | — |

---

## 💡 Business Impact & Recommendations

Based on the analysis, the following targeted strategies can help improve customer retention and revenue performance.

| Target Segment | Priority | Recommended Action | Expected Impact |
|---|---|---|---|
| Champions (1,311) | High | Introduce VIP loyalty perks, early access to Q4 collections, and referral incentives. | Protect the $11.88M revenue core and maintain customer loyalty. |
| At Risk (752) | High | Launch automated win-back campaigns with personalized offers. | Recover high-value accounts before permanent attrition. |
| Loyal (1,465) | Medium | Re-engage the 432 churned Loyal customers and cross-sell to active Loyal members. | Convert Loyal customers into Champions and increase average order value. |
| New & Needs Attention (760) | Medium | Introduce structured 30/60-day onboarding emails and second-purchase incentives. | Improve repeat purchase rates and reduce early customer churn. |
| Q4 Peak Planning | Strategic | Front-load inventory and advertising spend ahead of the September–November demand ramp-up. | Maximize peak-season conversions and prepare for seasonal demand. |

---

## 📁 Project Structure

```text
Retail-Customer-Segmentation-RFM/
│
├── data/
│   ├── online_retail_II.xlsx
│   └── RFM_Final_Output.xlsx
│
├── sql/
│   └── data_cleaning.sql
│
├── notebooks/
│   └── rfm_segmentation.ipynb
│
├── powerbi/
│   └── IKEA_RFM_Dashboard.pbix
│
└── README.md
```

---

## 🚀 How to Reproduce the Project

Follow the steps below to recreate the complete analysis.

### Step 1 – Download the Dataset

Download the Online Retail II dataset from the UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/502/online+retail+ii

### Step 2 – SQL Data Cleaning

1. Import both Excel sheets into SQL Server.
2. Execute `sql/data_cleaning.sql`.
3. Create the `dbo.RetailCombined` and `dbo.RetailCleaned` tables.
4. Export the cleaned `dbo.RetailCleaned` table to CSV.

### Step 3 – Run the Python Notebook

1. Open `notebooks/rfm_segmentation.ipynb`.
2. Update the input file path to your exported CSV.
3. Run all notebook cells.
4. Generate the final customer-level RFM output as `RFM_Final_Output.xlsx`.

### Step 4 – Open the Power BI Dashboard

1. Open `powerbi/IKEA_RFM_Dashboard.pbix` in Power BI Desktop.
2. Update the data source path to `RFM_Final_Output.xlsx`.
3. Refresh the dataset.
4. Explore the interactive dashboard and customer segmentation insights.

---

## 🏁 Conclusion

This project demonstrates a complete end-to-end data analytics workflow, transforming over one million raw retail transactions into meaningful customer insights.

By integrating SQL Server, Python, and Power BI, the analysis provides a structured understanding of customer behaviour, revenue concentration, customer retention, and churn risk.

The findings help identify the most valuable customer segments, highlight opportunities for targeted retention campaigns, and support data-driven business decisions.

**The ultimate objective is to move from reactive customer management to proactive, data-driven customer retention and sustainable business growth.**

---

### 🛠️ Technologies Used

`SQL Server` `T-SQL` `Python` `Pandas` `NumPy` `Jupyter Notebook` `Power BI` `DAX`

**Dataset:** UCI Online Retail II

**Project Category:** Data Analytics | Customer Analytics | RFM Segmentation | Business Intelligence
