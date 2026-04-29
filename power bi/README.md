# Power BI

![Power BI dashboard](./olist_ecommerce_dashboard.pbix.png)

A revenue and operations view of the marketplace. The story it tells:

## The marketplace runs on weekdays

Of R$8.76M in payments across 56,361 orders, **R$6.79M (78%) lands on weekdays** and only R$1.97M on weekends. Buying behaviour here looks workday-driven, not leisure-driven — anyone planning campaigns or send times should weight the working week.

## Revenue is steady through the active months, then cuts off

Eight months sit tightly between R$0.99M and R$1.16M — there is no real seasonal swing inside the active window. The line then collapses to near-zero from October through December. That isn't a sales cliff; the dataset simply ends mid-period. Any forecast off this data has to treat the last quarter as missing, not as a downturn.

## São Paulo is the marketplace

In the city-level view, São Paulo is the only city that registers meaningfully on the average payment and average price chart (R$0.25M payment + R$0.38M price stacked). The country-wide breakdown is really a São Paulo story with a long tail — geographic diversification is a clear opportunity, or a clear risk depending on how you read it.

## Cancellations are small, but visibility is poor

360 cancelled orders against 56,361 placed is a clean ~0.6% — healthy. But only 577 read as "shipped" in this view, which is too low to be the real fulfilment number. That points to a status field that needs cleaning before it can be trusted as an operational KPI.

## Shipping time doesn't move with reviews here

Average shipping by review score is flat at ~12.1 days across all five star buckets in this chart. Either every category averages out at the same delivery time, or the measure is rolling up too coarsely to be useful. Worth pairing with the Tableau view, where the same comparison shows a sharp slope.

## Files

- `olist_ecommerce_analysis.pbix` — Power BI Desktop report
- `olist_ecommerce_dashboard.pbix.png` — static export of the dashboard
