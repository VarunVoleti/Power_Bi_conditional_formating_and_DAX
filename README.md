## 1️⃣ Conditional Formatting in Power BI

### 🔹 What it is:

 Conditional formatting dynamically changes visual appearance based on values.
 You can apply it to:
 Table & Matrix visuals
 Cards
 KPI
 Charts (data colors)
 Background color
 Font color
 Icons
Data bars

### ✅ Advantages

 Highlights insights instantly
 Makes dashboards interactive
 Good for variance analysis
 Helps identify outliers

### ❌ Disadvantages

 Overuse makes dashboard messy
 Too many colors reduce clarity

### 📊 Common Use Cases

 Profit < 0 → Red
 Sales > Target → Green
 Top 10% customers → Highlight
 Gradient color scale for revenue

### 🎯 Types of Conditional Formatting

 Based on rules (greater than, less than)
 Based on field value
 Based on color scale
 Based on DAX measure

<img width="1036" height="667" alt="powerbi_practice_pic7-conditional_formatting" src="https://github.com/user-attachments/assets/d5b688e2-41c5-4ade-b7ec-50ac2a2607b4" />

## Simple TOPN
```
evaluate 
TOPN(100,Sales)
```
### 🔹 What It Does

<img width="1130" height="667" alt="powerbi_practice_pic8-DAX1" src="https://github.com/user-attachments/assets/73d8c93e-60d3-457e-8f45-a85ade0ee6a1" />

##  TOPN + SELECTCOLUMNS Query
```
EVALUATE
SELECTCOLUMNS(
	TOPN(
		100,
		'Sales',
		'Sales'[SaleID],
		ASC
	),
```
### 🔹 What It Does
1️⃣ TOPN → Returns first 100 rows sorted by SaleID ascending
2️⃣ SELECTCOLUMNS → Select specific columns
3️⃣ ORDER BY → Final ordering

<img width="1111" height="670" alt="powerbi_practice_pic9-DAX2" src="https://github.com/user-attachments/assets/afdbd9f9-a36c-4802-b2f6-0d23304a52c4" />

## Simple Query
```
EVALUATE
Sales
```
This returns full Sales table.
Basic but important for debugging.

<img width="1128" height="666" alt="powerbi_practice_pic10-DAX3" src="https://github.com/user-attachments/assets/13860abc-0493-4a99-bd66-9551b416e85c" />

## Query
```
EVALUATE 
SUMMARIZE(Sales, 
			Sales[ProductID],
			"total_sales", sumx(Sales, Sales[Quantity] * Sales[UnitPrice]))
```
### 🔹 What It Does

Groups by ProductID
Calculates total_sales


<img width="929" height="378" alt="powerbi_practice_pic11-DAX4" src="https://github.com/user-attachments/assets/67e9ae46-4565-4cb0-b482-63520fd4ab28" />

## Query
```
EVALUATE
FILTER(
ADDCOLUMNS(Sales,
			"Product Name", RELATED(Products[ProductName]),
			"Total_sale", sumx(Sales,Sales[Quantity] * Sales[UnitPrice]))
, [total_sales] >=15)
```
### 🔹 What It Does

Step-by-step:

**1️⃣ ADDCOLUMNS**

Adds new columns to Sales table
Pulls Product Name
Creates Total_sale column

**2️⃣ SUMX**

Iterator function
Calculates row-wise Quantity * UnitPrice

**3️⃣ FILTER**

Filters rows where total_sales >= 15

<img width="1115" height="673" alt="powerbi_practice_pic12-DAX5" src="https://github.com/user-attachments/assets/1604e45a-0f17-47b9-a475-fc7237d38ed2" />

## Query
```
EVALUATE
SELECTCOLUMNS(Sales,
				"Product_Name", RELATED(Products[ProductName]),
				"Quality", Sales[Quantity])
```
### 🔹 What It Does

EVALUATE → Returns table result
SELECTCOLUMNS → Creates a new table with selected columns
RELATED() → Fetches column from related table

### ✅ What You Did Here

✔ Used relationship between Sales and Products
✔ Pulled ProductName from Products table
✔ Renamed columns
✔ Selected specific columns only

<img width="668" height="674" alt="powerbi_practice_pic13-DAX6" src="https://github.com/user-attachments/assets/1d97f726-ccbd-4c9a-886f-f9ed8428b46f" />

# DAX Language
## 🔹 What is DAX?

##vDAX = Data Analysis Expressions
### It is the formula language of Power BI.

### It is used for:

Calculated columns
Measures
Calculated tables
DAX queries

### Important DAX Concepts

1️⃣ Row Context
2️⃣ Filter Context
3️⃣ Context Transition
4️⃣ Iterator functions (SUMX, AVERAGEX)

<img width="1394" height="677" alt="powerbi_practice_pic14-DAX8" src="https://github.com/user-attachments/assets/379ea597-3d72-4013-99d1-05d5d3c5d176" />

## 2️⃣ Hierarchy in Power BI

###🔹 What it is:

Hierarchy allows drill-down analysis in visuals.

### Example:

**Date Hierarchy:**
Year
Quarter
Month
Day

**Location Hierarchy:**
Country
State
City

### ✅ Advantages

Drill-down capability
Structured reporting
Better time analysis

### ❌ Disadvantages

Can confuse if poorly structured
Too many levels slow performance

### 📊 Best Use Cases

Time-based analysis
Geographic analysis
Product Category → Subcategory

<img width="837" height="672" alt="powerbi_practice_pic15-hierarchies" src="https://github.com/user-attachments/assets/5ea33fa6-bee5-4a81-8516-c64f814a15b5" />


