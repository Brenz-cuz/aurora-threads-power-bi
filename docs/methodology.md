# Methodology

[Back to project overview](../README.md)

1. **Prepare transaction data in Power Query.** Review blanks and possible duplicates. Check the Date, Quantity, Sales Amount and Discount types, and review the consistency of customer IDs, store names, product categories and payment labels.
2. **Define the reporting metrics.** Aggregate transaction-level revenue and quantity. Count distinct customer IDs and stores within the selected scope. Check how the source records discounts before deriving revenue from sales amounts.
3. **Analyse performance.** Compare daily sales and revenue by category, product, target gender and payment type. Use the customer table to compare spending and units, and the store slicer to narrow the analysis to a selected location.

[View DAX measures](dax-measures.md).
