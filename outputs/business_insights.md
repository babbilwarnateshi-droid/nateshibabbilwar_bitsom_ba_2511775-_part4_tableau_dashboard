# Business Insights — Executive Retail Dashboard

---

## Part A — Calculated Field Explanations

| Field | Formula (exact) | What it does & why it matters |
|---|---|---|
| **Profit Margin** | `SUM([profit]) / SUM([sales])` | Profit as a share of sales. The single best "quality of revenue" metric — high sales with low margin is a warning, not a win. Aggregate-level division (SUM/SUM) keeps it correct at any grouping. |
| **Cost** | `SUM([sales]) - SUM([profit])` | The cost embedded in each sale. Lets leadership see absolute cost burden, not just margin %. |
| **Average Order Value** | `SUM([sales]) / COUNTD([order_id])` | Revenue per distinct order. `COUNTD` on `order_id` prevents line-item double counting. Tracks basket size and pricing power. |
| **Return Rate** | `SUM([return_flag]) / COUNTD([order_id])` | Returned orders ÷ distinct orders. Quantifies post-sale risk — returns destroy margin and signal product/expectation gaps. |
| **Shipping Delay Bucket** | `IF [delivery_days] <= 2 "Fast (0-2)" ELSEIF <= 5 "Normal (3-5)" ELSE "Delayed (6+)"` | Turns a continuous delivery-day count into 3 operationally meaningful service tiers, so leaders can see service mix at a glance. |
| **Discount Bucket** | `IF [discount] <= 0.05 "0-5%" … ELSE "30%+"` | Bins discount depth into 5 bands so the discount→profit relationship can be read as a clean staircase instead of a noisy cloud. |

---

## Part B — Eight Business Insights

Each insight follows: **Observation → Data evidence → Business interpretation → Recommended action / follow-up.**

### Insight 1 — Sales trend *(area: Sales trend)*
- **Observation:** Sales move along a month-by-month trend rather than a flat line.
- **Data evidence:** The line charts (`Sheet 1`, `Sheet 8`) plot `SUM(Sales)` across `MONTH(Order Date)`; the slope and the peak/trough months are read directly off the line.
- **Interpretation:** Revenue is seasonal, so a single "average month" hides the real planning picture. Peaks indicate demand windows; troughs indicate where the calendar, not the market, is the constraint.
- **Action / follow-up:** Align inventory and campaign spend to the peak months; investigate whether trough months are structural (demand) or self-inflicted (stock-outs, fewer promotions). *Follow-up: overlay last-year-same-month to separate seasonality from growth.*

### Insight 2 — Regional / state performance *(area: Regional performance)*
- **Observation:** Profit is **geographically uneven** across Indian states; some states are clearly profitable while others sit at the loss end of the colour scale.
- **Data evidence:** The filled map (`Sheet 2`) encodes each state's `SUM(Profit)` as colour. Diverging colour is the evidence — darker/negative-end states are dragging the total.
- **Interpretation:** A few states subsidise others. National totals look healthier than the underlying geography.
- **Action / follow-up:** Triage the loss-coloured states first — are they a pricing, logistics-cost, or discount problem? *Follow-up: split each weak state's profit into discount give-away vs shipping cost.*

### Insight 3 — Category / sub-category profitability *(area: Category profitability)*
- **Observation:** The **biggest-selling sub-categories are not the highest-margin** ones.
- **Data evidence:** The treemaps (`Sheet 3`, `Sheet 9`) size tiles by `SUM(Sales)` but colour them by `Profit Margin`. Large tiles in a low-margin colour are the tell.
- **Interpretation:** Revenue concentration and margin concentration diverge — some headline products are volume traps that contribute little profit.
- **Action / follow-up:** Protect and promote the small-but-high-margin tiles; review pricing/cost on the large-but-pale tiles. *Follow-up: is the low margin from discounting or from genuine cost-of-goods?*

### Insight 4 — Customer segment behaviour *(area: Customer segment)*
- **Observation:** The three segments — **Consumer, Corporate, Home Office** — differ in both revenue *and* the profit attached to that revenue.
- **Data evidence:** Segment bars (`Sheet 4`, `Sheet 10`) length-encode `SUM(Sales)` and colour-encode `SUM(Profit)`. A long bar in a weak profit colour = high-revenue / low-profit segment.
- **Interpretation:** The segment that brings the most revenue may not be the most valuable. Servicing cost and discount behaviour differ by segment.
- **Action / follow-up:** Reallocate sales/marketing effort toward the highest-*profit* segment, not just the highest-*revenue* one. *Follow-up: cross `Average Order Value` and `Return Rate` by segment to find the most efficient buyers.*

### Insight 5 — Discount impact *(area: Discount impact)*
- **Observation:** Deeper discounts are associated with **weaker profit** — discounting is buying revenue at a margin cost.
- **Data evidence:** Two views built specifically to expose this: the scatter (`Sheet 6`, `SUM(Discount)` vs `AVG(Profit)`, sized by sales) and the discount-bucket bar (`Sheet 11`, `Profit Margin` across the `0-5% … 30%+` bands). A margin staircase that steps *down* as discount deepens is the evidence.
- **Interpretation:** Beyond a threshold, discounting destroys more margin than the incremental volume creates.
- **Action / follow-up:** Cap discretionary discounting at the band where margin is still positive; require sign-off above it. *Follow-up: find the exact bucket where `Profit Margin` turns negative and make that the policy ceiling.*

### Insight 6 — Shipping / delivery performance *(area: Shipping/delivery)*
- **Observation:** Slower shipping tiers are associated with **lower profit**, and ship modes differ in average delivery time.
- **Data evidence:** `Sheet 5` shows `AVG(Profit)` across the `Fast / Normal / Delayed` delay buckets; `Sheet 12` shows `AVG(Delivery Days)` by ship mode, coloured by `AVG(Profit)`. The "Delayed (6+)" bucket's profit position is the key read.
- **Interpretation:** Delivery delay is not just a service-quality issue — it tracks with weaker economics (likely higher logistics cost and more returns).
- **Action / follow-up:** Identify which ship modes/lanes fall into "Delayed (6+)" and fix the slowest. *Follow-up: test whether delayed orders also have higher `Return Rate`.*

### Insight 7 — Return patterns *(area: Return pattern)*
- **Observation:** Returns are **not uniform** — they cluster in specific Category × Segment combinations.
- **Data evidence:** The return heatmap (`Sheet 13` / `Sheet 7`) colours each Category×Segment cell by `Return Rate`. Hot cells are the concentration points.
- **Interpretation:** A small number of category-segment pairings carry disproportionate post-sale risk and silently erode the margin earned on the front end.
- **Action / follow-up:** Investigate the hottest cell first (product quality, sizing/spec mismatch, or expectation gap). *Follow-up: quantify margin lost to returns per hot cell to prioritise.*

### Insight 8 — Business risk & opportunity *(area: Risk / opportunity)*
- **Observation:** The dashboard surfaces two clear levers: **loss-making states/sub-categories (risk)** and **high-margin-but-under-scaled tiles/segments (opportunity).**
- **Data evidence:** Cross-reading the map (`Sheet 2`), treemap (`Sheet 3/9`) and segment bars (`Sheet 4/10`): the same total profit is the sum of strong contributors and active detractors.
- **Interpretation:** Margin can be improved without growing sales at all — simply by fixing the detractors and scaling the quiet winners.
- **Action / follow-up:** Build a one-page "fix list" (worst states + worst sub-categories + worst return cells) and a "scale list" (best-margin tiles/segments). *Follow-up: model the profit impact of closing the gap on the bottom 3 detractors.*

---