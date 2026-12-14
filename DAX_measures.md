# DAX Measures

Create a blank table called `_Measures` (Home > Enter data > name it `_Measures` > Load), then add each measure below with **New measure**. Keeping all measures in one table makes them easy to find.

## Portfolio KPIs

```DAX
Total Clients = COUNTROWS ( fact_clients )
```

```DAX
Total Lending = SUM ( fact_clients[total_lending] )
```

```DAX
Total Deposits = SUM ( fact_clients[total_deposits] )
```

```DAX
Bank Loans = SUM ( fact_clients[bank_loans] )
```

```DAX
Lending to Deposit Ratio = DIVIDE ( [Total Lending], [Total Deposits] )
```

```DAX
Average Income = AVERAGE ( fact_clients[estimated_income] )
```

```DAX
Median Debt to Income = MEDIAN ( fact_clients[debt_to_income] )
```

```DAX
Average Risk Weighting = AVERAGE ( fact_clients[risk_weighting] )
```

## Risk measures

```DAX
High Risk Clients =
CALCULATE ( [Total Clients], fact_clients[high_risk_flag] = 1 )
```

```DAX
High Risk % = DIVIDE ( [High Risk Clients], [Total Clients] )
```

```DAX
Stretched Clients =
CALCULATE ( [Total Clients], fact_clients[stretched_flag] = 1 )
```

```DAX
Stretched % = DIVIDE ( [Stretched Clients], [Total Clients] )
```

```DAX
-- Stretched borrowers that the bank's risk weighting does NOT flag
Hidden Risk Clients =
CALCULATE (
    [Total Clients],
    fact_clients[stretched_flag] = 1,
    fact_clients[high_risk_flag] = 0
)
```

```DAX
Watch List Clients =
CALCULATE ( [Total Clients], fact_clients[risk_segment] = "Watch list" )
```

```DAX
-- Share of bank loans held by stretched clients (respects slicers)
Stretched Loan Share =
DIVIDE (
    CALCULATE ( [Bank Loans], fact_clients[stretched_flag] = 1 ),
    [Bank Loans]
)
```

```DAX
-- Share of total lending in the current selection, e.g. per segment in a bar chart
Lending Share =
DIVIDE ( [Total Lending], CALCULATE ( [Total Lending], ALLSELECTED ( fact_clients ) ) )
```

## Formatting

| Measure | Format |
|---|---|
| Total Lending, Total Deposits, Bank Loans | Currency, display units: Billions, 2 decimals |
| Average Income | Currency, display units: Thousands |
| Lending to Deposit Ratio, Median Debt to Income | Decimal, 2 places |
| High Risk %, Stretched %, Stretched Loan Share, Lending Share | Percentage, 0 decimals |
| Clients measures | Whole number |
