# UPI Payments Analysis

![TABLEAU](https://img.shields.io/badge/TABLEAU-E97627?style=for-the-badge&logoColor=white)

An interactive Tableau dashboard analyzing **20,000 UPI transactions** across India in 2024 — covering payment behavior, merchant trends, city-wise volume, and demographic insights.

---

## Business Problem

Digital payments via UPI have grown rapidly across India, but understanding *who* is paying, *how*, *where*, and *for what* remains critical for banks, merchants, and fintech companies. This project answers key questions:

- Which cities generate the highest transaction volumes?
- How do different age groups use UPI?
- Which payment methods (UPI ID, QR Code, Phone Number) are most popular per merchant?
- Which banks and merchants dominate UPI transactions?

---

## Dataset Overview

| Property | Details |
|----------|---------|
| **File** | `Dataset - UPI Transactions.xlsx` |
| **Total Records** | **20,000 transactions** |
| **Time Period** | January 2024 – December 2024 |
| **Total Columns** | **19 columns** |
| **Missing Values** | None |

---

## Report Pages

The Tableau workbook contains **4 pages/tabs**:

### 1. UPI Digital Payments Insights Dashboard (Main)
The main dashboard with **5 interactive filters** (Bank Name Received, Currency, Purpose, Device Type, Payment Mode) and 2 core charts.

![Dashboard](Screenshots/dashboard.png)

### 2. Map Visual
Geographic view of total transaction volume by city across India.

- Delhi — **5,036,739** transactions
- Mumbai — **5,052,565** transactions
- Hyderabad — **4,907,634** transactions
- Bangalore — **4,875,336** transactions

### 3. Number of Transactions by Age Group
Bar chart segmenting transaction count across **3 age groups**:
- Age Group 1 — **~3,000** transactions
- Age Group 2 — **~5,000** transactions
- Age Group 3 — **~12,000** transactions (highest)

### 4. Column Chart
Total transaction amount breakdown by **Payment Method x Merchant** across Amazon, Flipkart, IRCTC, Swiggy, and Zomato — each method averaging **~₹1.3M per merchant**.

---

## Key Insights

1. **Mumbai leads** in total transactions with **5,052,565**, closely followed by Delhi at **5,036,739**
2. **Older customers (Age Group 3)** account for the most transactions — nearly **4x more than Age Group 1**
3. All **3 payment methods** (UPI ID, QR Code, Phone Number) show consistent performance at **~₹1.3M per merchant**, indicating balanced adoption across channels
4. Transaction volume is **evenly distributed** across all **5 merchants** — no single platform dominates

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Tableau | Dashboard & Visualizations |
| Microsoft Excel | Data Source |

---

## How to Open

1. Install **Tableau Desktop** or **Tableau Public** (free) from [tableau.com](https://www.tableau.com/products/public)
2. Clone or download this repository
3. Open `Dashboard - UPI Digital Payment.twbx` in Tableau
4. The dataset is already embedded — no separate connection needed
5. Use the **5 filter dropdowns** at the top to explore the data interactively
