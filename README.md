# Superstore Sales Analysis

Exploratory data analysis of retail sales data, focusing on trends across categories, time, regions, and products.

## Dataset
Sample Superstore dataset — 9,800 orders with details on category, region, dates, and sales amounts.

## Key Findings

### Sales by Category
![Sales by Category](sales_by_category.png)

Sales are relatively balanced across Technology, Furniture, and Office Supplies, with no single category dominating significantly.

### Monthly Sales Trend
![Monthly Sales Trend](monthly_sales_trend.png)

Clear seasonal pattern: sales peak sharply at the end of each year (likely driven by holiday shopping), followed by a sudden drop in January — consistent across all years in the dataset.

### Sales by Region
![Sales by Region](sales_by_region.png)

West and East regions generate the highest sales, consistent with their large populations. Interestingly, West slightly outperforms East despite East having a larger population — possibly due to differences in store concentration or customer purchasing power.

### Top Sub-Categories
![Top Sub-Categories](top_subcategories.png)

Phones lead in sales, likely driven by frequent upgrades and gift purchases. Several other top sub-categories (Chairs, Storage, Tables, Bookcases) are office furniture-related, suggesting a significant share of B2B or home-office customers.

## Tech Stack
- Python
- pandas
- seaborn / matplotlib

## Files
- `sales_eda.ipynb` — full notebook with analysis and visualizations