# DAX measures

[Back to project overview](../README.md)

These examples show the calculation logic. The report file was unavailable to verify the original expressions or table name. Replace the illustrative `Transactions` table name with the model's actual name. The revenue example assumes `Sales Amount` already holds the revenue value for each row. If it is a pre-discount figure, use the verified row-level revenue field instead.

| Measure | Example DAX | Meaning |
| --- | --- | --- |
| Total Revenue | `SUM('Transactions'[Sales Amount])` | Revenue in the current filter context |
| Total Quantity Sold | `SUM('Transactions'[Quantity])` | Units sold |
| Number of Stores | `DISTINCTCOUNTNOBLANK('Transactions'[Store])` | Distinct stores with transaction rows in the current selection |
| Total Customers | `DISTINCTCOUNTNOBLANK('Transactions'[Customer ID])` | Distinct identified customers in the current selection |
| Payment Revenue Share | `DIVIDE([Total Revenue], CALCULATE([Total Revenue], REMOVEFILTERS('Transactions'[Payment Type])))` | Revenue for the current payment type divided by revenue across all payment types, keeping other filters such as store |

Use the same revenue measure with Product, Category, Date or Customer ID on the visual to calculate revenue for each group. Format Payment Revenue Share as a percentage.

## Copyable definitions

Add each expression as a separate measure in Power BI.

```dax
Total Revenue =
    SUM('Transactions'[Sales Amount])
```

```dax
Total Quantity Sold =
    SUM('Transactions'[Quantity])
```

```dax
Number of Stores =
    DISTINCTCOUNTNOBLANK('Transactions'[Store])
```

```dax
Total Customers =
    DISTINCTCOUNTNOBLANK('Transactions'[Customer ID])
```

```dax
Payment Revenue Share =
    DIVIDE([Total Revenue], CALCULATE([Total Revenue], REMOVEFILTERS('Transactions'[Payment Type])))
```
