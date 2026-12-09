# 📱 PhonePe UPI Transactions Dashboard (Excel)

## Project Overview
An interactive Excel dashboard analyzing **5,02,887 UPI transactions (May 2026)**.
It shows how much money moved, which apps, banks and states drive volume,
when people transact, and how healthy the payment success rate is.

## Dashboard Preview
![Dashboard Preview](PhonePe%20UPI%20Dashboard.png)

## Objectives
- Track total transactions, amount and cashback at a glance
- Compare UPI apps, banks, states and transaction types
- Find peak transaction hours and days
- Monitor success rate and suspected fraud

## Key Metrics
| Metric | Value |
|---|---|
| Total Transactions | 5,02,887 |
| Total Amount | ₹44.25 Cr |
| Total Cashback | ₹34.63 L |
| Success Rate | 91.00% |
| Suspected Fraud Transactions | 17,089 (about 3.4%) |

## Key Insights
- **UPI apps:** PhonePe leads with about 50% of transactions, followed by Google Pay (21.3%) and Paytm (14.3%).
- **Transaction types:** P2M (merchant payments) has the highest value (₹10.88 Cr), ahead of P2P (₹8.77 Cr).
- **Top states:** Maharashtra, Karnataka and Delhi lead in transaction value.
- **Banks:** HDFC Bank and SBI handle the highest amounts.
- **Timing:** Transaction value builds through the day and peaks in the evening hours.
- **Reliability:** About 91% of transactions succeed; the rest are failed, pending or refunded.

## Dashboard Features
- 5 KPI cards
- Daily trend, donut, bar and column charts
- India map chart with state ranking
- Hour × day heatmap
- Slicers: City, Gender, Merchant Name, Merchant Category

## Dataset
- 502,887 rows × 24 columns, covering 1–31 May 2026
- Key columns: Transaction_ID, Transaction_Date, Day, Hour, UPI_App, State, City,
  Merchant_Name, Merchant_Category, Transaction_Type, Bank_Name, Amount_INR,
  Cashback_INR, Status, Failure_Reason, Risk_Score, Is_Suspected_Fraud
- `data/sample-upi-transactions.csv` contains the first 5,000 rows only.
- Data source: *add your source here (course dataset / practice data)*

## Project Workflow
1. Understand the raw data
2. Design the dashboard layout
3. Convert data into an Excel Table
4. Build PivotTables
5. Create KPI cards (Success Rate, Fraud count)
6. Add slicers
7. Build charts, including the combo chart
8. Format, add logos and finalize

## Tools & Skills Used
- Microsoft Excel
- Excel Tables and PivotTables / PivotCharts
- Slicers and Map Chart
- Conditional Formatting (heatmap)
- Dashboard Design

## How to Use
1. Download the full Excel file from the link above.
2. Open it in Microsoft Excel (2019 or later recommended for the map chart).
3. Use the slicers on the left to filter the dashboard.

## Author
Ananta Singh Baghel

LinkedIn: [www.linkedin.com/in/
ananta-singh-baghel-575821452
Vanity URL name
]
