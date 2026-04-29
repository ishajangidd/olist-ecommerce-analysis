# Olist E-commerce Analysis

End-to-end analysis of the [Olist Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — ~100K orders placed on the Olist marketplace between 2016 and 2018, with order, payment, review, customer, seller and product data.

Same data, three lenses: SQL pulls the numbers, Power BI sizes the revenue, Tableau reads the customer.

## What the data is saying

**The marketplace is a weekday business in one city.** ~78% of payment value lands Monday to Friday, and São Paulo is the only city that shows up at meaningful scale. Diversifying geography and lifting weekend demand are the two largest growth surfaces.

**Revenue is flat across the active months, not seasonal.** Eight months sit between R$0.99M and R$1.16M each. The visible drop from October onwards is the dataset ending, not a slowdown — every forecast off this data has to treat that as missing, not as decline.

**Logistics decides reviews.** One-star orders ship in ~14 days; four-star orders in ~8. That's a six-day gap on the same marketplace. Anything that compresses delivery time will move the review score directly — product quality is not the variable here.

**The marketplace runs on a single payment rail.** ~78% of orders are paid by credit card. Boleto, voucher and debit together don't reach a quarter of the volume. A credit-card outage is a revenue event.

**Beauty, bedroom and watches lead the basket.** beleza_saude, cama_mesa_banho, relogios_presentes, esporte_lazer and informatica are the top five categories by payment value. Inventory and seller acquisition should index to that order.

## Headline numbers

| Metric | Value |
|--------|-------|
| Total payments | R$8.76M |
| Orders | 56,361 |
| Cancellation rate | ~0.6% (360 orders) |
| Weekday share of revenue | 78% |
| Credit card share of orders | ~78% |
| Avg delivery — 1-star reviews | 13.9 days |
| Avg delivery — 4-star reviews | 8.0 days |

## What's inside

| Folder | Tool | What it covers |
|--------|------|----------------|
| [`sql/`](./sql) | MySQL | Twelve queries sizing the marketplace top to bottom |
| [`power bi/`](./power%20bi) | Power BI Desktop | Revenue, geography and operations view |
| [`tableau/`](./tableau) | Tableau Desktop | Payments, categories and customer-experience view |

Each folder has its own README with the full read.
