# DAX measures

[Back to project overview](../README.md)



| Measure | CalDAX | Meaning |
| --- | --- | --- |
| Total Revenue | `('AuroraData'[Quantity] * 'AuroraData'[Sales Amount]) * (1-'AuroraData'[Discount])` | Revenue in the current filter context |
| Total Quantity Sold | `SUM('AuroraData'[Quantity])` | Units sold |
| Number of Stores | `DISTINCTCOUNTNOBLANK('AuroraData'[Store])` | Distinct stores with transaction rows in the current selection |
| Total Customers | `DISTINCTCOUNTNOBLANK('AuroraData'[Customer ID])` | Distinct identified customers in the current selection |

## Copyable definitions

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
