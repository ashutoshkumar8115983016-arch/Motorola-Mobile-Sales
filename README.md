# 📱 Motorola Mobile Sales Dashboard — Power BI

An interactive multi-page Power BI dashboard analyzing **mobile sales performance** — total sales, units sold, transactions, average price, city-wise map, model performance, payment method split, and MTD / Same Period Last Year comparisons.

> **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## Project Objective

To build a mobile sales analytics dashboard that answers:

- What are the total **sales**, **units sold**, **transactions**, and **average price**?
- How are sales distributed **city-wise** across India?
- Which **Mobile Model** and **Brand** generate the most sales?
- What is the split across **Payment Methods** (UPI, Debit Card, Credit Card, Cash)?
- What does the **Customer Ratings** distribution look like?
- What are the **Month-wise** and **Day-wise** sales trends?
- How does **MTD (Month-to-Date)** sales compare with **Same Period Last Year**?

---

## Dashboard Pages & Previews

### 1. Dashboard (Main Overview)
![Motorola Dashboard](Screenshot/Dashboard.png)
- **KPI Cards (4)** — Total Sales (769M), Total Quantity (19K), Transactions (7M), Avg Price (40K)
- **Total Sales by City** — India map visual
- **Total Quantity by Month** — Jan to Dec line/area trend
- **Ratings by Customer** — Good / Poor / Average breakdown
- **Transaction by Payment Method** — Donut chart
- **Total Sales by Mobile Model** — iPhone SE, OnePlus Nord, Galaxy Note 20
- **Total Sales by Day Name** — Mon to Sun trend
- **Brand table** — Apple, OnePlus, Samsung with Total Sales & Transactions
- **Slicers** — Mobile Model, Payment Method, Brand + Month buttons (Jan–Dec)
- Left navigation: **MTD Report** | **SPLY Report**

### 2. MTD Report (Month-to-Date)
![MTD Report](Screenshot/MTD%20Report.png)
- KPI Cards — Total Sales (195M), Quantity (5K), Transactions (3M), Avg Price (40K)
- **MTD by Year, Quarter and Month** — line chart (Jan 2024 to Sep 2024 trend)
- Year slicer (2024)

### 3. SPLY Report (Same Period Last Year)
![SPLY Report](Screenshot/SPLY%20Report.png)
- KPI Cards — Total Sales (253M), Quantity (6K), Transactions (3M), Avg Price (40K)
- **Year / Quarter / Month / Day detail table** with daily sales
- **Total Sales and Same Period Last Year by Year** — bar chart (2021–2024)
- **Total Sales and Same Period Last Year by Year and Quarter** — clustered bar
- **Total Sales and Same Period Last Year by Month** — clustered bar
- Year slicer (2023)

---

## Data Model

**Tables:**
- `Sales Data` — Transaction ID, Units Sold, Price Per Unit, Mobile Model, Brand, Payment Method, City, Customer Rating, Day Name, Order Date
- `custom_calender` — Date, Year, Quarter, Month, Day

**Key logic:** Sales is calculated as `SUMX(Units Sold × Price Per Unit)` — row-level multiplication.

---

## DAX Highlights (7 Measures)

Full DAX reference is in [`Dax_s.xlsx`](Dax_s.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Units** | `Total_quantity` | `SUM('Sales Data'[Units Sold])` |
| **Revenue** | `total_sales` | `SUMX('Sales Data', [Units Sold] * [Price Per Unit])` |
| **Avg price** | `Avg_Price` | `AVERAGE('Sales Data'[Price Per Unit])` |
| **Transactions** | `Transaction` | `SUM('Sales Data'[Transaction ID])` |
| **Month-to-Date** | `MTD` | `TOTALMTD([total_sales], custom_calender[Date])` |
| **Last Year comparison** | `Same period last year` | `CALCULATE([total_sales], SAMEPERIODLASTYEAR(...))` |
| **Previous Year** | `PMY` | `CALCULATE([total_sales], PREVIOUSYEAR(...))` |

---

## Visuals Used

- **KPI Cards (4)** — Total Sales, Total Quantity, Transactions, Avg Price
- **Map Visual** — Total Sales by City (India)
- **Line/Area Charts** — Quantity by Month, MTD trend, Sales by Day Name
- **Donut Chart** — Payment Method split
- **Bar Charts** — Mobile Model sales, SPLY by Year / Quarter / Month
- **Table** — Brand-wise sales & transactions, Daily detail table
- **Slicers** — Mobile Model, Payment Method, Brand, Year
- **Buttons** — Month (Jan–Dec), Page navigation (Dashboard / MTD / SPLY)

---

## Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, custom calendar creation
- **DAX** — 7 custom measures (revenue, time intelligence, MTD, SPLY)

---

## Repository Contents

