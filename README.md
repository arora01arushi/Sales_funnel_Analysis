# Sales Funnel Analysis

SQL analysis of the purchase funnel in an e-commerce shop: which step in the purchase process do people drop out of, what is the effectiveness of individual traffic channels, how long does it take a person to go from viewing to buying, and how much does an individual visit (and a paying customer) cost the business.

## Business questions

1. What proportion of people move from one funnel step to the next?
2. How do conversion rates differ by traffic source?
3. How long does a buyer take to go from first view to purchase?
4. How much revenue do visitors and customers generate?


## Dataset

The source file is `user_events.csv`, with one row per user event.

| Column | Description |
|---|---|
| `event_id` | Event identifier |
| `user_id` | User identifier |
| `event_type` | `page_view`, `add_to_cart`, `checkout_start`, `payment_info` or `purchase` |
| `event_date` | Date and time of the event |
| `product_id` | Product involved |
| `amount` | Purchase value |
| `traffic_source` | `organic`, `paid_ads`, `email` or `social` |

## Tools

SQL (DuckDB), using CTEs, conditional aggregation and date functions.

## Method

| Analysis | Approach |
|---|---|
| Funnel conversion | Count distinct users at each of the five stages |
| Traffic source | Compare views, carts and purchases by source |
| Time to conversion | Take each buyer's first view, cart and purchase times, then average the gaps |
| Revenue | Calculate revenue, order value and revenue per visitor |



Recommendations are in [INSIGHTS.md](INSIGHTS.md).

Analysis results are in [Analysis.md]

## How to run

1. Install DuckDB, or use a SQL client that connects to it.
2. Place `user_events.csv` in the project folder.
3. Load the data:

```sql
CREATE TABLE Sales_funnel AS
SELECT * FROM read_csv_auto('user_events.csv');
```

4. Run the queries in `sales_funnel_analysis.sql`.

## Project structure

```
Sales-Funnel-Analysis/
│
├── data/
│   └── user_events.csv
│
├── sql/
│   ├── sales_funnel_analysis.sql
│   └── Analysis.md
│
├── Business_Insights_and_Recommendations/
│   ├── Insights.md
│   └── Recommendations.md
│
└── README.md
```

## Limitations

- Stage counts check whether a user ever had an event, not whether the events happened in order.
- Times are averages, which a few very slow journeys can distort.
- The data analysed here has no advertising cost, so return on ad spend is not measured.
