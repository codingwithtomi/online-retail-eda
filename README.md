# Online Retail Transactions — Data Cleaning & EDA

Analysis of roughly 540,000 transactions from a UK-based online gift retailer between December 2010 and December 2011. Most customers are businesses buying wholesale rather than individual shoppers.

## Questions

- How clean is the data and what has to be corrected before it can be trusted?
- What sells and how does demand change through the year?
- Which countries and customers generate the revenue?
- Do the best selling products by quantity match the most frequently ordered ones?

## Data Cleaning

The raw data required several corrections, each documented in the notebook with its reasoning.

**Missing values.** 135,080 customer IDs were missing (24.93%) — too large a share to drop, since the transactions themselves are still valid revenue, so they were filled with 'Unknown'. Rows with a missing product description were removed.

**Duplicates.** 5,268 duplicate rows were found and removed.

**Cancelled orders.** Negative quantities turned out to belong to invoices prefixed with 'C', indicating cancellations rather than sales. They were removed so the analysis covers completed transactions only.

**Accounting adjustments.** Two rows had negative unit prices, both labelled 'Adjust Bad Debt'. These were internal adjustments rather than real transactions, so they were removed.

**Extreme outliers.** Two products showed quantities of 80,995 and 74,215 units, each from a single transaction. Keeping them would have placed these products at the top of the best-sellers list when only one customer bought them once. They were removed so the list reflects genuine repeat demand — though it is worth noting they could be legitimate wholesale orders.

**Type corrections.** `InvoiceDate` was stored as text and converted to datetime so date-based analysis was possible. `CustomerID` was stored as a float and converted to string, since it is an identifier rather than a number to calculate with.

## Key Findings

**The business depends almost entirely on the UK market.** The United Kingdom accounts for over £8.7 million in revenue, against £285,446 for the Netherlands in second place.

**Sales are strongly seasonal.** Revenue is lowest in February and April, rises from September, and peaks in November at over £1.5 million — a Christmas-driven pattern with clear implications for stock and marketing planning.

**Revenue concentrates in a small number of customers.** The top customer alone contributed over £280,000. That is a valuable base and also a concentration risk.

**Quantity and frequency tell different stories.** World War 2 Gliders Asstd Designs leads on total quantity at 54,951 units but does not appear in the top 10 most frequently ordered products — it sells occasionally in bulk. White Hanging Heart T-Light Holder is the most frequently ordered at 2,311 transactions, indicating steady consistent demand. These are different kinds of product and warrant different stock handling.

**Most transactions are small.** The median transaction is £9.92 and the mean £19.81, the difference driven by a small number of high-value bulk orders.

## Limitations

Nearly a quarter of transactions have no customer ID, which limits customer-level analysis. The dataset covers 2010–2011 only. The two extreme outliers removed could be legitimate wholesale orders, meaning some real transactions may have been excluded.

## Data

The Online Retail dataset is available from the UCI Machine Learning Repository:  
https://archive.ics.uci.edu/dataset/352/online+retail

The raw and cleaned files exceed GitHub's upload limit and are not included here. If you want to run the notebook yourself, put the downloaded file in `data/raw-data/` and name it `online-retail-raw.csv`.

## Files

- `notebook/` — cleaning and exploratory analysis
- `visualizations/` — charts exported from the analysis
- `report/` — written summary report

## Tools

Python (pandas, NumPy), matplotlib, seaborn

## Author

Dada Oluwatomisin Rinuola  
AnalystLab Africa Data Analytics Internship, Batch B
