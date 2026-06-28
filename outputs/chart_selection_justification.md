# Chart Selection Justification

> For each major chart actually present in `executive_dashboard.twbx`, this explains: the question it answers, why the chart type fits, the encodings (color / size / label / filter) it uses, the design principle applied, and the common mistake it avoids.

---

## 1. Sales Trend — Line Chart (`Sheet 1`, `Sheet 8`)
- **Question:** How are sales changing over time?
- **Why this chart:** A line chart is the canonical choice for a continuous measure over an ordered time axis — the eye reads slope as "growth/decline" instantly.
- **Encodings:** Position-Y = `SUM(Sales)`, Position-X = `MONTH(Order Date)`. `Sheet 1` is also the **source of the Month cross-filter action**.
- **Design principle applied:** *Use the most direct encoding (position over time) for trend.*
- **Mistake avoided:** Not a bar-per-month or a pie — those break the time continuity and hide the slope.

## 2. State Performance — Filled Map (`Sheet 2`)
- **Question:** Which states make or lose money?
- **Why this chart:** Geographic data deserves a map; a filled (choropleth) map lets leaders locate problem regions spatially in one glance.
- **Encodings:** Polygon = State (auto lat/long), **Color = `SUM(Profit)`**, label = State + Profit. **Source of the State cross-filter action.**
- **Design principle applied:** *Match the encoding to the data's nature* — geography → map; profit on a diverging colour scale so loss vs gain reads at a glance.
- **Mistake avoided:** A long state-by-state bar list, which buries the spatial pattern and forces scrolling.

## 3. Sub-Category Profitability — Treemap (`Sheet 3`, `Sheet 9`)
- **Question:** Which categories/sub-categories drive sales *and* margin?
- **Why this chart:** A treemap shows two things at once — relative **size** (revenue share) and **colour** (margin quality) — so the "big but low-margin" trap pops out.
- **Encodings:** Size = `SUM(Sales)`, **Color = `Profit Margin`**, label = sub-category + margin.
- **Design principle applied:** *Dual encoding to expose a relationship* (volume vs margin) the reader couldn't see from one axis alone.
- **Mistake avoided:** A single bar of sales, which would make a high-revenue / low-margin product look like a winner.

## 4. Sales by Customer Segment — Bar Chart (`Sheet 4`, `Sheet 10`)
- **Question:** Which customer segment performs best?
- **Why this chart:** Bars are the most accurate way to compare a measure across a few discrete categories (3 segments) — length is read precisely.
- **Encodings:** Bar length = `SUM(Sales)`, **Color = `SUM(Profit)`**, label = sales/profit.
- **Design principle applied:** *Appropriate sorting + a second colour dimension* so "most revenue" and "most profit" can disagree visibly.
- **Mistake avoided:** A pie chart of 3 slices — harder to compare and unable to carry the profit colour cleanly.

## 5. Discount vs Profit — Scatter Plot (`Sheet 6`)
- **Question:** How does discount relate to profit?
- **Why this chart:** A scatter is the correct tool for the relationship between two continuous measures; the cloud's shape *is* the answer.
- **Encodings:** X = `SUM(Discount)`, Y = `AVG(Profit)`, **Color = Category**, **Size = `SUM(Sales)`**.
- **Design principle applied:** *Let the data show correlation* — a downward drift signals margin erosion without a single number being quoted.
- **Mistake avoided:** Plotting discount and profit as separate bars, which hides the per-transaction trade-off.

## 6. Profit Margin by Discount Bucket — Bar / Highlight (`Sheet 11`)
- **Question:** At what discount depth does margin break?
- **Why this chart:** Binning discount into bands (`0-5% … 30%+`) turns a noisy scatter into a clean, ordered staircase that executives can read in seconds.
- **Encodings:** Bar = `Profit Margin` per `Discount Bucket`, **Color = `Profit Margin`**.
- **Design principle applied:** *Reduce cognitive load with meaningful buckets + ordered categories.*
- **Mistake avoided:** Leaving discount continuous, which makes "where's the cliff?" impossible to state plainly.

## 7. Shipping Delay → Profit — Bar (`Sheet 5`) & Ship Mode → Delivery — Bar (`Sheet 12`)
- **Question:** Which shipping behaviour costs profit / causes delay?
- **Why this chart:** Bars compare `AVG(Profit)` across the 3 delay buckets (`Sheet 5`) and `AVG(Delivery Days)` across ship modes (`Sheet 12`) — discrete categories, precise comparison.
- **Encodings:** Length = `AVG(Profit)` / `AVG(Delivery Days)`, **Color = profit** to flag the painful end.
- **Design principle applied:** *Consistent "colour = profit" language* across the dashboard so red/weak always means "look here."
- **Mistake avoided:** A table of raw delivery days, which doesn't connect speed to money.

## 8. Returns by Category × Segment — Highlight Table / Heatmap (`Sheet 13`, `Sheet 7`)
- **Question:** Where is return risk concentrated?
- **Why this chart:** A heatmap is ideal for a two-dimensional category grid (Category × Segment) with one intensity measure — hotspots jump out.
- **Encodings:** Cell **Color = `Return Rate`**; rows = Category, columns = Segment.
- **Design principle applied:** *Pre-attentive colour intensity* to direct the eye to the worst cell first.
- **Mistake avoided:** A long bar list of return rates, which loses the Category×Segment interaction that matters.

## 9. KPI Cards (`Sheet 14` ×5)
- **Question:** What are the headline numbers — right now, no clicking?
- **Why this:** Big-number BAN (Big-Ass-Number) cards give the "10-second" read the brief demands.
- **Metrics:** `SUM(Sales)`, `SUM(Profit)`, `Profit Margin`, `Return Rate`, `Average Order Value`.
- **Design principle applied:** *Visual hierarchy* — KPIs sit at the top so the eye starts with the summary, then drills into the charts.
- **Mistake avoided:** Forcing executives to compute headline metrics from charts.

---

### Cross-cutting design principles applied
- **Consistent colour grammar:** profit/margin always carries the colour scale, so "weak colour = problem" is learned once and reused everywhere.
- **Chart-to-question fit:** time→line, geography→map, part-to-whole+quality→treemap, category comparison→bar, two continuous measures→scatter, 2-D grid→heatmap.
- **Hierarchy:** KPI cards → trend → geography → category/segment → discount/shipping/returns, i.e. *summary first, causes second.*
- **Interaction over clutter:** the map and trend act as filters (click to focus) instead of stacking many dropdowns on the canvas.

### Honest gaps (to fix for a perfect score)
- Add quick-filter cards for **Region, Category, Customer Segment, Order Date, Ship Mode** (brief asks for ≥3; only action filters exist now).
- Give each dashboard a **business title** (currently default "Dashboard 1/2").
- Consider a **campaign-channel** view — the field exists but is unused.
