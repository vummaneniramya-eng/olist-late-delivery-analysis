# Late Deliveries & Customer Ratings: Where to Fix First

**What I did:** Analyzed ~100k e-commerce orders (Olist, Brazil, 2016–2018) with SQL to find where deliveries run late and how much lateness hurts customer ratings.

**Bottom line:** [One sentence with your main recommendation, e.g. "Fixing X sellers in Y states would cut late orders by Z% and lift average rating by N stars."]

![Main chart](images/main_chart.png)

---

## The business question

Late deliveries cost a marketplace repeat customers and seller reputation. With limited operations budget, **which late deliveries should the business fix first?**

## Key findings

1. **[Finding 1 with a number]**: e.g. Late orders average X stars vs Y stars for on-time orders.
2. **[Finding 2 with a number]**: e.g. Z% of late orders come from N states / sellers.
3. **[Finding 3 with a number]**: e.g. Freight charges are X% of order value on routes that are also the latest.

## Recommendation

| Action | Expected impact | Effort |
|---|---|---|
| [e.g. Put the 20 worst sellers on a delivery-performance plan] | [e.g. ~X% fewer late orders] | Low |
| [e.g. Pad delivery estimates on the slowest routes] | [e.g. fewer "late vs promise" orders] | Low |
| [e.g. Add a second carrier in State Y] | [e.g. ...] | Medium |

**What I'd test next:** [e.g. an A/B test of more accurate delivery estimates on two routes]

---

## Data

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)
- **Size:** ~100k orders, 9 tables (orders, order items, reviews, customers, sellers, products, payments, geolocation, category names)
- **Late delivery** = delivered to customer after the estimated delivery date.

## Approach

1. Loaded the 9 CSV files into DuckDB
2. Cleaned data: removed canceled/undelivered orders, checked missing dates
3. Calculated late-delivery rate by state, seller and product category
4. Joined orders to reviews to measure rating impact of lateness
5. Sized the opportunity: how many late orders each fix would remove

**Tools:** SQL (DuckDB), Python/Excel for charts

## Files in this repo

```
├── README.md            ← you are here
├── sql/
│   ├── 01_data_checks.sql
│   ├── 02_late_delivery_rates.sql
│   └── 03_ratings_impact.sql
├── images/              ← charts used above
└── memo.pdf             ← 1-page recommendation memo
```

## Limitations

- Data is from 2016–2018 in Brazil, so absolute numbers won't carry over to other markets; the method will.
- The data doesn't show why an order was late (carrier, seller or weather), so causes are inferred from patterns.

---

**[Your name]**: Pricing & strategy analyst · [LinkedIn link]
