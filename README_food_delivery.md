# Food Delivery Analysis: Data Cleaning, SQL and Power BI

An end-to-end analysis of about 48,000 food delivery orders (Jan 2025 to 1 Dec 2026) across 300 restaurants and 6,000 customers. The raw data was deliberately messy, so most of the work here is **finding, fixing and documenting data quality problems** before analysing it.



![Dashboard overview](images/overview.png)

## Dataset
This is a **synthetic practice dataset** with data quality problems introduced on purpose. It is not real company data.

| Table | Raw rows | Clean rows | Description |
|---|---|---|---|
| `restaurants` | 300 | 300 | City, area, cuisine, average rating, commission % |
| `customers` | 6,040 | 6,000 | City, age, gender, signup date, Gold member flag |
| `orders` | 48,370 | 48,250 | Order time, amount, discount, distance, delivery time, payment mode, status, rating |

## Tools
Python (pandas) for profiling and cleaning, PostgreSQL for storage and analysis, Power BI (DAX) for the dashboard.

## Data Cleaning
I profiled the data first (`01_profile.py`), listed every problem, and only then wrote the cleaning script (`02_clean.py`). Raw files were never overwritten.

| Problem | Where | Rows affected | What I did |
|---|---|---|---|
| Exact duplicate rows | `orders` | 120 | Removed (kept first) |
| Duplicate customers | `customers` | 40 | Removed. 3 of them only showed up as duplicates after the date formats were unified |
| Mixed date formats (`YYYY-MM-DD` and `DD/MM/YYYY`) | `customers.signup_date` | 400 | Converted to one date format |
| Spelling, case and spacing variants (`upi`, `Upi`, `COD `) | `orders.payment_mode` | 301 | Standardised to one spelling |
| Case variants (`delivered`, `DELIVERED`) | `orders.order_status` | 201 | Standardised |
| Case and spacing variants of city names | `customers.city` | 302 | Standardised |
| Lower-case cuisine names | `restaurants.cuisine` | 6 | Standardised |
| Impossible order amounts (negative, zero, 250,000) | `orders.order_amount` | 40 | Flagged, excluded from analysis |
| Impossible delivery times (zero, negative, over 240 min) | `orders.delivery_time_min` | 64 | Flagged, excluded from delivery-time averages |
| Impossible ages (0, 150, 999) | `customers.age` | 12 | Flagged |
| Negative commission | `restaurants.commission_pct` | 5 | Flagged |
| Orders whose customer does not exist (`C99999`) | `orders.customer_id` | 150 after dedupe | Kept and flagged. Their revenue is real, but they cannot be assigned to a city or member type |

### Decisions and why
- **Missing values were not removed or filled.** 14.9% of orders (7,212) have no rating because the customer simply did not rate. Dropping those rows would delete about 7,600 real orders and distort revenue. Averages ignore blanks on their own. The same applies to 500 missing delivery times, 152 ages, 80 genders and 15 restaurant ratings.
- **Impossible values were flagged, not deleted.** The source values stay visible in the clean files. A view (`orders_valid`) removes impossible amounts for analysis, and the dashboard measure ignores delivery times outside 1 to 240 minutes.
- **Duplicates were removed after standardising text and dates**, because a duplicate with a different date format would otherwise survive.
- **`order_amount` is the amount before discount.** Net revenue is `order_amount × (1 − discount_pct / 100)`, counted for Delivered orders only.

## SQL
`sql/food_delivery_analysis.sql` holds 25 queries: validation checks, KPIs, city and cuisine breakdowns, delivery time vs distance, Gold vs regular customers, hourly and monthly patterns, and window-function queries (`RANK` for top restaurants per city, `LAG` for month-on-month growth).

```sql
-- Net revenue by customer city (Delivered orders only)
SELECT c.city,
       ROUND(SUM(o.net_amount) / 1e5, 2) AS revenue_lakh
FROM orders_valid o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_status = 'Delivered'
GROUP BY c.city
ORDER BY revenue_lakh DESC;
```

## Dashboard
**Delivery Overview:** revenue, orders, average order value, cancel rate, refund rate, delivery time and rating cards, monthly revenue 2025 vs 2026, revenue by city and cuisine, payment mix.

**Delivery & Customers:** delivery time by distance, order value for Gold vs regular members, cancel rate by cuisine, orders by hour.

![Delivery and customers](images/delivery_customers.png)

## Key Findings
| Metric | Value |
|---|---|
| Net revenue (Delivered) | about ₹395 lakh |
| Valid orders | 48,210 |
| Average order value | ₹911 |
| Cancel rate / refund rate | 7.06% / 2.98% |
| Average delivery time | 36 minutes |
| Average rating (rated orders only) | 3.90 |

- **Delivery time grows with distance:** about 24 min under 3 km against 63 min beyond 10 km.
- **Surat is the largest city** by customer location, at about ₹101 lakh, followed by Ahmedabad (~₹80 lakh) and Mumbai (~₹79 lakh).
- **October to November is the busiest period** at roughly ₹21 to 22 lakh a month, about a third above a typical month (₹14 to 17 lakh).
- **Several things made no real difference:** Gold and regular customers spend almost the same per order (₹909 vs ₹912), ratings stay near 3.9 whatever the delivery time, and cancel rates are similar across cuisines (6.8% to 7.3%).
- **Orders are spread evenly from 8 AM to 10 PM** (about 3,100 to 3,300 per hour), with no clear lunch or dinner peak.

## Limitations
- Synthetic data, so patterns like the flat hourly demand should not be read as real-world behaviour.
- Dec 2026 contains one day of data and is excluded from the monthly trend chart.
- 150 orders have no customer record and appear as (Blank) in city and member charts.

## Files
```
├── README.md
├── 01_profile.py
├── 02_clean.py
├── sql/
│   └── food_delivery_analysis.sql
├── images/
│   ├── overview.png
│   └── delivery_customers.png
└── powerbi/
    └── FOOD_DASH.pbix
```
Raw CSV files are not included. Run the scripts on your own copy.

## Contact
[Hardik Makavana] | [[LinkedIn URL](https://www.linkedin.com/in/hardik-makavana-7329b2330/?lipi=urn%3Ali%3Apage%3Ad_flagship3_feed%3Bj8PMU4mIQeG%2FaSVJpPlZqQ%3D%3D)] | [hardikmakvana7874@gmial.com]
