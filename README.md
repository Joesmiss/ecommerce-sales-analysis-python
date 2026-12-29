# E-commerce Sales Analysis with Python

A portfolio project demonstrating data cleaning, exploratory data analysis (EDA), descriptive statistics and visualization using Python.

## Project overview

This project analyses an e-commerce transactions dataset containing **121 rows and 12 columns** before cleaning. The workflow checks data quality, removes exact duplicate records, standardizes text fields, handles missing quantity and revenue values using the supplied pricing fields, parses order dates, derives profit, and explores revenue and order patterns.

**Tools:** Python, Pandas, Matplotlib, JupyterLab.

## Questions explored

- What data-quality issues are present?
- Which product categories contribute the most revenue?
- How are recorded orders distributed across cities?
- What is the monthly revenue pattern from January to March 2026?

## Data preparation

- Removed 1 exact duplicate row (121 to 120 rows).
- Standardized whitespace and text casing in categorical fields.
- Replaced missing customer, city and payment method labels with explicit `Unknown` values.
- Estimated missing quantity from revenue and discounted unit price.
- Estimated missing revenue from quantity and discounted unit price.
- Parsed dates using the `DD/MM/YYYY` format; invalid dates were retained as missing dates.
- Calculated profit as revenue less recorded cost.

## Selected findings

Using the cleaning rules in the notebook:

| Metric | Result |
|---|---:|
| Rows after duplicate removal | 120 |
| Total revenue | ₦5,995,855.00 |
| Total cost | ₦4,100,940.34 |
| Total profit | ₦1,894,914.66 |
| Calculated profit margin | 31.6% |
| Invalid dates remaining | 1 |

**Revenue by category:** Furniture is the largest category in this sample, followed by Electronics, Stationery and Lifestyle.

**Monthly revenue (valid dates only):**

- 2026-01: ₦1,771,875.00
- 2026-02: ₦2,236,615.00
- 2026-03: ₦1,972,865.00

## Visualizations

### Revenue by category
![Revenue by category](outputs/revenue_by_category.png)

### Orders by city
![Orders by city](outputs/orders_by_city.png)

### Monthly revenue trend
![Monthly revenue trend](outputs/monthly_revenue_trend.png)

## Repository structure

```text
ecommerce-sales-analysis-python/
├── data/
│   └── bootcamp_ecommerce_sales_dataset_anonymized.csv
├── notebooks/
│   └── ecommerce_sales_analysis.ipynb
├── outputs/
│   ├── cleaned_ecommerce_sales.csv
│   ├── revenue_by_category.png
│   ├── orders_by_city.png
│   └── monthly_revenue_trend.png
├── README.md
└── requirements.txt
```

## Run the project

1. Clone or download this repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open `notebooks/ecommerce_sales_analysis.ipynb` in JupyterLab.
4. Run the cells from top to bottom.

## Limitations and next steps

This is a small practice dataset. The imputation logic assumes that recorded revenue equals quantity multiplied by unit price after discount. That assumption should be validated against source-system rules before use in production or financial reporting. One invalid date remains and is excluded from monthly trend analysis. Further work could include product profitability, payment-method analysis and customer-level trends.
