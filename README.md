# E-Commerce Sales Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

An end-to-end exploratory data analysis project that evaluates sales performance, profitability, product categories, sub-categories, and customer segments in a retail superstore dataset.

**Tools:** Python, Pandas, NumPy, Plotly, Jupyter Notebook  
**Dataset:** 9,994 order records from 2014 to 2017  
**Analysis type:** Descriptive analytics and business intelligence

---

## Business Objective

The project turns order-level retail data into decision-support insights. It identifies revenue and profit trends, high-performing products, loss-making sub-categories, and customer segments that generate the strongest commercial returns.

The analysis answers questions such as:

- How did sales and profit change over time?
- Which month and year contributed the most revenue?
- Which product categories and sub-categories perform best?
- Which products generate losses?
- Which customer segment has the highest sales and profit?
- How much sales revenue is required to generate one unit of profit in each segment?

---

## Key Results

| Metric | Result |
|---|---:|
| Total orders analyzed | 9,994 |
| Reporting period | January 2014 - December 2017 |
| Total sales | $2.297 million |
| Total profit | $286,397 |
| Overall profit margin | 12.47% |

### Commercial Findings

- **Technology** generated the highest category sales at **$836,154** and the highest category profit at **$145,455**.
- **November** was the strongest month for sales, with **$352,461** in revenue.
- **December** was the strongest month for profit, with **$43,369**.
- **Phones** and **Chairs** were the top sub-categories by sales.
- **Copiers** was the most profitable sub-category, generating **$55,618** in profit.
- **Tables** and **Bookcases** were loss-making sub-categories overall; Tables had the largest loss at **-$17,725**.
- The **Consumer** segment contributed the most sales (**$1.161 million**) and profit (**$134,119**).

> Sales-to-profit ratio is calculated as `Total Sales / Total Profit`. A lower ratio indicates that a segment produces profit with less revenue, while a higher ratio indicates lower relative profit efficiency.

| Customer segment | Sales | Profit | Sales-to-profit ratio |
|---|---:|---:|---:|
| Consumer | $1,161,401 | $134,119 | 8.66 |
| Corporate | $706,146 | $91,979 | 7.68 |
| Home Office | $429,653 | $60,299 | 7.13 |

---

## Dashboard and Visual Analysis

The notebook uses interactive Plotly charts. Static previews are included below for quick viewing.

### Monthly Sales Trend

![Monthly Sales Analysis](Images/Monthly%20Sales%20Analysis.png)

### Monthly Profit Trend

![Monthly Profit Analysis](Images/Monthly%20Profit%20Analysis.png)

### Sales by Category

![Sales Analysis by Category](Images/Sales%20analysis%20by%20Category.png)

### Profit by Category

![Profit Analysis by Category](Images/profit%20analysis%20by%20category.png)

### Sales by Sub-Category

![Sales Analysis by Sub-Category](Images/Sales%20analysis%20by%20sub-Category.png)

### Profit by Sub-Category

![Profit Analysis by Sub-Category](Images/profit%20analysis%20by%20sub%20category.png)

### Sales and Profit by Customer Segment

![Sales and Profit by Customer Segment](Images/sales%20and%20profit%20analysis%20by%20customer%20Segment.png)

### Sales-to-Profit Ratio

![Sales-to-Profit Ratio](Images/sales%20to%20profit%20ratio.png)

---

## Project Workflow

1. **Data loading:** Imported the CSV dataset into a Pandas DataFrame.
2. **Data inspection:** Reviewed schema, data types, row count, and missing values.
3. **Date transformation:** Converted order dates to datetime format and extracted month and year features.
4. **Descriptive analysis:** Grouped sales and profit by time period, category, sub-category, and segment.
5. **Ratio analysis:** Calculated sales-to-profit ratios for customer segments.
6. **Visualization:** Created interactive line, pie, and bar charts with Plotly.
7. **Business interpretation:** Converted numerical outputs into findings and recommendations.

---

## Analysis Performed

- Monthly sales aggregation
- Monthly profit aggregation
- Sales and profit by product category
- Sales and profit by product sub-category
- Sales and profit by customer segment
- Sales-to-profit ratio by customer segment
- Identification of best- and worst-performing periods and product groups

---

## Dataset

[Sample - Superstore.csv](Sample%20-%20Superstore.csv)

The dataset contains 9,994 retail order records with 21 columns.

Important fields include:

| Field | Description |
|---|---|
| `Order Date` | Date the customer order was placed |
| `Ship Date` | Date the order was shipped |
| `Segment` | Customer segment: Consumer, Corporate, or Home Office |
| `Category` | High-level product category |
| `Sub-Category` | Detailed product category |
| `Sales` | Order revenue |
| `Quantity` | Units sold |
| `Discount` | Discount applied to the order |
| `Profit` | Profit or loss generated by the order |
| `Region` | Geographic sales region |

The dataset contains no missing values in the current 9,994-row file.

---

## Repository Structure

```text
E-Commerce-Sales-Analysis/
|-- E-Commerce Sales Analysis.ipynb
|-- Sample - Superstore.csv
|-- Images/
|   |-- Monthly Sales Analysis.png
|   |-- Monthly Profit Analysis.png
|   |-- Sales analysis by Category.png
|   |-- Sales analysis by sub-Category.png
|   |-- profit analysis by category.png
|   |-- profit analysis by sub category.png
|   |-- sales and profit analysis by customer Segment.png
|   |-- sales to profit ratio.png
|-- Data Analysis with Python.pptx
`-- README.md
```

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone <repository-url>
cd E-Commerce-Sales-Analysis
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy plotly jupyter
```

### 4. Open the notebook

```bash
jupyter notebook "E-Commerce Sales Analysis.ipynb"
```

Run all notebook cells from top to bottom. The CSV file should remain in the repository root.

---

## Business Recommendations

Based on the analysis:

1. **Prioritize Technology:** It is the leading category by both sales and profit.
2. **Protect year-end demand:** November and December generate especially strong revenue and profit.
3. **Review discount strategy:** Losses in Tables and Bookcases may require margin, pricing, or discount analysis.
4. **Promote high-profit products:** Copiers, Phones, Accessories, and Paper show strong profit contribution.
5. **Retain Consumer customers:** This segment drives the largest sales and absolute profit contribution.
6. **Investigate regional and customer-level effects:** The current notebook does not yet include profitability modeling or causal analysis.

---

## Technical Skills Demonstrated

- Data loading and cleaning with Pandas
- Exploratory data analysis
- Aggregation using `groupby`
- Date transformation and time-series analysis
- Ratio and margin calculation
- Data visualization with Plotly
- Turning analytical findings into business recommendations
- Documenting a reproducible Jupyter Notebook workflow

<!-- ---

## Possible Interview Questions and Answers

**What was the objective of this project?**  
The objective was to analyze order-level retail sales data and identify revenue and profit patterns that could help management make product and customer decisions.

**How was the data prepared?**  
I loaded the CSV with Pandas, inspected the schema and missing values, converted `Order Date` to datetime format, and created month/year fields for trend analysis.

**What were the most important findings?**  
Technology was the leading category, November had the highest sales, December had the highest profit, and Tables and Bookcases generated losses.

**How did you calculate the sales-to-profit ratio?**  
I grouped sales and profit by customer segment and divided total sales by total profit for each segment.

**What insights could management act on?**  
Management could prioritize high-profit categories, review loss-making sub-categories, align inventory with seasonal demand, and protect the high-value Consumer segment.

**What are the limitations of this analysis?**  
The analysis is descriptive; it does not establish causation. It uses historical Superstore data and does not include customer acquisition cost, advertising spend, product cost beyond profit, or real-time data.

**How would you improve this project?**  
I would add automated data quality checks, a reusable Python script, a requirements file, dashboard-level KPI cards, forecasting, region/state analysis, customer cohort analysis, and a Power BI or Tableau version.

---

## Presentation

A slide presentation is also available: [Data Analysis with Python.pptx](Data%20Analysis%20with%20Python.pptx) -->
