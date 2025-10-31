# ElevateLabs_Task8_SimpleSalesDashboard
Create a basic interactive dashboard that shows sales performance by product, region, and month.

# 📊 Task 8: Simple Sales Dashboard Design – Elevate Labs

### 🧠 Internship: Elevate Labs – Data Analyst Program  
**Objective:** Create a clean, interactive sales dashboard that shows sales performance by product, region, and month using Power BI.

## 📂 Dataset
**File Used:** `Sample - Superstore.csv`  
**Source:** Sample retail dataset used for sales analysis tasks.  

**Key Columns:**
- `Order Date`
- `Region`
- `Category`
- `Sales`
- `Profit`
- `Segment`
- `Product Name`

## 🧩 Dashboard Overview
The dashboard highlights key business metrics and insights through multiple visuals that track sales trends, profit performance, and category contributions.  
It also includes interactive slicers for dynamic filtering by region and category.

## 📈 Visuals Created

| No. | Chart Name | Type | Purpose |
|:--:|-------------|------|----------|
| 1 | **Monthly Sales Trend** | Line Chart | Shows monthly sales changes and identifies seasonal peaks. |
| 2 | **Sales by Region** | Clustered Bar Chart | Compares total sales across regions. |
| 3 | **Sales by Category** | Donut Chart | Shows category contribution to total sales. |
| 4 | **Profit by Category** | Column Chart | Displays which product categories are most profitable. |
| 5 | **Sales vs Profit** | Scatter Chart | Shows correlation between sales and profit per category. |
| 6 | **Top 10 Products by Sales** | Bar Chart | Highlights best-selling products. |
| 7 | **Sales & Profit by Month** | Combo Chart (Line + Column) | Compares monthly revenue vs profit trend. |
| 8 | **Sales by Segment & Region** | Stacked Column Chart | Displays how each customer segment performs across regions. |
| 9 | **KPI Cards** | Card Visuals | Quick summary of Total Sales and Total Profit. |
| 10 | **Slicers** | Region / Category / Segment / Year | Makes dashboard interactive. |

## 🪜 Steps Followed

1. **Data Import & Cleaning**
   - Loaded dataset in Power BI using *Get Data → Text/CSV*.
   - Checked data types:
     - `Order Date` → Date
     - `Sales`, `Profit` → Decimal
   - Removed nulls or duplicates.

2. **Dashboard Design**
   - Added KPI Cards for Total Sales & Profit.
   - Created 8 different visuals (see above table).
   - Used consistent color palette. 
   - Placed slicers for Region, Category, Year and Segment.

3. **Interactivity & Formatting**
   - Linked slicers to all visuals.

4. **Export**
   - Exported dashboard as `Task8_SimpleSalesDashboard.pbix`.
   - Saved insights summary in `Task8_Sales_Insights.txt`.

## 💡 Key Insights
- **West Region** achieved the highest sales.  
- **Technology** category generates the most profit.  
- **November–December** show peak sales months (holiday season).  
- **High discounts** reduce overall profit margins.  
- **Corporate segment** contributes the most consistent revenue.

## 🧰 Tools Used
- **Power BI Desktop** – Dashboard design & visualization  
- **Excel / CSV** – Dataset review  
- **Power Query** – Data cleaning and transformations  

## 🏁 Deliverables

| File Name | Description |
|------------|--------------|
| `Sample - Superstore.csv` | Original dataset used |
| `Task8_SimpleSalesDashboard.pbix` | Created dashboard |
| `Task8_Sales_Insights.txt` | Text file with written insights |
| `SimpleSalesDashboard_Screenshot` | Image containing dashboard screenshot |
| `README.md` | Documentation file (this one) |

# 🧾 **Summary:**  
This dashboard effectively demonstrates data visualization and storytelling through key metrics like *Sales, Profit, Category, and Region*, enabling business users to quickly understand performance and trends.


---
*Created by Komal for the Data Analyst Internship Program.*

