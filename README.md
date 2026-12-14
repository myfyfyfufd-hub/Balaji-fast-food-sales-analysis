# Balaji Fast Food Sales Analysis

## Project Overview

This project focuses on analyzing Balaji Fast Food sales data to understand business performance, product sales, customer purchasing patterns, payment methods, and sales distribution across different times of the day.

The goal is to transform raw restaurant sales data into meaningful business insights that can help improve decision-making and restaurant operations.

## Dataset Information

- **Dataset:** Balaji Fast Food Sales
- **Total Records:** 1,000
- **Total Columns:** 10
- **Unique Products:** 7
- **Food Categories:** Fastfood and Beverages
- **Total Recorded Sales:** 275,230
- **Total Quantity Sold:** 8,162

### Dataset Columns

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| date | Transaction date |
| item_name | Food or beverage name |
| item_type | Product category |
| item_price | Price per item |
| quantity | Quantity purchased |
| transaction_amount | Total transaction value |
| transaction_type | Payment method |
| received_by | Staff designation recorded |
| time_of_sale | Time of sale |

## Project Objectives

1. Analyze overall restaurant sales performance.
2. Identify the highest-revenue products.
3. Compare Fastfood and Beverages sales.
4. Analyze sales by time of day.
5. Understand Cash vs Online payment distribution.
6. Identify sales trends over time.
7. Examine product demand and purchasing patterns.
8. Identify missing values and data-quality issues.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL / MySQL
- Microsoft Excel
- Jupyter Notebook

## Key Findings from Initial Dataset Inspection

- Total recorded sales amount to 275,230.
- A total of 8,162 items were sold.
- Sandwich has the highest recorded revenue among the seven products.
- Frankie is the second-highest product by revenue.
- Cold coffee has the highest number of recorded orders.
- The dataset contains 107 missing payment-method values.
- No exact duplicate rows were identified.
- Transaction amounts match item price multiplied by quantity.

## Data Cleaning

The data preparation process will include:

- Checking missing values.
- Checking duplicate records.
- Standardizing column names.
- Converting dates into a consistent format.
- Validating numeric columns.
- Checking transaction calculations.
- Preparing data for analysis.

**Note:** The original date column contains mixed date formats and should be checked carefully before time-based analysis.

## Project Structure

```text
balaji-fast-food-sales-analysis/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── notebooks/
│   └── sales_analysis.ipynb
│
├── sql/
│   └── sales_analysis.sql
│
├── visualizations/
│
├── reports/
│
├── README.md
├── .gitignore
└── Balaji Fast Food Sales.csv
```

## Future Improvements

- Create an interactive sales dashboard.
- Perform advanced sales trend analysis.
- Develop SQL business analysis queries.
- Build automated data-cleaning scripts.
- Generate a detailed business performance report.

## Conclusion

This project demonstrates practical data analytics skills through restaurant sales data exploration, data cleaning, business analysis, and visualization.

The ultimate objective is to turn raw sales records into useful insights that support better business decisions.

## Author

**Data Analytics Portfolio Project**

GitHub: [Add your GitHub profile link here]
