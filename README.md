# E-Commerce Sales & Customer Analytics

An end-to-end Python analytics pipeline analyzing **3 stores**, **4 product categories**, and **365 days** of e-commerce sales data. It covers data validation, Pandas-based cleaning and exploratory analysis, IQR outlier detection, and a 6-subplot composite Matplotlib dashboard.

![E-Commerce Sales & Customer Analytics Dashboard](dashboard.png)

## Project Structure

- `analytics_engine.ipynb` — Reproducible notebook for data loading, validation, cleaning, EDA, outlier detection, and dashboard rendering
- `sales_data.csv` — Validated transaction dataset (365 days across 3 stores and 4 categories)
- `store_config.json` — Store configuration metadata
- `dashboard.png` — Composite 6-panel visualization exported from Matplotlib
- `.gitignore` — Excludes local archives, checkpoints, and OS/editor artifacts

## Key Features

- **Data Validation & Cleaning:** Schema and integrity checks with Pandas prior to aggregation.
- **IQR Outlier Detection:** Flags anomalous sales spikes using the Interquartile Range method to separate outliers from normal trends.
- **6-Subplot Dashboard (`dashboard.png`):**
  1. Monthly sales performance trend (line plot)
  2. Total revenue by product category (bar chart)
  3. Units sold vs. discount percentage with IQR outliers highlighted (scatter plot)
  4. Customer rating distribution (histogram)
  5. Market share by store (pie chart)
  6. 3D view of sales vs. rating vs. units sold (3D scatter plot with colorbar)
  1. Clone the repository:
   ```bash
   git clone 1. Clone the repository:
   ```bash
   git clone (https://github.com/mayankbhalla02-crypto/ecommerce-sales-analytics)
   cd <mayankbhalla02-crypto/ecommerce-sales-analytics>


