# Instacart Retention, Reorder Habits & Customer Segments

**Business question:** Which Instacart customers are about to lapse, which products keep them coming back, and how should marketing treat each customer type differently?

**Data:** [Instacart Market Basket dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis): 3.4M orders and 32M order lines from 206K customers
**Tools:** SQL (DuckDB), Python (pandas, scikit-learn, statsmodels), Tableau Public
**Dashboard:** [Tableau Public link]

![Dashboard](project2_outputs/dashboard.png)

---

## Key findings

**1. A fast second order is the strongest early sign of a long-term customer.**
Of customers who placed their second order within 7 days, 68% went on to reach a 10th order. Among those who took 30+ days, only 32% did. By order 20 the gap widens to 42% vs. 8%, a 5.5x difference.

![Cohort retention](project2_outputs/cohort_retention.png)

**2. Lapse risk is concentrated in the first few orders, then falls quickly.**
Through order 3, 23% of orders are followed by a 30+ day gap. That drops to 11% by order 10 and 4% by order 20. Half of all orders come within 7 days of the previous one, with a clear weekly peak at day 7.

![Lapse by order number](project2_outputs/lapse_by_order_number.png)

**3. Weekly fresh loyalists drive the business; the largest segment is at risk.**
K-means clustering (k = 5) on order frequency, cadence, basket size, reorder rate and category mix:

| Segment | Share of customers | Share of items | Orders per 30 days | Gaps of 30+ days |
|---|---|---|---|---|
| Weekly Fresh Loyalists | 36% | **70%** | 3.6 | 7% |
| Occasional, At-Risk | **38%** | 15% | 1.9 | **37%** |
| Frozen Stock-Up | 12% | 7% | 2.4 | 25% |
| Snack & Drink Top-Ups | 11% | 5% | 2.5 | 25% |
| New Parents | 2% | 3% | 2.8 | 20% |

![Segment profiles](project2_outputs/segment_profiles.png)

**4. Dairy, produce and beverages are the habit categories.**
63% of items in repeat orders are reorders. Dairy & eggs (71%), beverages (70%) and produce (69%) lead, while pantry (37%) and personal care (35%) trail. The most-reordered products are organic milks and bananas, at about 90%.

![Reorder by department](project2_outputs/reorder_by_department.png)

**5. A lapse-risk model finds most upcoming lapses in a small slice of orders. A gradient-boosting model predicts whether a customer's next order will come 30+ days later, using only their history up to the current order (AUC 0.835). A simple logistic regression scores almost as well (AUC 0.830), so the more explainable model would be the one to deploy. The riskiest 10% of orders lapse at 38%, 3.9x the 9.7% average. Targeting the top 20% reaches 62% of all upcoming lapses.**


The logistic regression drivers (odds ratio per 1 SD):
- A customer's average gap so far raises lapse odds 1.8x.
- Each standard deviation further into their lifecycle cuts the odds by 57% (OR 0.43).
- Larger baskets and higher reorder shares are protective (OR 0.90 each).

![Lapse risk deciles](project2_outputs/lapse_risk_deciles.png)

---

## Recommendations

1. **Push for a second order within 7 days.** A day-5 nudge or a second-order credit for new customers targets the behavior most linked to long-term retention.
2. **Trigger win-back reminders from the risk model, not on a fixed schedule.** Contacting the top 20% of risk scores reaches 62% of lapses at a fraction of the volume of a full-list send.
3. **Lead "buy it again" reminders with habit products.** Use milk, bananas, eggs and beverages, timed to each customer's own cadence. These are the categories customers already reorder.
4. **Protect the Weekly Fresh Loyalists.** They are 36% of customers and 70% of volume, so produce and dairy availability and quality are retention issues, not just merchandising ones.

---

## Method

1. **Validation:** confirmed that only first orders lack a gap, that gaps cap at 30, and that no order lines are orphaned.
2. **Order timeline (SQL window functions):** `LEAD()` for the gap after each order, plus running sums as a stand-in for dates.
3. **Retention:** cadence distribution, lapse rate by order number, and cohort retention keyed on the speed of the second order.
4. **Reorder analysis:** reorder rates by department and product, excluding first orders.
5. **Segmentation:** an adapted RFM profile (frequency, cadence, basket size, reorder rate, category mix). Features were log-transformed and standardized, and k was chosen using the elbow method and silhouette score.
6. **Lapse model:** features use only the current order and earlier ones. Train/test split by customer (`GroupShuffleSplit`) to prevent leakage. Logistic regression explains the drivers; gradient boosting predicts.

---

## Limitations

- **No dates or prices.** Cohorts are defined by order behavior rather than signup month, and value is measured in orders and items rather than dollars. Dollar CLV models such as BG/NBD can't be fit, because every customer's history ends at an order.
- **30 means 30 or more.** The gap field is capped, so "lapse" means a gap of at least 30 days, not confirmed churn.
- **Sampling.** Instacart sampled customers with 4–100 orders, and recent joiners haven't had time to reach high order numbers. Read the cohort chart as relative differences between cohorts.
- **Correlation, not causation.** A fast second order predicts retention, but a promo that *causes* faster second orders needs an A/B test to confirm the effect.
- **Overlapping model features.** The current gap and the average gap are correlated, so read the strongest drivers rather than small odds ratios.

---

## Repo contents

- `instacart_retention_segments.ipynb`: full analysis
- `outputs/`: result tables (`cohort_retention.csv`, `gap_distribution.csv`, `lapse_by_order_number.csv`, `reorder_by_department.csv`, `top_reorder_products.csv`, `segment_profile.csv`, `user_segments.csv`, `lapse_risk_deciles.csv`, `lapse_drivers.csv`), charts and a dashboard screenshot
