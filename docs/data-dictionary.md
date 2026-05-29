# Data Dictionary (Sample)

| Column | Type | Description |
|---|---|---|
| OrderID | Text | Unique order identifier |
| OrderDate | Date | Date of order placement |
| Region | Text | Sales geography (North, South, East, West) |
| Category | Text | High-level product category |
| Product | Text | Product name |
| Quantity | Whole Number | Units sold |
| SalesAmount | Decimal Number | Revenue amount |
| Profit | Decimal Number | Profit amount |

## Recommended Extra Dimensions

- `Date` dimension
- `Region` dimension
- `Product` dimension
- `Category` dimension

For public repositories, use anonymized or synthetic records.
