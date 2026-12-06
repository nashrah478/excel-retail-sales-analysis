[README.md](https://github.com/user-attachments/files/35936566/README.md)
# Retail Sales Analysis 2025 (Excel)

End-to-end data analytics project: cleaning a messy retail sales dataset and building an Excel dashboard that shows where revenue comes from and what is going wrong.

![Dashboard](Sales_Dashboard_2025.png)

## Business question
Where is the money coming from, what is going wrong (returns and cancellations), and what should the business focus on next quarter?

## Dataset
- 1,245 rows, 13 columns: order date, customer, city, category, product, quantity, unit price, discount, payment mode, order status, sales rep.
- The dataset is **synthetic** (generated for practice) and deliberately messy, to simulate real-world data problems.

## Data cleaning (what I fixed)
| Problem | Fix |
|---|---|
| 45 duplicate rows | Removed (Remove Duplicates, all columns) |
| 28 spellings of 7 cities (Kol, Calcutta, BLR, ...) | Standardised with Find & Replace |
| 18 spellings of 5 payment modes, mixed-case status values, trailing spaces | Standardised and trimmed |
| 106 order dates stored as text in mixed formats | Converted to real dates |
| Unit price stored as text ("Rs. 1,299", "₹499") | Cleaned and converted to numbers |
| Discount on two scales (10 vs 0.10), blanks | 89 values divided by 100, blanks set to 0 |
| Blank Customer ID / Sales Rep | Filled with "Unknown" / "Unassigned" |
| Invalid rows (blank or huge quantity, zero or negative price) | 26 rows flagged "bad" and excluded from revenue |

Every step is recorded in the **Clean Log** sheet.

## Analysis
- Revenue = Quantity x Unit Price x (1 - Discount), delivered orders only
- SUMIFS, COUNTIFS and AVERAGEIFS for the KPIs
- PivotTables for month, city, category, sales rep, customers and return rate

## Key findings
- Total revenue: **₹26.56 lakh** from 1,000 delivered orders (average order value ₹2,656)
- **Electronics** brings 40% of revenue; Beauty and Grocery together only 11%
- **October and November** bring 34% of annual revenue
- Top cities: Kolkata, Delhi, Mumbai (60% combined); Hyderabad is the weakest
- Return rate is 7.2% (cancellation 7.7%); **Home & Kitchen (9.2%)** and **Beauty (8.9%)** return the most
- UPI is the most used payment mode (47% of orders)

## Recommendations
1. Build inventory and run campaigns before October
2. Investigate Home & Kitchen and Beauty returns (quality, descriptions, packaging)
3. Increase marketing in Hyderabad and Pune
4. Cross-sell accessories to Electronics buyers

## Files
- `Sales_Dashboard_2025.xlsx`: full workbook (Dashboard, Insights, Answers, Pivots, Clean data, Clean Log, Raw data)
- `Sales_Dashboard_2025.png`: dashboard image
- `Messy_Sales_Data_2025.xlsx`: original raw dataset

## Tools
Microsoft Excel: Find & Replace, Text to Columns, Tables, SUMIFS / COUNTIFS, PivotTables, charts.

## Author
Nashrah, BSc student, aspiring data analyst. Connect with me on LinkedIn.
