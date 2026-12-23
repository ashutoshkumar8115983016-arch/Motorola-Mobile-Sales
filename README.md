# 📱 Motorola Mobile Sales Dashboard — Power BI

An interactive 2-page Power BI dashboard analyzing **mobile sales performance** — total sales, units sold, transactions, average price, city-wise map, model performance, payment method split, and MTD / Same Period Last Year comparisons.

> ⚠️ **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## 🎯 Project Objective

To build a mobile sales analytics dashboard that answers:

- Total **sales**, **units sold**, **transactions**, aur **average price** kya hai?
- **City-wise** sales kaisa distribute hai India me?
- Kaunsa **Mobile Model** aur **Brand** sabse zyada sales de raha hai?
- **Payment Method** (UPI, Debit Card, Credit Card, Cash) ka split kya hai?
- **Customer Ratings** ka distribution kaisa hai?
- **Month-wise** aur **Day-wise** sales trend kya hai?
- **MTD (Month-to-Date)** sales aur **Same Period Last Year** comparison kaisa hai?

---

## 🖥️ Dashboard Pages & Previews

### 1. Dashboard (Main Overview)
![Motorola Dashboard](dashboard.png)
- **KPI Cards (4)** — Total Sales (769M), Total Quantity (19K), Transactions (7M), Avg Price (40K)
- **Total Sales by City** — India map visual
- **Total Quantity by Month** — Jan to Dec line/area trend
- **Ratings by Customer** — Good / Poor / Average breakdown
- **Transaction by Payment Method** — Donut chart (UPI, Debit Card, Credit Card, Cash)
- **Total Sales by Mobile Model** — iPhone SE, OnePlus Nord, Galaxy Note 20
- **Total Sales by Day Name** — Mon to Sun trend
- **Brand table** — Apple, OnePlus, Samsung with Total Sales & Transactions
- **Slicers** — Mobile Model, Payment Method, Brand + Month buttons (Jan–Dec)
- Left navigation: **MTD Report** | **SPLY Report**

### 2. MTD Report (Month-to-Date)
![MTD Report](mtd_report.png)
- KPI Cards — Total Sales (195M), Quantity (5K), Transactions (3M), Avg Price (40K)
- **MTD by Year, Quarter and Month** — line chart (Jan 2024 to Sep 2024 trend)
- Year slicer (2024)

### 3. SPLY Report (Same Period Last Year)
![SPLY Report](sply_report.png)
- KPI Cards — Total Sales (253M), Quantity (6K), Transactions (3M), Avg Price (40K)
- **Year / Quarter / Month / Day detail table** with daily sales
- **Total Sales and Same Period Last Year by Year** — bar chart (2021–2024)
- **Total Sales and Same Period Last Year by Year and Quarter** — clustered bar
- **Total Sales and Same Period Last Year by Month** — clustered bar
- Year slicer (2023)

---

## 🧱 Data Model

**Tables:**
- `Sales Data` — Transaction ID, Units Sold, Price Per Unit, Mobile Model, Brand, Payment Method, City, Customer Rating, Day Name, Order Date
- `custom_calender` — Date, Year, Quarter, Month, Day

**Key measures logic:** Sales is calculated as `SUMX(Units Sold × Price Per Unit)` — row-level multiplication, not just a pre-aggregated sum.

---

## 🧮 DAX Highlights (7 Measures)

Full DAX reference is in [`DAX_Measures.xlsx`](DAX_Measures.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Units** | `Total_quantity` | `SUM('Sales Data'[Units Sold])` |
| **Revenue** | `total_sales` | `SUMX('Sales Data', [Units Sold] * [Price Per Unit])` — row-level multiplication |
| **Avg price** | `Avg_Price` | `AVERAGE('Sales Data'[Price Per Unit])` |
| **Transactions** | `Transaction` | `SUM('Sales Data'[Transaction ID])` |
| **Month-to-Date** | `MTD` | `TOTALMTD([total_sales], custom_calender[Date])` |
| **Last Year comparison** | `Same period last year` | `CALCULATE([total_sales], SAMEPERIODLASTYEAR(...))` |
| **Previous Year** | `PMY` | `CALCULATE([total_sales], PREVIOUSYEAR(...))` |

**Key takeaway:** `SUMX` ka use row-level sales calculation ke liye, aur `TOTALMTD` + `SAMEPERIODLASTYEAR` + `PREVIOUSYEAR` se time-intelligence comparisons.

---

## 📈 Visuals Used

- **KPI Cards (4)** — Total Sales, Total Quantity, Transactions, Avg Price (icon ke saath)
- **Map Visual** — Total Sales by City (India)
- **Line/Area Charts** — Quantity by Month, MTD trend, Sales by Day Name
- **Donut Chart** — Payment Method split
- **Bar Charts** — Mobile Model sales, SPLY by Year / Quarter / Month
- **Table** — Brand-wise sales & transactions, Daily detail table
- **Slicers** — Mobile Model, Payment Method, Brand, Year
- **Buttons** — Month (Jan–Dec), Page navigation (Dashboard / MTD / SPLY)

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, custom calendar creation
- **DAX** — 7 custom measures (revenue, time intelligence, MTD, SPLY)

---

## 📂 Repository Contents
