# Aurora Threads Boutique | Power BI Sales Dashboard

I built a Power BI dashboard to help Aurora Threads Boutique track sales across three stores and see which products, categories and customers contribute most to revenue. Store slicers let users explore performance for Store A, Store B and Store C.

![Aurora Threads Boutique Power BI dashboard showing sales KPIs, product rankings, daily revenue and customer purchases](aurora-threads-dashboard.webp)

## Sales overview

| Metric | Dashboard result |
| --- | ---: |
| Total revenue | $288K |
| Units sold | 771 |
| Stores | 3 |
| Customers | 31 |

## What I did

- Reviewed transaction records for missing values and potential duplicates. In Power Query, I checked date and numeric types and reviewed store, product, category, payment and customer labels for consistency.
- Used Power BI data modelling and DAX to report revenue, units sold, store count and customer count.
- Built visuals for product rankings, daily revenue, revenue by product target gender and payment method, and customer-level revenue and quantity. Added store slicers so the same metrics could be reviewed by location.

## Key findings

| Finding | Business use |
| --- | --- |
| Accessories led with approximately $148K in revenue, followed by clothing ($71K) and footwear ($70K). | Prioritise availability for leading accessories and test bundles with clothing or footwear. |
| Handbags ($24K) and necklaces ($22K) were the highest-revenue products shown. | Track stock availability and assess margins before expanding inventory. |
| Unisex products accounted for 41.9% of revenue, the largest share by product target gender. | Review the unisex assortment and test merchandising changes. |
| Cash (30.56%) and online payments (30.10%) together accounted for 60.66% of revenue. | Compare payment mix by store and use transaction counts to assess how frequently each method is used. |
| Daily revenue ranged from roughly $2K to $24K in the view shown. | Compare peak days with store activity and promotional records to investigate what drove the variation. |

Dollar values are rounded as displayed on the dashboard. Payment shares are based on revenue. The customer table compares spending and units purchased. Measuring purchase frequency would require counting purchases by customer.

## Data and tools

**Tools** — Power BI Desktop, Power Query and DAX.

**Data** — Retail transaction records with date, store, product, category, product target gender, quantity, sales amount, customer ID, discount and payment type.

[View the Power BI fields screenshot](power-bi-fields.webp).

This repository contains the case study and dashboard screenshots. The interactive Power BI report (.pbix) and source dataset are unavailable in this repository.
