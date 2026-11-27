# FP&A Board Pack: Power BI

A 13-page monthly management reporting pack for a multi-segment manpower services company, built in Power BI from ERP (Microsoft D365 F&O) general-ledger exports. It covers budget vs actual, IFRS financial statements, cash flow, workforce, receivables and data-quality checks.

> **All data is synthetic.** The company ("Najd Workforce Co.") is fictional, and all customers, amounts and headcount figures are generated. The report logic, data model and DAX are real.

![Executive Summary](screenshots/01_executive_summary.png)

---

## What the report answers

| Page | Question it answers |
|---|---|
| **Executive Summary** | Are we ahead of or behind budget, and what moved net income? |
| **Sectors** | Which business line (B2B, B2C, Hourly) is driving contribution? |
| **Drivers** | Is the gross profit change due to volume, utilisation or margin per worker? |
| **P&L Details** | Full income statement vs budget, prior year, prior month or prior quarter |
| **SG&A Deep Dive** | Which cost lines are over budget, and which spend is unbudgeted or unmapped? |
| **Balance Sheet** | Statement of financial position with KPIs (current ratio, working capital, ROE) |
| **Cash Flow** | Indirect-method cash flow statement, reconciled to the balance sheet |
| **Equity** | Statement of changes in equity, reconciled to the balance sheet |
| **Workforce** | Headcount bridge (opening, hires, exits, closing) and utilisation by sector |
| **Receivables** | Ageing, DSO, provision (ECL) and legal cases |
| **Customers & Contracts** | Exposure by contract type, top customers and security cover |
| **Due Diligence** | Automated tie-out checks: P&L to ledger, sector allocation, balance sheet balances |
| **Accounts Review** | Ledger accounts with unusual movements this month (spikes, new activity) |

---

## Screenshots

| | |
|---|---|
| ![Sectors](screenshots/02_Sectors.png) | ![Drivers](screenshots/03_Drivers.png) |
| ![SG&A](screenshots/04_SGA_Deep_Dive.png) | ![Balance Sheet](screenshots/05_Balance_Sheet.png) |
| ![Cash Flow](screenshots/06_Cash_Flow.png) | ![Workforce](screenshots/07_Workforce.png) |
| ![Customers](screenshots/08_Customers_Contracts.png) | ![Due Diligence](screenshots/09_Due_Diligence.png) |

---

## How it's built

- **Source:** general-ledger trial balance by month, budget by sector and line, AR ageing, workforce and contract data (ERP and Excel exports)
- **Model:** star schema with a chart-of-accounts dimension that maps each ledger account to its P&L bucket, balance sheet line, cash flow group and sector
- **DAX:** time intelligence (YTD, prior year, prior month, prior quarter), a switchable comparison basis, variance and bridge measures, and SVG-based KPI cards
- **Controls:** the report checks itself. The balance sheet must balance, the cash flow must reconcile to closing cash, and the P&L must tie to the ledger, and the Due Diligence page shows Pass or Fail for each check.
- **Power Query:** cleaning and reshaping of raw ERP exports

## Files

| File | What it is |
|---|---|
| `FPA_Board_Pack.pbix` | The Power BI report. Open it with the free [Power BI Desktop](https://www.microsoft.com/power-bi/desktop). |
| `FPA_Board_Pack.pdf` | A static PDF export of all pages |
| `data/` | The synthetic CSV files the report reads |

To refresh the report after downloading: put the `data` folder at `C:\portfolio\fake_data\`, or change the source path under *Transform data → Data source settings*.

---

## Built by

**Yousif El Guaily**, FP&A analyst (FMVA). I build Power BI and Excel reporting for finance teams: budget vs actual, cash forecasting, AR and IFRS financial statements from ERP data.

Open to freelance projects. See my [GitHub profile](https://github.com/yousifelguaily) for contact details.
