# Starter DAX Measures

Use these measures after loading your sales table as `Sales`.

## Base Measures

```DAX
Total Sales =
SUM(Sales[SalesAmount])
```

```DAX
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

```DAX
Total Quantity =
SUM(Sales[Quantity])
```

```DAX
Total Profit =
SUM(Sales[Profit])
```

## Performance Measures

```DAX
Avg Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

```DAX
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

```DAX
Sales YoY % =
VAR PrevYearSales =
    CALCULATE(
        [Total Sales],
        SAMEPERIODLASTYEAR('Date'[Date])
    )
RETURN
    DIVIDE([Total Sales] - PrevYearSales, PrevYearSales, 0)
```

## Optional Time Measures

```DAX
Sales MTD =
TOTALMTD([Total Sales], 'Date'[Date])
```

```DAX
Sales YTD =
TOTALYTD([Total Sales], 'Date'[Date])
```

## Notes

- Create a proper Date table and mark it as a date table in Power BI.
- Ensure relationships are set from `Sales[OrderDate]` to `'Date'[Date]`.
