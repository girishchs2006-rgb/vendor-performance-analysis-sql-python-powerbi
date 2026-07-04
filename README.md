# 📊 Vendor Performance Analysis

_Analyzing vendor efficiency, profitability, and inventory performance to support data-driven purchasing and inventory management decisions._

---

## 📌 Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis-eda)
- [Key Business Questions](#key-business-questions)
- [Dashboard](#dashboard)
- [How to Run the Project](#how-to-run-the-project)
- [Results & Recommendations](#results--recommendations)
- [Author](#author)

---

## Overview

This project evaluates vendor performance in a retail inventory environment. The objective is to identify profitable vendors, uncover inventory inefficiencies, analyze purchasing patterns, and generate actionable business recommendations.

A complete analytics pipeline was developed using SQL for data extraction and transformation, Python for exploratory data analysis and statistical testing, and Power BI for interactive dashboarding.

---

## Business Problem

Retail organizations often struggle with:

- Identifying underperforming vendors
- Managing excess inventory
- Optimizing purchasing strategies
- Improving profitability
- Reducing dependency on a small group of vendors

This project addresses these challenges through data-driven analysis.

---

## Dataset

The project uses multiple retail datasets including:

- Purchases
- Sales
- Purchase Prices
- Vendor Invoices
- Beginning Inventory
- Ending Inventory

These datasets were ingested into a SQLite database and combined into a vendor-level summary table for analysis.

---

## Tools & Technologies

### Programming & Analysis

- Python
- Pandas
- NumPy
- SciPy

### Visualization

- Matplotlib
- Seaborn
- Power BI

### Database

- SQLite
- SQL (CTEs, Joins, Aggregations)

### Version Control

- Git
- GitHub

---

## Project Structure

```text
vendor-performance-analysis/
│
├── README.md
├── inventory.db
│
├── notebooks/
│   ├── Exploratory Data Analysis.ipynb
│   └── Vendor Performance Analysis.ipynb
│
├── dashboard/
│   └── Vendor Performance Dashboard.pbix
│
├── logs/
│   ├── ingestion_db.log
│   └── get_vendor_summary.log
│
└── data/
    ├── purchases.csv
    ├── sales.csv
    ├── purchase_prices.csv
    ├── vendor_invoice.csv
    ├── begin_inventory.csv
    └── end_inventory.csv
```

---

## Data Cleaning & Preparation

The following preprocessing steps were performed:

- Removed records with negative profit values
- Filtered zero sales quantity records
- Validated vendor-level metrics
- Merged multiple datasets into a unified summary table
- Converted data types and handled missing values
- Generated derived business metrics

---

## Exploratory Data Analysis (EDA)

### Summary Statistics

Analysis revealed:

- Loss-making transactions with negative gross profit
- Extremely high freight costs for some vendors
- Slow-moving inventory and unsold stock
- Significant variation in vendor profitability

### Correlation Analysis

Key observations:

- Strong relationship between purchase quantity and sales quantity
- Weak relationship between purchase price and profitability
- Negative relationship between profit margin and sales price

---

## Key Business Questions

### 1. Which brands need promotional support?

Brands with low sales but healthy profit margins were identified as candidates for marketing campaigns and promotional activities.

### 2. Are we overly dependent on a few vendors?

The analysis showed that a small number of vendors contribute a large share of purchases, creating supplier concentration risk.

### 3. Does bulk purchasing reduce costs?

Bulk purchases resulted in significant cost savings per unit, supporting strategic purchasing decisions.

### 4. How much inventory remains unsold?

A substantial amount of capital is tied up in unsold inventory, indicating opportunities for inventory optimization.

### 5. Are all vendors equally profitable?

Statistical testing showed meaningful differences in profit margins across vendors, suggesting different pricing and purchasing strategies.

---

## Dashboard

The project includes an interactive Power BI dashboard that provides insights into:

- Vendor Performance Analysis
- Sales and Profit Tracking
- Inventory Turnover Metrics
- Bulk Purchase Savings
- Vendor Comparison Reports
- Business KPI Monitoring

The dashboard file (`Vendor Performance Dashboard.pbix`) can be opened using Power BI Desktop.

## How to Run the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/vendor-performance-analysis.git
cd vendor-performance-analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Create Vendor Summary

```bash
python get_vendor_summary.py
```

### Run Analysis

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run:

- Exploratory Data Analysis.ipynb
- Vendor Performance Analysis.ipynb

### Open Dashboard

Open:

```text
Vendor Performance Dashboard.pbix
```

using Power BI Desktop.

---

## Results & Recommendations

- Diversify vendor portfolio to reduce supplier dependency.
- Promote high-margin products with low sales.
- Optimize bulk purchasing strategies.
- Reduce excess inventory levels.
- Monitor vendor profitability regularly.
- Improve inventory turnover through better demand forecasting.

---

## Future Improvements

- Build predictive sales forecasting models.
- Automate ETL pipelines.
- Deploy dashboard online.
- Integrate real-time inventory monitoring.
- Add machine learning–based vendor risk assessment.

---

## Author

**Girish Dodeja**

Aspiring Data Analyst | Machine Learning Enthusiast

### Connect With Me

- GitHub: https://github.com/girishchs2006-rgb
- LinkedIn:[Girish Dodeja](https://www.linkedin.com/in/girish-dodeja-6637b8254)
- Email: girishchs2006@gmail.com 

---

⭐ If you found this project useful, consider giving it a star on GitHub.