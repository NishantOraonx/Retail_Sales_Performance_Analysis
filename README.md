# Retail Sales Performance Analysis

An end-to-end data engineering and business intelligence project that transforms raw retail transaction data into a clean dataset and an interactive Power BI dashboard.

![Dashboard Preview](assets/dashboard-preview.png)

## Project Overview

This project analyses a sample e-commerce retail sales dataset covering **May 2024 to May 2025**. The workflow includes data inspection, cleaning and validation with **Python and Pandas**, data modelling, DAX measures, and dashboard development in **Microsoft Power BI**.

> **Note:** The dataset is sample data and does not represent company-reported transactions.

## Key Results

| Metric | Result |
|---|---:|
| Raw records | 610 |
| Cleaned distinct orders | 500 |
| Total revenue | $322,157.07 |
| Quantity sold | 2,899 |
| Average order value | $644.31 |
| Average units per order | 5.80 |
| Average sales per unit | $111.13 |
| Highest-revenue category | Books ($71.11K) |
| Leading region | West (26.91%) |
| Date coverage | May 2024 – May 2025 |

## Dashboard Features

- Six KPI cards for orders, revenue, quantity, average units per order, average order value, and average sales per unit.
- Revenue comparison across five product categories.
- Regional sales contribution across East, North, South, and West.
- Monthly revenue trend from May 2024 to May 2025.
- Interactive slicers for category, region, product name, year, and month.

## Data Preparation

The raw dataset required attention to four main data-quality areas:

1. Missing values in customer, product, date, and numeric fields.
2. Duplicate order IDs and repeated transaction records.
3. Inconsistent text labels, such as differences in capitalisation.
4. Mixed date and numeric formats, including currency symbols.

The preparation workflow inspected the source data, standardised text, parsed and validated fields, removed duplicate records, and exported the cleaned dataset. Essential missing values were not replaced with invented information.

## Tools & Technologies

- **Python** – data preparation
- **Pandas** – data cleaning and manipulation
- **Microsoft Power BI** – data modelling and dashboard development
- **DAX** – KPI calculations and measures
- **Excel / CSV** – source and output data formats

## Data Model

A separate date table is connected to the sales table through a one-to-many relationship:

`date_table[Date]` → `sales_data[order_date]`

This relationship supports year, month, and time-based analysis.

## Repository Structure

```text
Retail_Sales_Performance_Analysis/
│
├── assets/
│   └── dashboard-preview.png
│
├── dashboard/
│   └── README.md
│
├── data/
│   ├── sales_data_unclean.csv
│   └── Retail_Sales_Clean_Dataset.xlsx
│
├── docs/
│   └── Retail_Sales_Performance_Presentation.pptx
│
├── README.md
└── .gitignore
```

## How to Explore

1. Open the dashboard preview in `assets/`.
2. Review the raw and cleaned datasets in `data/`.
3. Read the project presentation in `docs/`.
4. Open the Power BI `.pbix` file after adding it to the `dashboard/` folder.

## Power BI File

The Power BI Desktop `.pbix` file was not included in the materials supplied for this repository package. Add your actual report file to `dashboard/` before publishing if you want visitors to download and inspect the interactive report.

See [`dashboard/README.md`](dashboard/README.md) for instructions.

## Author

**Nishant Oraon**  
Roll No.: 2601940009  
Course: MCA (AI/ML)
