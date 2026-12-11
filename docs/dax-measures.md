# DAX measures

[Back to project overview](../README.md)

These examples show the calculation logic. The report file was unavailable to verify the original expressions or table name. Replace the illustrative `Transactions` table name with the model's actual name. The revenue example assumes `Sales Amount` already holds the revenue value for each row. If it is a pre-discount figure, use the verified row-level revenue field instead.

| Measure | Example DAX | Meaning |
| --- | --- | --- |
| Total Revenue | `('AuroraData'[Quantity] * 'AuroraData'[Sales Amount]) * (1-'AuroraData'[Discount])` | Revenue in the current filter context |
| Total Quantity Sold | `SUM('AuroraData'[Quantity])` | Units sold |
| Number of Stores | `DISTINCTCOUNTNOBLANK('AuroraData'[Store])` | Distinct stores with transaction rows in the current selection |
| Total Customers | `DISTINCTCOUNTNOBLANK('AuroraData'[Customer ID])` | Distinct identified customers in the current selection |

## Copyable definitions

Add each expression as a separate measure in Power BI.

```dax
Total Revenue =
    SUM('AuroraData'[Sales Amount])
```

```dax
Total Quantity Sold =
    SUM('AuroraData'[Quantity])
```

```dax
Number of Stores =
    DISTINCTCOUNTNOBLANK('AuroraData'[Store])
```

```dax
Total Customers =
    DISTINCTCOUNTNOBLANK('AuroraData'[Customer ID])
```

```dax
Payment Revenue Share =
    DIVIDE([Total Revenue], CALCULATE([Total Revenue], REMOVEFILTERS('AuroraData'[Payment Type])))
```
