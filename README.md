# FINSIGHT-ANALYTICS-DASHBOARD
A Power BI financial reporting solution for a Nigerian FMCG distributor. Built as a class case study in data modelling, DAX and financial reporting. Improved version.

## OVERVIEW
A Nigeria medium-sized fast-moving consumer goods (FMCG) company operating in 7 major cities: Lagos, Abuja, Port Harcourt, Ibadan, Kano, benin City, and Enugu with the name-FinSight Distribution & Consumer Products Ltd. Between 2024 and 2925, the company made over **52%** in revenue but gross margin kept reducing, which also caused losses before tax to get bigger. This brought up an important business question: **Why is strong revenue growth not turning into profits?**

Historically, FinSight relied on cumbersome, manual Excel workbooks prepared by branch accountants, leaving leadership without timely or granular visibility into why sales growth wasn't reaching the bottom line. Stepping into the role of a Senior Business Intelligence Analyst, I replaced their static reporting workflow with an automated, interactive Power BI Financial Reporting Solution. 

The report gives leadership a single source of truth which conatains an Executive Overview, a standardized Profit & Loss (P&L) Statement, Cost & Monthly Trend Breakdowns, and a Branch & Departmental Analysis—to pinpoint margin leaks and evaluate cost efficiency across the business. By combining these views, stakeholders can see how things are going from one period to the next, spot early signs of rising costs, and get specific about the tasks that are hurting the bottom line.

## Data Cleaning & Modeling Methodology
Before building any visuals, I audited and transformed the raw financial records (~4,500 rows) in Power Query to ensure data accuracy and prevent broken relationships:
### Data Preparation & Quality Checks (Power Query)
- **Header & Text Standardization:** Promoted the first rows to headers in DimDepartment and DimCostCentre, and applied Trim and Clean transformations across text columns to remove trailing spaces and hidden characters.

- **Data Type Formatting: Converted** TransactionDate from text to a proper Date format to support time-intelligence calculations.

- **Referential Integrity Handling:** Replaced 96 blank DepartmentID and 58 blank CostCentreID records with "Unassigned", adding matching "Unassigned" rows to their respective dimension tables so no financial totals were dropped during filtering.

- **Duplicate & Audit Verification:** Investigated eight repeated transaction references; confirmed each entry had a distinct date and amount, so all legitimate records were retained.
  
- **Schema Optimization:** Removed a redundant Chart of Accounts table and narrowed DimAccount down to the specific fields required for Profit & Loss reporting.Accounting.
  
- **Sign Logic:** Verified that every debit and credit flag aligned with its account's normal balance. Because raw amounts were stored as positive values, I handled all positive/negative sign logic dynamically inside DAX measures.

### Star Schema Architecture
After cleaning, I structured the model into a clean Star Schema for fast query performance:

- **Central Fact Table (FactFinancialTransactions)**: ~4,500 cleansed ledger transactions across FY2024 and FY2025.

- **Dimension Tables**: Connected via single-direction, one-to-many (1:*) relationships to slice data across Accounts (DimAccount), Departments (DimDepartment), Branches (DimBranch), and Cost Centres (DimCostCentre).

- **Dynamic Date Table**: Generated directly inside Power BI using DAX (CALENDARAUTO / CALENDAR) to power Year-over-Year (YoY) and Month-over-Month (MoM) variance calculations.

![Star Schema](Images/Starschema.png)

## Data Source
The analysis is based on FinSight’s internal financial dataset (provided as a multi-sheet Excel workbook containing ~4,500 general ledger transactions and 4 lookup tables covering FY2024–FY2025).[Download Here](Documents/Finsight_Financial_Analytics.xlsx)

| **Table** |	**Rows** |	**Role** |
|---|---| --- |
| FactFinancialTransactions |	4,500 |	Fact table with one row per ledger posting |
| DimAccount |	38 |	Chart of accounts and P&L layout |
| DimDepartment |	10 |	Corporate departments |
| DimBranch |	8	| Branch locations |
| DimCostCentre |	12 |	Functional cost pools |
| DimDate |	built in DAX |	Calendar table for time intelligence |

## Key DAX Measures & Business Logic
I built custom DAX measures to handle financial sign logic, dynamic P&L subtotals, and time-intelligence comparisons: Revenue, cost of sales, operating expenses, total expenses, gross, operating and net profit, three margins, prior-year and YoY versions of each, and a month-on-month revenue measure. The full list with DAX is available [Here](Documents/Measures.txt)

## Key Insights
- Growth Didn't Equal Profit: Revenue jumped 52.63% from ₦1.41bn to ₦2.15bn, but total expenses grew even faster at 68.09% (₦2.10bn to ₦3.54bn), causing net losses to nearly double from -₦691.10M to -₦1.38bn.

- Shrinking Product Margins: Direct cost of sales rose 61.92% (₦1.17bn to ₦1.90bn), squeezing gross margins down from 16.73% to 11.67% and leaving very little cushion to cover operating bills.

- Energy & Warehouse Overheads: Operating expenses jumped 78.01% (₦888.65M to ₦1.58bn), driven heavily by Central Warehouse operations (+₦0.56bn variance) and generator/diesel fuel costs, which nearly tripled from ₦0.18bn to ₦0.50bn.

- The Busiest Branches Lost the Most: The South West region generated 47.5% of total cumulative revenue (₦1.69bn of ₦3.56bn), led by Lagos Mainland (Ikeja) and Lagos Island (V.I.). However, heavy local overhead made these two branches the biggest net loss drivers in FY2025 (-₦0.51bn and -₦0.35bn).

- Year-End Spending Spikes: While December brought the highest monthly sales (₦0.25bn), unchecked year-end expenses hit ₦0.40bn, resulting in a single-month loss of -₦395M.

## Dashboard Visualization
To make the financial data easy for executives and department heads to explore, I designed a six-page interactive Power BI report with a consistent left-hand navigation panel and global slicers (Branch, Department, and Region).
### Overview
High-level executive summary displaying 8 KPI cards (Revenue, Gross Profit, Operating Profit, Net Profit, Costs, and Margins) with YoY comparisons, a Month-over-Month (MoM %) revenue growth line chart, and an interactive Decomposition Tree to drill down by Region, Branch, Account, and Department.

![Overview](Images/Overview.jpeg)
  
```
Overview dashboard summarizing the company's financial performance.
```
### Profit and Loss
Standardized financial statement matrix comparing FY2024 vs. FY2025 across Sales Revenue, Direct Costs, Operating Expenses (Administrative, Finance, Occupancy, Personnel, Selling & Distribution), and Net Profit.

![ProfitandLoss](Images/ProfitandLoss.jpeg)

```
Profit and loss statement with FY2024 and FY2025 comparisons.
```
### Cost
Deep dive into expense drivers featuring total expenses and YoY variance by Cost Centre, a Top 10 Cost Increase bar chart (highlighting Finished Goods COGS, Salaries, and Diesel), and monthly expense comparisons.

![Cost](Images/Cost.jpeg)

```
Expense and Cost breakdown.
```
### Monthly Revenue
Six synchronized trend charts tracking monthly performance across FY2024 and FY2025 for Revenue, Gross Profit, Net Profit, Gross Margin %, Operating Margin %, and Net Margin %

![Monthly Revenue](Images/MonthlyRevenue.jpeg)

```
Month-on-month revenue analysis.
```
### Department and Branch Breakdown
Operational efficiency view comparing Net Profit across all 8 regional branches, Total Expenses across 7 departments, and a detailed drill-down decomposition tree of branch-level spending

![Department and Branch](Images/Department.jpeg)

```
Branch and department performance analysis.
```
### Management Narration
Dedicated executive briefing tab translating the dashboard's numbers into plain-English insights and three actionable strategic recommendations for leadership.

![Management Narration](Images/Narration.jpeg)

```
Narration showing problem and recommendation
```

## Strategic Recommendation
- Restructure Pricing & Procurement: Audit product-level margins and renegotiate supplier and customs clearing costs (₦0.40bn in FY2025) to restore gross margins back toward the 16.73% baseline—generating ₦100M+ in incremental gross profit at current sales volume.

- Cut Diesel & Delivery Overheads: Transition high-load facilities (Central Warehouse and Lagos hubs) to hybrid solar/inverter power to curb the ₦0.50bn diesel bill, and optimize delivery routing to reduce energy and haulage costs by 20%–25% (₦150M–₦200M annual savings).

- Shift Branch KPIs to Profitability: Hold branch managers in high-volume hubs (Lagos Mainland and Lagos Island) accountable for contribution margins rather than raw sales volume, and enforce strict Q4 budget freezes to prevent December spending spikes.

Full Narration available [Here](Documents/narration.txt)

## Tools & Skills Demonstrated
- Power BI & Power Query: ETL data cleansing, Star Schema modeling, custom navigation, bookmarks, and interactive decomposition trees.
- DAX (Data Analysis Expressions): Time intelligence (YoY, MoM), dynamic P&L sign logic, and variance calculations.
- Financial & Business Analysis: P&L variance analysis, unit economics, cost-center auditing, and executive storytelling.

## How to open report
Want to interact with the Dashboard? [_click here_](Documents/Finsight.pbix)
No Power BI application? Not to worry, [_Explore here_](Documents/Finsight.pdf)

## Conclusion
Working on this project reinforced a critical lesson in business analytics: strong top-line growth can easily hide serious operational leaks if costs aren't tracked at a granular level. By moving FinSight away from static, manual spreadsheets into an automated Star Schema model in Power BI, the data clearly showed that the company didn't have a sales problem—it had a margin and overhead control problem.

This dashboard gives leadership the visibility they need to shift their focus from chasing raw revenue volume to protecting profit margins across every branch, warehouse, and department.

## Let's Connect!

If you have feedback on the data model, DAX measures, or dashboard layout, feel free to reach out via [Linkedin](https://www.linkedin.com/in/adelowooluwasegundavid/) or via [E-mail](mailto:balmcontentverse@gmail.com) or open an issue in this repository.
