# Olist E-commerce Analysis

End-to-end analysis of the Olist Brazilian e-commerce dataset across SQL, Power BI, and Tableau. Same data, three lenses — write the queries, then tell the story two different ways.

## What's inside

| Folder | Tool | What it covers |
|--------|------|----------------|
| [`sql/`](./sql) | MySQL | 12 analytical queries: revenue, AOV, top cities and categories, monthly trend, delivery time, review scores |
| [`power bi/`](./power%20bi) | Power BI Desktop | Dashboard with payment, delivery, day-type, city, and review-score views |
| [`tableau/`](./tableau) | Tableau Desktop | Dashboard with profit, customer, payment-type, top products, and delivery-vs-review views |
| [`excel/`](./excel) | Excel | Reserved — workbook(s) coming |

Each folder has its own README with the details.

## The dataset

The [Olist public dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) covers ~100K orders placed on the Olist marketplace in Brazil between 2016 and 2018, with order, payment, review, customer, seller, and product data.

## Highlights

- **Revenue:** R$8.76M across ~56K orders
- **Top market:** São Paulo dominates both volume and average order value
- **Delivery vs satisfaction:** average shipping time falls from ~14 days (1-star reviews) to ~8 days (5-star) — faster delivery tracks higher reviews
- **Payments:** credit card is the dominant method (~4.5K orders); boleto a distant second
- **Channel mix:** weekdays drive ~78% of payment value

## Quick start

- **SQL** — point a MySQL client at a database with `orders` and `reviews` tables, then run [`sql/olist_ecommerce_analytics.sql`](./sql/olist_ecommerce_analytics.sql).
- **Power BI** — open [`power bi/olist_ecommerce_analysis.pbix`](./power%20bi/olist_ecommerce_analysis.pbix) in Power BI Desktop.
- **Tableau** — open [`tableau/olist_ecommerce_analysis.twbx`](./tableau/olist_ecommerce_analysis.twbx) in Tableau Desktop or Tableau Reader.

## Repo layout

```
.
├── README.md
├── sql/
│   ├── README.md
│   └── olist_ecommerce_analytics.sql
├── power bi/
│   ├── README.md
│   ├── olist_ecommerce_analysis.pbix
│   └── olist_ecommerce_dashboard.pbix.png
├── tableau/
│   ├── README.md
│   ├── olist_ecommerce_analysis.twbx
│   └── olist_ecommerce_dashboard.PNG
└── excel/
    └── README.md
```
