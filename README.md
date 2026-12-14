# Banking Risk Analytics and BI Dashboard

![Project summary](banking_risk_summary.png)

## What this project does

A bank has raw records for 3,000 clients. This project turns them into a clear view of **risk** and **customer segments** that managers can act on.

I explored the data in Python (Pandas), created new risk indicators, grouped clients into risk segments, and prepared a Power BI dashboard.

## The data

- **3,000 bank clients** with 25 columns, plus 3 lookup tables (relationship type, gender, investment advisor)
- Details include age, nationality, occupation, income, loans, deposits, credit cards, loyalty tier and the bank's own **risk weighting** (1 to 5)
- The data is simulated (not real customers)

## What I did

1. **Loaded and joined** the client table with the three lookup tables
2. **Checked data quality.** There are no missing values, but 59 client IDs are shared by different people, so I added a new unique key
3. **Created new features:** income bands (Low / Mid / High), age groups, years as a customer, total deposits and total lending
4. **Built two risk indicators:**
   - **Risk category** from the bank's risk weighting (Low 1-2, Medium 3, High 4-5)
   - **Debt-to-income**: personal loans + card balance divided by income. A client is **"stretched"** if they owe 5 times their income or more
5. **Grouped clients into 4 risk segments** using both indicators
6. **Prepared Power BI files:** clean tables, DAX measures and a step-by-step dashboard guide

## What I found

**1. The bank's risk score measures size, not ability to pay.**
Risk weighting goes up with income and balances. Half of high-income clients (52%) are rated high-risk, compared with only 3% of low-income clients.

**2. The real affordability problem is at the bottom.**
Low-income clients owe about **6 times their income**, and 56% of them are stretched. The bank's risk score misses almost all of them.

**3. 875 stretched borrowers are invisible to the risk score.**
One in three clients owes at least 5 times their income, and most are rated low or medium risk. Stretched clients hold **49% of all bank loans**.

**4. Nothing else predicts risk.**
Age, gender, nationality, fee level, loyalty tier and relationship type make no difference to risk.

**5. Loyalty tiers don't reflect value.**
Platinum clients earn, borrow and deposit no more than Jade clients.

| Risk segment | Rule | Clients | Share of bank loans |
|---|---|---|---|
| Watch list | High risk weighting AND debt ≥ 5× income | 114 | 9% |
| Large exposure | High risk weighting only | 368 | 15% |
| Stretched borrower | Debt ≥ 5× income only | 875 | 40% |
| Standard | Neither | 1,643 | 36% |

## Recommendations

- Show debt-to-income on the dashboard next to the risk weighting
- Review the 114 watch-list clients first
- Rebuild loyalty tiers around balances and products held
- Keep an eye on funding: lending is 1.16 times deposits

## Power BI dashboard

![Dashboard design](images/dashboard_preview.png)

The `powerbi/` folder has everything needed to build the dashboard:

- `data/`: clean tables in a star schema (1 fact table + 5 dimension tables)
- `DAX_measures.md`: all the measures (Total Lending, High Risk %, Stretched %, Hidden Risk Clients and more)
- `dashboard_build_guide.md`: step-by-step build instructions, with the numbers to check against

## Project files

```text
banking_risk_analysis.ipynb     Python analysis (run this first)
data/                           raw CSV files
figures/                        charts from the notebook
powerbi/data/                   clean tables for Power BI
powerbi/DAX_measures.md         DAX measures
powerbi/dashboard_build_guide.md
images/dashboard_preview.png
```

## How to run it

1. `pip install pandas numpy scipy matplotlib`
2. Open `banking_risk_analysis.ipynb` and run all cells (this also creates the Power BI tables)
3. Open Power BI Desktop and follow `powerbi/dashboard_build_guide.md`

**Tools used:** Python, Pandas, Matplotlib, Power BI, DAX
