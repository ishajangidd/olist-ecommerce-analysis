# Tableau

![Tableau dashboard](./olist_ecommerce_dashboard.PNG)

A customer and category view of the marketplace. Where the Power BI report sizes revenue, this one looks at who is paying, what they are buying, and how delivery is shaping their reviews.

## Credit card carries the marketplace

Out of 5,765 orders covered here, **4,519 (78%) are paid by credit card**. Boleto trails far behind at 982, with voucher (151) and debit card (113) as rounding errors. The marketplace is heavily dependent on a single payment rail — a credit card outage or a card-network policy change would land directly on revenue.

## Faster delivery, better reviews — clearly

The shipping-vs-review chart is the most actionable insight on the dashboard:

| Review score | Avg shipping days |
|--------------|-------------------|
| 1 star       | 13.9 |
| 2 stars      | 11.0 |
| 3 stars      | 8.9 |
| 4 stars      | 8.0 |

Almost six days separate a one-star order from a four-star order. Review scores here aren't really about the product — they're about how long the box took. Logistics is the satisfaction lever to pull.

## Beauty, bedroom and watches lead the basket

Top-10 product categories by payment value are dominated by household and personal-purchase categories: **beleza_saude (R$209K)** and **cama_mesa_banho (R$199K)** lead, followed by **relogios_presentes (R$174K)**, **esporte_lazer (R$165K)** and **informatica (R$161K)**. Tools, auto and furniture lag well behind. Inventory and seller-acquisition focus should follow that ranking.

## São Paulo orders skew bigger than the average item

In São Paulo the average payment is **R$138.84** against an average item price of **R$111.41**. The gap is the basket effect — São Paulo buyers are bundling more than one item per order. Useful for cross-sell economics: the multi-item behaviour is already there, the levers are recommendations and shipping bundles.

## Weekday concentration shows up here too

The weekday-vs-weekend pie reads roughly 75/25 — same shape the Power BI report shows on payment value. Two independent dashboards converging on the same split is a good signal that the pattern is real.

## Files

- `olist_ecommerce_analysis.twbx` — packaged Tableau workbook
- `olist_ecommerce_dashboard.PNG` — static export of the dashboard
