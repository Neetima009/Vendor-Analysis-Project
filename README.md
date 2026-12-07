# Vendor Performance Analysis

Analyzing vendor efficiency and profitability to support strategic purchasing and inventory decisions using SQL, Python, and Power BI.

## Table of content

## Project Overview

This project focuses on analysing vendor performance, purchasing patterns, sales performance, profitability, and inventory management using data analytics.

The objective is to derive meaningful business insights that can help an organisation evaluate vendor performance, identify profitable brands, understand purchasing efficiency, and make better inventory and procurement decisions.


## Business Problem

Effective inventory and sales management are critical in the retail sector. This project aims to:

- Identify underperforming brands needing pricing or promotional adjustments
- Determine vendor contributions to sales and profits
- Analyze the cost-benefit of bulk purchasing
- Investigate inventory turnover inefficiencies
- Statistically validate differences in vendor profitability

## Dataset

- Multiple CSV files located in /data/ folder (sales, vendors, inventory)
- Summary table created from ingested data and used for analysis

## Tools and Technologies

- SQL (Common Table Expressions, Joins, Filtering)
- Python (Pandas, Matplotlib, Seaborn, SciPy)
- Power BI (Interactive Visualizations)
- GitHub

## Project Structure

```text
Vendor-Analysis-Project/
│
├── data/                           # Raw datasets (not uploaded)
├── Exploratory Data Analysis.ipynb # Exploratory data analysis
├── Vendor Performance Analysis.ipynb # Vendor performance analysis
├── Vendor Performance Report.pdf   # Analysis report
├── vendor_performance.pbix         # Power BI dashboard
├── vendor_sales_summary.csv        # Processed vendor summary
├── ingestion_db.py                 # Database ingestion script
├── get_vendor_summary.py           # Vendor summary generation
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation
└── .gitignore                      # Git ignored files
```

**Note:** The raw datasets and SQLite database are excluded from this GitHub repository because of their large file sizes.

## Data Cleaning & Preparation

- Removed transactions with:
    - Gross Profit ≤ 0
    - Profit Margin ≤ 0
    - Sales Quantity = 0
- Created summary tables with vendor-level metrics
- Converted data types, handled outliers, merged lookup tables

## Dataset Overview

The consolidated `vendor_sales_summary.csv` dataset contains:

- 10,692 records
- 18 columns
- 126 unique vendors
- 10,663 unique brands

## Exploratory Data Analysis (EDA)

Negative or Zero Values Detected:

 - Gross Profit: Min -52,002.78 (loss-making sales)
 - Profit Margin: Min -∞ (sales at zero or below cost)
 - Unsold Inventory: Indicating slow-moving stock

Outliers Identified:

 - High Freight Costs (up to 257K)
 - Large Purchase/Actual Prices
 
Correlation Analysis:

 - Weak between Purchase Price & Profit
 - Strong between Purchase Qty & Sales Qty (0.999)
 - Negative between Profit Margin & Sales Price (-0.179)


## Research Questions & Key Findings
1. Brands for Promotions: 198 brands with low sales but high profit margins
2. Top Vendors: Top 10 vendors = 65.69% of purchases → risk of over-reliance
3. Bulk Purchasing Impact: 72% cost savings per unit in large orders
4. Inventory Turnover: $2.71M worth of unsold inventory
5. Vendor Profitability:
    - High Vendors: Mean Margin = 31.17%
    - Low Vendors: Mean Margin = 41.55%
6. Hypothesis Testing: Statistically significant difference in profit margins → distinct vendor strategies

## Final Recommendations

- Diversify vendor base to reduce risk
- Optimize bulk order strategies
- Reprice slow-moving, high-margin brands
- Clear unsold inventory strategically
- Improve marketing for underperforming vendors

## Power BI Dashboard

- Power BI Dashboard shows:
  - Vendor-wise Sales and Margins
  - Inventory Turnover
  - Bulk Purchase Savings
  - Performance Heatmaps

The Power BI dashboard is available in the repository as:

`vendor_performance.pbix`

Note: Open the file using Microsoft Power BI Desktop to explore the dashboard.


**Neetima Verma**  
Data Analyst  
📧 Email: neetima.verma099@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/neetima-verma-data-science/)  



---

**Project:** Vendor Performance Analysis  
**Tools:** Python | SQL | Pandas | Power BI  
