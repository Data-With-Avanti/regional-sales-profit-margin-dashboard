
# Regional Sales & Profit Margin Dashboard

An interactive business intelligence and data analytics project built using Python to analyze retail sales, profitability, regional performance, and business trends using the Sample Superstore dataset.

## 1. Project Overview

The objective of this project is to transform raw retail sales data into meaningful business insights through data preprocessing, exploratory data analysis (EDA), KPI calculations, and interactive visualizations.

The dashboard enables users to explore sales and profitability across different regions, product categories, sub-categories, and years.

## 2. Project Objectives

- Evaluate overall sales and profit performance.
- Compare regional sales and profitability.
- Analyze monthly sales trends.
- Identify profitable and loss-making product sub-categories.
- Calculate and monitor profit margins.
- Develop an interactive dashboard for business analysis.

## 3. Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Plotly | Interactive visualizations |
| ipywidgets | Dashboard filters |
| Kaggle Notebook | Development environment |

## 4. Dataset Description

**Dataset:** Sample Superstore

- Total Records: 9,994
- Original Columns: 21
- Data Type: Retail sales transaction data

Key attributes include:
- Order Date and Ship Date
- Customer and Product Details
- Region, State and City
- Category and Sub-category
- Sales, Quantity, Discount and Profit

## 5. Project Workflow

### Step 1: Data Loading
- Imported the dataset using Pandas.
- Inspected dataset dimensions, columns, and data types.

### Step 2: Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Verified data consistency.
- Converted date columns into datetime format.

### Step 3: Feature Engineering

Created additional analytical columns:
- Year
- Month
- Month Name
- Profit Margin

**Profit Margin Calculation:**

`Profit Margin (%) = (Profit / Sales) × 100`

For overall and regional reporting, profit margin is calculated using total profit divided by total sales.

### Step 4: Exploratory Data Analysis (EDA)

Performed analysis to understand:
- Overall sales and profit.
- Regional performance.
- Category-wise profitability.
- Sub-category performance.
- Monthly sales trends.
- Order and customer metrics.

### Step 5: KPI Development

Calculated key business metrics:
- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Overall Profit Margin
- Average Order Value

### Step 6: Data Visualization

Developed interactive visualizations using Plotly:

- Regional Sales Performance
- Regional Profit Analysis
- Monthly Sales Trend
- Category-wise Profit Contribution
- Sub-category Profitability

### Step 7: Interactive Dashboard

Developed an interactive dashboard using Plotly and ipywidgets.

**Available Filters:**
- Region
- Product Category
- Year

The dashboard dynamically updates KPI values and visualizations based on selected filters.

## 6. Dashboard Highlights

- Interactive business performance monitoring.
- Regional sales and profit comparisons.
- Monthly trend analysis.
- Category and sub-category profitability insights.
- Dynamic KPI calculations.

## 7. Project Structure

```text
Regional-Sales-Profit-Margin-Dashboard/
│
├── regional-sales-profit-margin-dashboard.ipynb
└── README.md
```

## 8. How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Kaggle or a compatible Jupyter environment.
3. Load the Sample Superstore dataset.
4. Execute the notebook cells sequentially.
5. Explore the interactive dashboard using the available filters.

## 9. Key Learning Outcomes

- Data preprocessing and feature engineering.
- Exploratory Data Analysis.
- Business KPI development.
- Profitability and trend analysis.
- Interactive dashboard development.
- Data-driven business interpretation.

## 10. Future Scope

- Sales forecasting using machine learning.
- Customer segmentation and analysis.
- Advanced profitability insights.
- Additional dashboard filters and reporting.

---

**Project Domain:** Data Analytics & Business Intelligence

**Tools:** Python | Pandas | NumPy | Plotly | ipywidgets

**Development Platform:** Kaggle Notebook

<img width="1275" height="616" alt="image" src="https://github.com/user-attachments/assets/e1c16425-7bfe-4324-8949-f20a9725cadf" />
<img width="1242" height="632" alt="image" src="https://github.com/user-attachments/assets/0f91e742-f4c0-4370-a24d-68178bb7d10d" />
<img width="1292" height="672" alt="image" src="https://github.com/user-attachments/assets/4fd5e8c5-80d0-4dd8-a66c-75ff959791e9" />
<img width="1247" height="602" alt="image" src="https://github.com/user-attachments/assets/fb2e2ab7-b362-428c-a7a3-beb661b46968" />



