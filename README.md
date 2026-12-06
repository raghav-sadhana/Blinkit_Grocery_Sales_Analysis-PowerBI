# BlinkIT Grocery Sales Analysis (Power BI Project)

## Overview
This project analyzes BlinkIT grocery sales data using **Power BI** to uncover business insights such as sales by fat content, item type, outlet size and location. The project covers data cleaning in Power Query, DAX measures for the key KPIs, and an interactive dashboard with a Select Metric parameter that switches the charts between measures.

![Dashboard](Dashboard.png)

## Objective
The goal of this project is to answer key business questions such as:
- What are the total sales, average sales, number of distinct items and average rating?
- How does fat content affect total sales, overall and by outlet type?
- Which item types perform best in total sales?
- How do outlet establishment year, outlet size and outlet location influence total sales?
- What do all key metrics look like for each outlet type?

## Dataset
The dataset (`BlinkIT_Grocery_Data.xlsx`) contains 8,523 product records across 10 outlets, with the following columns:

| Column | Description |
|---|---|
| Item Identifier | Unique item code |
| Item Fat Content | Low Fat or Regular (cleaned from LF, low fat, reg) |
| Item Type | 16 product categories |
| Outlet Identifier | Outlet code (10 outlets) |
| Outlet Establishment Year | Year the outlet was set up |
| Outlet Size | Small, Medium or High |
| Outlet Location Type | Tier 1, Tier 2 or Tier 3 |
| Outlet Type | Grocery Store or Supermarket Type 1, 2 or 3 |
| Sales | Sales value of the item |
| Rating | Customer rating |

## Tools Used
- **Power BI Desktop**
- Power BI concepts: Power Query data cleaning, DAX measures, slicers, a Fields parameter (Select Metric), matrices and charts

## Project Workflow

### 1. Data Cleaning (Power Query)
- Standardised Item Fat Content: LF and low fat became **Low Fat**, and reg became **Regular**

### 2. DAX Measures (Key Measures)

**1. Total sales**
```DAX
Total_Sales = SUM( 'BlinkIT Grocery Data'[Sales] )
```

**2. Average sales**
```DAX
Average_Sales = AVERAGE( 'BlinkIT Grocery Data'[Sales] )
```

**3. Number of distinct items**
```DAX
No_of_Items = DISTINCTCOUNT( 'BlinkIT Grocery Data'[Item Identifier] )
```

**4. Average rating**
```DAX
Average_Rating = AVERAGE( 'BlinkIT Grocery Data'[Rating] )
```

### 3. Dashboard Design
- **KPI cards:** Total Sales, Average Sales, Number of Items and Average Rating
- **Select Metric parameter:** switches the fat content, item type, outlet location and outlet size charts between the four measures
- **Sales by Fat Content** (pie chart)
- **Sales by Item Type** (bar chart)
- **Sales by Outlet Location** (clustered bar chart, split by fat content)
- **Outlet Establishment Trend** (line chart)
- **Sales by Outlet Size** (bar chart)
- **All Metrics by Outlet Type** (table with Outlet Type, Total Sales, Average Sales, Number of Items and Average Rating)

## Assumptions
- **Number of items** counts distinct Item Identifiers, so an item sold at several outlets is counted once.
- Sales are used as they appear in the dataset. The currency is not stated, so values are shown without a currency symbol.
- Outlet Size is used as given. A few outlets have more than one size in the data, which is noted here as a data-quality observation.

## Key Insights
- Total sales are **1.20M**, with an average sale of **140.99**.
- Supermarket Type 1 has the largest share of sales, with about **788K** of the total.
- Low Fat items account for about **65%** of total sales, and Regular items about **35%**.
- Fruits and Vegetables is the top item type by total sales, at about **178K**.
- Medium-size outlets have the highest total sales, at about **508K**.

## Repository Structure
```
Blinkit_Grocery_Sales_Analysis-PowerBI/
│── Blinkit_Grocery_Sales_Analysis.pbix
│── BlinkIT_Grocery_Data.xlsx
│── Dashboard.png
│── README.md
```

## How to Use
1. Clone or download this repository
2. Open `Blinkit_Grocery_Sales_Analysis.pbix` in Power BI Desktop
3. If prompted, point the data source to `BlinkIT_Grocery_Data.xlsx` (Home → Transform data → Data source settings)
4. Use the Select Metric buttons to switch the charts between measures

## Author
*Raghav Sadhana*  
[LinkedIn](https://www.linkedin.com/in/raghav-sadhana-710a1a318) | [GitHub](https://github.com/raghav-sadhana)
