# Vrinda Store: Annual Sales Report 2022

![Vrinda Store sales dashboard](dashboard/hero.png)

A Power BI report on one year of Vrinda Store sales: where the revenue comes from, which customers bring it, and where it leaks.
Built for the store owner, and as a portfolio project for data analyst work.

## Data

> **Data:** a sample practice dataset, not real sales data. The figures are synthetic and do not describe a real store.

- `data/vrinda-store.xlsx`, one row per order line.
- 31,047 order lines, 4 Jan 2022 to 6 Dec 2022.
- 28,471 unique orders. 2,064 orders have more than one line, so the line count is not the order count.
- 31,205 units sold.
- The file's dates stop on 6 December, so December covers three days only and its monthly figure is not comparable to a full month.
- Fields used in the report: order ID, date, month, order status, sales channel, category, size, amount, ship state, customer gender, age and age group.

## Questions the report answers

1. Which month had the highest sales?
2. Which month had the highest number of orders?
3. Who purchased more, men or women?
4. What are the order statuses in 2022?
5. Which are the top 10 states by sales?
6. What is the relation between age and gender by number of orders?
7. Which channel contributes the most sales?

## Headline numbers

| Metric | Value |
| --- | --- |
| Revenue | 21,176,377 INR |
| Unique orders | 28,471 |
| Average order value | 744 INR |
| Delivered lines | 92.3% |
| Top channel | Amazon, 35.5% of revenue |

The numbers behind each one are in [insights.md](insights.md).

## Dashboard

![Vrinda Store dashboard](dashboard/vrinda-store-dashboard.png)

*The full report for 2022. The filters on the left cut the whole page by gender, channel, status and date.*

| Women | Amazon |
| --- | --- |
| ![Dashboard filtered to women](dashboard/vrinda-store-dashboard-women.png) | ![Dashboard filtered to Amazon](dashboard/vrinda-store-dashboard-amazon.png) |
| *Filtered to women customers, 64% of revenue.* | *Filtered to Amazon, the largest channel at 35.5%.* |

## Recommendations for 2023

**1. Fix returns at the product and size level, not the channel level.** 2,406 lines did not sell: 1,045 returned, 844 cancelled and 517 refunded, against 28,641 delivered. The rate is flat across channels: Amazon 8.1%, Flipkart 7.9%, Meesho 7.9%, Myntra 7.5%, Nalli 7.3%, Ajio 7.1%, Others 6.8%. Amazon holds the most non-delivered lines only because it holds the most orders, so moving volume between channels will not fix this. Start with size and fit: add a size chart and model measurements to the top categories, and pull the return reasons for the sizes that come back most. Two points back on the delivered rate is about 620 more lines sold a year.

**2. Put the 2023 budget where the money already is.** Women are 64.05% of revenue. Amazon, Myntra and Flipkart are 80.4% of it, 17.0M of 21.2M. Maharashtra, Karnataka and Uttar Pradesh alone are 7.7M. Keep the ad spend on those three channels and those three states, and treat Ajio, Nalli, Meesho and Others as tests until one of them earns a bigger share.

**3. Plan the September to November dip before August.** Revenue falls from 1.93M in March to 1.69M in September, 1.67M in October and 1.62M in November. Those three months sit below the 1.76M monthly average. December covers three days only, so leave it out of the comparison. Set the festive stock and discount calendar in advance, and ship the top categories to the top three states first.

## Tools

- Power BI Desktop: data model, DAX measures and report pages.
- Excel: source data.
