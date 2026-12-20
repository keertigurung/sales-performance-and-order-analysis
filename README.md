# 📊 H1 2026 Sales Performance & Order Analytics Dashboard

<img width="1617" height="1057" alt="Screenshot 2026-12-20 162021" src="https://github.com/user-attachments/assets/d0245d46-a4c4-4bf7-a571-4f7d7be3634f" />

---

An end-to-end **Data Cleaning, ETL, and Interactive MIS Dashboard** project built in Microsoft Excel and Power Query. This project transforms a messy 3,500-row retail electronics dataset into a reconciled, executive-ready reporting tool.

---

## 🎯 Project Objectives

1. **End-to-End Data Cleaning** – Resolve duplicates, mixed date formats, currency strings, negative prices, inconsistent text casing, and missing values using both Power Query (automated ETL) and Excel Formulas (manual audit).
2. **Keep All Records & Cross-Check** – Instead of deleting incomplete rows, I labeled them (*Unspecified*, *Unassigned*) so that the cleaned total always matches the raw file exactly (100% reconciliation).
3. **Interactive Executive Reporting** – Design a dynamic MIS dashboard enabling stakeholders to filter sales KPIs, monthly trends, product performance, sales rep rankings, and order statuses in real time.

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dashboard, slicers, PivotTables |
| Power Query (M-code) | Automated ETL & data transformation |
| Excel Formulas | Manual audit & cross-check |

---

## 🛠️ Data Cleaning & ETL Pipeline

| Column / Field | Raw Data Issues Identified | Cleaning & Standardization Solution |
|---|---|---|
| Order ID | Extra spaces, inconsistent casing, and 55 duplicate rows | Trimmed whitespace, standardized to uppercase, and deduplicated (3,500 → 3,445 unique orders) |
| Order Date | 6+ mixed formats (DD-MM-YYYY, MM/DD/YYYY, YYYY/MM/DD, text months) & 15 blanks | Built custom Power Query M-code conditional logic to parse all dates into ISO format (YYYY-MM-DD) with zero errors |
| City & State | Spelling variants (Bombay, Calcutta, Kolkota, Bangalore), casing issues, blanks | Standardized to Title Case, unified city names (Mumbai, Kolkata, Bengaluru), and labeled missing entries as *Unspecified* |
| Product | Inconsistent spacing (Lap Top, Key Board, Web Cam, Smart Phone) & casing | Trimmed spaces, applied Proper Case, and unified product naming conventions across all 8 SKUs |
| Unit Price & Total | Currency symbols (₹), commas, text-stored numbers, and negative prices | Stripped ₹ and commas, converted negative values using ABS, cast to numeric types, and recalculated Quantity × Unit Price |
| Payment Method | Abbreviations (NB, CC), extra spaces, and blank entries | Expanded NB → Net Banking and CC → Credit Card, standardized casing, and labeled blanks as *Unknown* |
| Email & Phone | Double dots (..), internal spaces, uppercase emails, +91 prefixes, hyphens | Cleaned email syntax to lowercase (*No Email* for blanks) and standardized phone numbers to 10-digit strings |
| Discount & Status | Mixed percentages (20, "15%", blanks) and status casing (delivered, PENDING) | Converted all discounts to true decimal percentages (0%–20%) and standardized statuses to Title Case |

---

## ✅ Results at a Glance

| Metric | Before | After |
|---|---|---|
| Total Rows | 3,500 | 3,445 (deduplicated) |
| Date Errors | 6+ formats, 15 blanks | 15 blanks |
| Revenue Reconciliation | — | 100% |
| Dashboard | — | 5 interactive slicers |

---

## 📈 Key Business Insights (Jan – Jun 2026)

- **Headline Performance:** Generated **₹254.14M** in gross revenue across **3,445** unique orders and **15,317** units sold, with an Average Order Value (AOV) of **₹73.77K**.
- **Steady Monthly Run-Rate:** Monthly revenue remained consistent throughout H1 2026, averaging ~₹41.5M/month and peaking in **January (₹42.62M)** and **June (₹42.06M)**.
- **Product Concentration:** High-ticket devices drove the majority of revenue—**Laptops** and **Smartphones** combined accounted for over **50%** of total gross sales.
- **Sales Rep Leaderboard:** **Neha** led all sales representatives in total revenue generated (₹49.7M), followed by **Ravi** and **Pankaj**.
- **Fulfillment & Return Bottleneck:** Only **35.4%** (1,218) of orders were *Delivered*, while **32.9%** (1,133) remained *Pending* and **31.8%** (1,094) were *Cancelled* or *Returned*—highlighting a major operational opportunity to reduce pending backlogs and return rates.

---

## 🎛️ Interactive Filtering View

- **Left Slicer Panel:** Multi-select filters for Order Status, Sales Rep, Product, and City.
- **Bottom Timeline Bar:** Horizontal Order Month slicer (January – June + blank) connected to all PivotTables via Report Connections.

---

 ## 📂 Repository Structure

| File / Folder | Description |
|---|---|
| `Sales_Performance_Analytics_Dashboard.xlsx` | Main workbook with 4 tabs (Dashboard, Power_Query_Clean, Formula_Clean, Raw Data) |
| `README.md` | This file |

> **Pipeline flow:** Raw Data → Power_Query_Clean → Dashboard

> **Formula_Clean** is a parallel manual audit used to cross-check totals against the Power Query output.   

---

## 🚀 How to Use

1. Download `Sales_Performance_Analytics_Dashboard.xlsx`.
2. Open the file in **Microsoft Excel** (opens directly to the Dashboard tab).
3. Use any combination of the **Order Status**, **Sales Rep**, **Product**, **City**, or **Order Month** slicers to explore dynamic trends and KPIs.
4. Inspect the **Power_Query_Clean** (Data → Queries & Connections) and **Formula_Clean** tabs to review the underlying ETL steps and formulas.

