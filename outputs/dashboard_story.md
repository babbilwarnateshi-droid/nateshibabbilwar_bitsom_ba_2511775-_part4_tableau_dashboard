# Dashboard Story — Retail Executive Overview

---

## The Executive Story (the hook)

**North Star metric: Profit Margin** (`SUM(profit) / SUM(sales)`) — the one number that says whether growth is *worth it*. Sales tell you the business is busy; margin tells you it's healthy.

**The three-sentence read:** Revenue is growing month over month, but that growth is **not evenly profitable** — the map, treemap and segment bars show profit concentrated in a handful of states, sub-categories and segments while others quietly lose money. The two biggest hidden drains are **deep discounting** (margin steps down as discount deepens) and **returns clustered in specific Category × Segment cells**, both of which eat the margin earned on the front end. The opportunity is that margin can be lifted **without selling a single extra unit** — just by fixing the detractors and scaling the quiet winners the dashboard already names.

---

## Executive Summary

This dashboard turns a transaction table into a leadership control panel. Five KPI cards give the headline — **Sales, Profit, Profit Margin, Return Rate, Average Order Value** — and the charts beneath explain *why* those headlines look the way they do. The story they tell together: **top-line health is real, but profit quality is the thing to manage**, and the levers (discount discipline, geographic clean-up, return reduction) are all visible on one screen.

## What's performing well
- **Top-line momentum:** the sales trend line rises across the period — demand is there.
- **A profitable core exists:** the map's strong-colour states, the treemap's high-margin tiles, and the best-profit segment bar prove the business has a genuinely healthy core to build on.
- **Average Order Value** gives a stable basket signal to defend.

## What's underperforming
- **Loss-making geographies:** several states sit at the negative end of the profit colour scale, dragging the national total.
- **Volume-without-margin products:** large treemap tiles in weak-margin colours are selling a lot and earning little.
- **A high-revenue / low-profit segment:** the longest sales bar is not necessarily the most profitable one.

## What risks are visible
- **Discount leakage:** the discount-bucket and scatter views are built to show margin falling as discounts deepen — uncontrolled discounting is the clearest margin risk.
- **Return concentration:** the Category × Segment heatmap exposes hot cells where returns silently destroy front-end profit.
- **Slow-shipping drag:** the "Delayed (6+ days)" bucket tracks with weaker profit, linking service failure to economics.

## What opportunities are visible
- **Scale the quiet winners:** small, high-margin treemap tiles and the best-margin segment are under-exploited.
- **Geographic fix-it list:** turning the 2–3 worst states neutral would lift total profit with no new sales.
- **Discount policy ceiling:** the data points to a discount band beyond which margin turns negative — capping there is free margin.

## Recommended business actions
1. **Manage to margin, not just sales** — put `Profit Margin` on the weekly review beside revenue.
2. **Set a discount ceiling** at the bucket where margin is still positive; require approval above it.
3. **Run a state turnaround** on the worst-coloured map states (pricing, logistics cost, discount mix).
4. **Attack the top return cells** in the heatmap (product/spec/expectation fixes).
5. **Fix the slowest ship lanes** feeding the "Delayed (6+)" bucket.
6. **Double down** on the high-margin sub-categories and the most-profitable segment.

---

## Proposed design (how this should look and feel)

**Layout & visual hierarchy — a 3-tier grid:**
- **Top band — KPI row:** the 5 big-number cards (Sales · Profit · Profit Margin · Return Rate · AOV). This is the 10-second read.
- **Middle band — the "where & what":** sales trend line (left) + state profit map (right) on row one; sub-category treemap + segment bar on row two.
- **Bottom band — the "why":** discount-vs-profit scatter / discount-bucket bar, shipping-delay bar, and the Category×Segment return heatmap.

**Why those widgets:** line for time, map for geography, treemap for volume-vs-margin, bars for clean category comparison, scatter for the discount relationship, heatmap for the 2-D return grid — each matched to its question, none decorative.

**Color & aesthetic:** a **light, high-contrast corporate** palette (white canvas, dark text) with **one consistent profit colour scale** — a diverging blue↔red where red always means "margin problem." Used the same way on every chart, colour becomes a language the executive learns once.

**Typography, padding, white space:** one sans-serif family; KPI numbers largest, chart titles medium, axis labels small. Generous padding between the three bands so each reads as a "zone," and white space instead of borders to separate views — clutter removed, not boxed in.

**Interactivity (drill-downs, currently 2 actions):**
- **Click a state on the map** → the whole dashboard refocuses on that state.
- **Click a month on the trend** → the whole dashboard refocuses on that month.
- **Recommended addition:** dropdown filters for **Region, Category, Customer Segment, Date, Ship Mode** so stakeholders can self-serve without crowding the canvas.

**The 10-second constraint:** KPI row answers "are we healthy?" instantly; the consistent red-flag colour then pulls the eye straight to the one chart that explains any problem — performance or risk understood in a single glance.

---

## Limitations of the dashboard
- **Filters:** only 2 cross-filter **actions** exist today; **no quick-filter cards** — add them to fully meet the brief and enable self-service.
- **Generic titles:** dashboards are named "Dashboard 1/2"; give them business titles.
- **Unused field:** `campaign_channel` is in the data but not visualised — a channel ROI view is missing.
- **Figures live in the workbook:** this story describes *patterns the charts are built to reveal*; exact magnitudes must be read in Tableau (no numbers were invented here).
- **Duplicate sheet:** `Sheet 7` repeats the Dashboard-2 return heatmap.

## Suggested next analysis
- **Discount-elasticity:** quantify the exact discount band where incremental volume stops paying for the margin given up.
- **Return cost model:** attach a rupee value of lost margin to each hot heatmap cell to prioritise fixes.
- **State profit decomposition:** split each loss state's gap into discount give-away vs shipping cost vs returns.
- **Channel ROI:** bring `campaign_channel` in and compare profit per channel.
- **Cohort/seasonality:** add a prior-year comparison to the trend line to separate growth from seasonality.
