# SQL

Twelve queries that walk through the marketplace top to bottom: how big is the business, where does the money come from, and are customers happy.

## The questions, answered in order

| # | Question | What the query returns |
|---|----------|------------------------|
| 1 | How big is the business? | Total orders and total revenue |
| 2 | What does an average order look like? | Revenue per order |
| 3 | Where is the money coming from? | Revenue by city, sorted |
| 4 | Where is the demand coming from? | Top 5 cities by order volume |
| 5 | Is revenue seasonal? | Revenue by year and month |
| 6 | Which products carry sales? | Top 5 product IDs by sales value |
| 7 | Which categories carry revenue? | Sales by category |
| 8 | Which categories are most profitable? | Top 5 categories by revenue |
| 9 | Are we delivering reliably? | Order count by status |
| 10 | How fast do we ship? | Average delivery time in days |
| 11 | Are customers happy? | Average review score |
| 12 | What's the good/bad split? | Customers grouped by review >= 4 |

The first six questions size the marketplace. The next two narrow down to product mix. The last four switch to operations and customer experience — the pieces that decide whether the topline holds up next quarter.

## Schema notes

Queries run against an `ecommerce` database with two tables: `orders` (order, payment, location, product, status, delivery fields) and `reviews` (review_score). The `` `ï»¿order_id` `` quoting works around a UTF-8 BOM left over from the source CSV import.
