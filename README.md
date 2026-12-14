# Global Superstore Sales Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of the Global Superstore dataset using Python. The objective is to analyse sales and profit performance, understand customer segments, explore product categories, and identify meaningful business insights from historical sales data.

The analysis uses data visualization and statistical techniques to understand sales patterns and support data-driven business decisions.

## Objectives

- Analyse overall sales and profit performance.
- Understand sales distribution across product categories.
- Compare sales and profitability across different business segments.
- Explore the relationship between sales and profit.
- Identify patterns and trends through data visualization.
- Generate insights that can support business decision-making.

## Dataset Information

The project uses the Global Superstore dataset.

- Total Records: 51,290
- Total Columns: 24
- Data Format: CSV
- Dataset contains information about orders, customers, products, sales, discounts, profit, and shipping.

### Important Features

| Feature | Description |
|---|---|
| Order ID | Unique order identification |
| Order Date | Date when the order was placed |
| Ship Date | Date when the order was shipped |
| Ship Mode | Shipping method |
| Customer Name | Customer details |
| Segment | Customer segment |
| Country | Country of order |
| Region | Sales region |
| Category | Product category |
| Sub-Category | Product sub-category |
| Sales | Revenue generated |
| Quantity | Number of products sold |
| Discount | Discount offered |
| Profit | Profit earned |
| Shipping Cost | Cost of shipping |

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization

## Project Workflow

1. **Data Loading:** Imported the Global Superstore dataset using Pandas.
2. **Data Inspection:** Examined dataset dimensions, column names, data types, and basic information.
3. **Data Cleaning:** Checked data quality, missing values, and duplicate records.
4. **Exploratory Data Analysis:** Analysed sales and profit across different product categories.
5. **Data Visualization:** Created charts to understand patterns and relationships in the dataset.
6. **Business Interpretation:** Used the analysis to understand sales performance and profitability.

## Analysis Performed

### 1. Category-wise Sales and Profit Analysis
Compared total sales and profit across three major categories:
- Furniture
- Office Supplies
- Technology

### 2. Sales Distribution
Used a histogram to understand the distribution of sales values.

### 3. Sales by Product Category
Created a bar chart to compare total sales across product categories.

### 4. Relationship Between Sales and Profit
Used a scatter plot to explore the relationship between sales and profit.

## Key Findings

- Technology generated the highest total sales among the three product categories.
- Technology also recorded the highest total profit.
- Office Supplies generated higher profit than Furniture despite having lower sales.
- Furniture recorded comparatively lower profitability.
- The analysis highlights the importance of evaluating both sales and profit rather than focusing only on revenue.

### Category-wise Performance

| Category | Total Sales | Total Profit |
|---|---:|---:|
| Furniture | 4,110,874 | 285,204.72 |
| Office Supplies | 3,787,070 | 518,473.83 |
| Technology | 4,744,557 | 663,778.73 |

## Business Recommendations

- Focus on high-performing product categories to improve revenue.
- Review pricing and discount strategies for less profitable categories.
- Monitor profit margins alongside sales performance.
- Use category-wise analysis to support inventory and business planning.
- Apply data-driven insights to improve overall business performance.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open the project notebook.
5. Run the cells sequentially to reproduce the analysis.

## Project Structure

```text
Global-Superstore-Sales-Analysis/
│
├── Global_Superstore_Sales_Analysis_Vashvi_Gupta.ipynb
├── Global Superstore.xlsx - Orders.csv
└── README.md
```

*Note: Keep the dataset filename consistent with the filename used in the notebook.*

## Conclusion

This project demonstrates how Python can be used for data cleaning, exploratory data analysis, and visualization to understand business performance. The analysis provides insights into sales trends, category-wise profitability, and the relationship between sales and profit.

It also demonstrates practical application of data analytics techniques to support informed business decisions.


**Vashvi Gupta**  
