# Vendor Performance Analysis

## Project Overview

This project focuses on analysing vendor performance, purchasing patterns, sales performance, profitability, and inventory management using data analytics.

The objective is to derive meaningful business insights that can help an organisation evaluate vendor performance, identify profitable brands, understand purchasing efficiency, and make better inventory and procurement decisions.

## Business Objectives

The key objectives of this project are:

- Identify top-performing vendors and brands based on sales and gross profit.
- Analyse vendor contribution to overall sales and profitability.
- Identify underperforming brands and vendors.
- Evaluate the impact of bulk purchasing on unit purchase costs.
- Analyse inventory turnover and identify potential slow-moving or unsold inventory.
- Compare profitability across vendors and brands.
- Generate actionable insights to support procurement and inventory management decisions.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations |
| SQL | Data extraction, aggregation and querying |
| SQLite | Database management |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| Power BI | Interactive dashboard and reporting |

## Project Structure

```text
Vendor_Analysis_Project/
│
├── data/                           # Original source CSV files (not included in GitHub)
│
├── ingestion_db.py                 # Data ingestion into SQLite
├── get_vendor_summary.py           # Vendor summary generation
├── inventory.db                    # Generated database (not included in GitHub)
│
├── vendor_sales_summary.csv        # Vendor-level analysis dataset
│
├── Exploratory Data Analysis.ipynb  # Exploratory analysis
├── Vendor Performance Analysis.ipynb # Vendor performance analysis
│
├── vendor_performance.pbix         # Power BI dashboard
├── Vendor Performance Report.pdf   # Analysis report
│
├── requirements.txt                # Python dependencies
├── README.md
└── .gitignore
```

## Project Workflow

1. **Data Ingestion:** Load source CSV files into a SQLite database.
2. **Data Processing:** Combine and transform purchasing, sales, inventory and vendor information.
3. **Vendor Summary Generation:** Create a consolidated vendor sales summary dataset.
4. **Exploratory Data Analysis:** Examine distributions, relationships, missing values and data quality.
5. **Business Analysis:** Investigate vendor profitability, purchasing patterns, inventory turnover and sales performance.
6. **Statistical Analysis:** Apply statistical techniques to investigate differences in vendor performance.
7. **Visualization:** Present findings through Python visualizations and a Power BI dashboard.

## Dataset Overview

The consolidated `vendor_sales_summary.csv` dataset contains:

- 10,692 records
- 18 columns
- 126 unique vendors
- 10,663 unique brands

Key analytical fields include:

- VendorNumber and VendorName
- Brand and Description
- PurchasePrice and ActualPrice
- TotalPurchaseQuantity and TotalSalesQuantity
- TotalPurchaseDollars and TotalSalesDollars
- GrossProfit and ProfitMargin
- StockTurnover and SalesToPurchaseRatio

## Data Quality Observations

Initial data quality checks identified:

- No exact duplicate records.
- No duplicate VendorNumber–Brand combinations.
- No missing values in the consolidated dataset.
- 178 records with zero sales quantity and zero sales revenue.
- 2,127 records with negative gross profit.
- 178 infinite ProfitMargin values requiring investigation.

Outliers were also investigated using the Interquartile Range (IQR) method. Outliers were flagged for analysis rather than automatically removed.

## Key Business Questions

The analysis explores questions such as:

1. Which vendors contribute the most to total sales and gross profit?
2. Which brands are underperforming?
3. Does purchasing in bulk help reduce unit purchase costs?
4. Which vendors demonstrate better inventory turnover?
5. Are there products with purchases but no recorded sales?
6. How does profitability vary across vendors?
7. What procurement and inventory decisions could improve business performance?

## Power BI Dashboard

The Power BI dashboard is available in the repository as:

`vendor_performance.pbix`

Open the file using Microsoft Power BI Desktop to explore the dashboard.

## Project Files

- `ingestion_db.py` – Data ingestion script.
- `get_vendor_summary.py` – Vendor summary generation script.
- `Exploratory Data Analysis.ipynb` – Exploratory data analysis.
- `Vendor Performance Analysis.ipynb` – Vendor performance analysis.
- `vendor_sales_summary.csv` – Consolidated analysis dataset.
- `vendor_performance.pbix` – Power BI dashboard.
- `Vendor Performance Report.pdf` – Project report.

## Data Availability

The original source datasets and generated SQLite database are excluded from this GitHub repository because of their large file sizes.

The consolidated vendor summary dataset is included.

The original source CSV files and database are required to reproduce the complete ingestion and data-processing workflow.

## Future Improvements

- Improve data quality validation and exception handling.
- Develop additional vendor performance KPIs.
- Enhance dashboard interactivity.
- Automate the data ingestion and reporting workflow.
- Explore predictive analytics for inventory and sales forecasting.

---

**Project:** Vendor Performance Analysis  
**Tools:** Python | SQL | SQLite | Pandas | Power BI  
