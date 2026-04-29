# SQL

MySQL queries against the Olist e-commerce dataset.

## Files

### `olist_ecommerce_analytics.sql`

Twelve analytical queries on the `ecommerce` schema, run against an `orders` table (joined fields: order_id, payment_value, city, year, month, product_id, product_price, product_category, order_status, no_of_days) and a `reviews` table (review_score).

| # | Query | Output |
|---|-------|--------|
| 1 | Total business performance | Total orders and total revenue |
| 2 | Average order value | Revenue per order |
| 3 | Revenue by city | Revenue per city, sorted |
| 4 | Top 5 cities by orders | Highest-volume cities |
| 5 | Monthly revenue trend | Revenue per year-month |
| 6 | Top 5 products by sales | Best-selling product IDs |
| 7 | Sales by product category | Revenue per category |
| 8 | Top 5 categories by revenue | Most profitable categories |
| 9 | Order status distribution | Count per status |
| 10 | Delivery performance | Average delivery days |
| 11 | Customer satisfaction score | Average review score |
| 12 | Satisfaction segmentation | Good (>=4) vs Bad split |

## Run

```sql
mysql -u <user> -p ecommerce < olist_ecommerce_analytics.sql
```

The `order_id` column is referenced as `` `ï»¿order_id` `` because the source CSV had a UTF-8 BOM that survived import. Re-import with the BOM stripped to clean this up.
