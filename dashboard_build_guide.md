# Power BI Dashboard: Build Guide

This guide builds the dashboard from the files in `powerbi/data/`. It takes about an hour in Power BI Desktop. `dashboard_preview.png` shows the target layout.

## 1. Load the data

1. Open Power BI Desktop > **Get data > Text/CSV**.
2. Load all six files from `powerbi/data/`:
   - `fact_clients.csv` (one row per client: 3,000 rows)
   - `dim_relationship.csv`, `dim_gender.csv`, `dim_advisor.csv`
   - `dim_income_band.csv`, `dim_risk_segment.csv`
3. In **Power Query**, check the types in `fact_clients`:
   - `joined_date` = Date
   - money columns, `debt_to_income`, `tenure_years` = Decimal number
   - `risk_weighting`, the flags and the ids = Whole number
4. Click **Close & Apply**.

## 2. Build the model (Model view)

Create these relationships. Each one is **one-to-many**, from the dimension (1) to the fact table (*), with single-direction filtering:

| From (one side) | To (many side) |
|---|---|
| `dim_relationship[relationship_id]` | `fact_clients[relationship_id]` |
| `dim_gender[gender_id]` | `fact_clients[gender_id]` |
| `dim_advisor[advisor_id]` | `fact_clients[advisor_id]` |
| `dim_income_band[income_band]` | `fact_clients[income_band]` |
| `dim_risk_segment[risk_segment]` | `fact_clients[risk_segment]` |

Then set the sort orders so charts show bands in the right order:
- Select `dim_income_band[income_band]` > **Column tools > Sort by column > sort_order**
- Select `dim_risk_segment[risk_segment]` > **Sort by column > sort_order**

Always use the dimension columns (not the fact columns) on chart axes and slicers.

## 3. Add the measures

Follow `DAX_measures.md`.

## 4. Page 1: Risk Overview

Canvas: 1280 × 720. Use one accent colour for "risk" (red) and one for "affordability" (blue).

| Area | Visual | Fields |
|---|---|---|
| Top row | 6 **Card** visuals | Total Clients, Total Lending, Total Deposits, Lending to Deposit Ratio, High Risk %, Stretched % |
| Left | **Clustered column chart**: "Two risks by income band" | X-axis: `dim_income_band[income_band]`; Y-axis: High Risk %, Stretched % |
| Right | **Bar chart**: "Clients by risk segment" | Y-axis: `dim_risk_segment[risk_segment]`; X-axis: Total Clients; tooltip: Lending Share |
| Bottom left | **Matrix**: "Risk weighting by income band" | Rows: `dim_income_band[income_band]`; Columns: `fact_clients[risk_category]`; Values: Total Clients (show as % of row total) |
| Bottom right | **Clustered bar**: "Lending vs deposits by relationship" | Y-axis: `dim_relationship[relationship]`; X-axis: Total Lending, Total Deposits |
| Right edge | **Slicers** | `dim_relationship[relationship]`, `dim_gender[gender]`, `fact_clients[loyalty_tier]`, `fact_clients[nationality]` |

## 5. Page 2: Segment Drill-down (optional)

- **Table** of watch-list clients: client_id, income, debt_to_income, risk_weighting, bank_loans, with a page filter `risk_segment = "Watch list"`.
- **Scatter chart**: X = `estimated_income`, Y = `debt_to_income`, legend = `risk_segment`, details = `client_key`.
- **Card**: Hidden Risk Clients, Stretched Loan Share.
- **Bar chart**: Total Lending by `dim_advisor[advisor]` (top 10, filtered by Top N).

## 6. Finish

1. Add a title text box: "Banking Risk Analytics".
2. Turn on **Edit interactions** so slicers filter every visual.
3. Save as `powerbi/banking_risk_dashboard.pbix`.
4. Take a screenshot of page 1 and save it as `images/dashboard.png`, then use it in the README in place of the preview.

## Check your numbers

With no slicers applied, your cards should show:

| Measure | Expected value |
|---|---|
| Total Clients | 3,000 |
| Total Lending | $4.38B |
| Total Deposits | $3.77B |
| Lending to Deposit Ratio | 1.16 |
| High Risk % | 16% |
| Stretched % | 33% |
| Hidden Risk Clients | 875 |
| Watch List Clients | 114 |
