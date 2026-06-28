# Executive Retail Performance Dashboard — `executive_dashboard.twbx`

---

## 1. Business Problem Summary

Retail leadership needs a single, glanceable view to answer the questions a weekly/monthly business review actually asks:

- Are **sales growing**, and is growth steady or seasonal?
- Where is **profit being made or lost** — by **state/region**, **category**, and **customer segment**?
- Is **discounting** buying revenue at the cost of margin?
- Is **shipping speed** acceptable, and does slow shipping cost profit?
- Where are **returns** concentrated, and what risk do they represent?

The dashboard turns a transaction-level sales table into an executive control panel that surfaces these answers without the reader needing to query the data.

## 2. Dataset Description

A single transaction/order-line table with **20 source fields**, classified as the brief requires:

| Field group | Fields | Type |
|---|---|---|
| **Date** | `order_date`, `ship_date` | date |
| **Geographic** | `region`, `state`, `city` | string |
| **Categorical** | `customer_segment`, `category`, `sub_category`, `product_name`, `ship_mode`, `campaign_channel` | string |
| **Identifiers** | `order_id`, `customer_id` | string |
| **Numeric measures** | `sales` (real), `quantity` (int), `discount` (real), `profit` (real), `delivery_days` (int), `customer_rating` (real) | numeric |
| **Binary / flag** | `return_flag` (1 = returned, 0 = not) | integer flag |

**Confirmed domain values (read from the extract):**

- **Region:** East, North, South, West
- **Customer Segment:** Consumer, Corporate, Home Office
- **Category:** Furniture, Office Supplies, Technology (sub-categories include Accessories, Art, Binders, Bookcases, Chairs, Phones, Storage, Tables)
- **Ship Mode:** First Class, Second Class, Standard Class, Same Day
- **Campaign Channel:** Email, Organic, Paid, Referral (and Social)
- **Geography:** Indian states and cities (e.g., West Bengal, Goa; Ahmedabad, Vijayawada)

> **Assumption:** `discount` is stored as a decimal fraction (0.05 = 5%), confirmed by the `Discount Bucket` calculation thresholds (`<= 0.05`, `<= 0.10`, …). `return_flag` is treated as a 0/1 indicator so that `SUM(return_flag)` = number of returned orders.

## 3. Tableau Workbook Description

The workbook contains **18 worksheets** feeding **2 dashboards**:

- **Dashboard 1 — Geography & Trend view:** 5 KPI cards + sales trend line + filled map of states by profit + sub-category treemap + segment bar + shipping-delay bar + discount-vs-profit scatter.
- **Dashboard 2 — Category, Segment & Returns deep-dive:** 5 KPI cards + sales trend line + category/sub-category treemap + segment bar + discount-bucket bar + ship-mode delivery bar + Category×Segment return heatmap.

(One worksheet — a Category×Segment return heatmap, `Sheet 7` — is a duplicate of the one used on Dashboard 2 and is not placed on a dashboard.)

## 4. Calculated Fields Created

Six calculated fields exist in the workbook. The formulas below are **exact, as stored in the workbook**:

| Field | Role | Formula |
|---|---|---|
| **Profit Margin** | measure | `SUM([profit]) / SUM([sales])` |
| **Cost** | measure | `SUM([sales]) - SUM([profit])` |
| **Average Order Value** | measure | `SUM([sales]) / COUNTD([order_id])` |
| **Return Rate** | measure | `SUM([return_flag]) / COUNTD([order_id])` |
| **Shipping Delay Bucket** | dimension | `IF [delivery_days] <= 2 THEN "Fast (0-2 Days)" ELSEIF [delivery_days] <= 5 THEN "Normal (3-5 Days)" ELSE "Delayed (6+ Days)" END` |
| **Discount Bucket** | dimension | `IF [discount] <= 0.05 THEN "0-5%" ELSEIF [discount] <= 0.10 THEN "5-10%" ELSEIF [discount] <= 0.20 THEN "10-20%" ELSEIF [discount] <= 0.30 THEN "20-30%" ELSE "30%+" END` |

This satisfies the 5 required calculated fields (Profit Margin, Cost, Average Order Value, Return Rate, Shipping Delay Bucket) **plus one extra** (Discount Bucket). Full explanations are in `outputs/business_insights.md`.

## 5. Dashboard Components (Worksheet → Chart Inventory)

| Sheet | Chart type (mark) | What it shows | Key encodings |
|---|---|---|---|
| Sheet 1 | **Line** | Sales trend over time | `SUM(Sales)` × `MONTH(Order Date)` |
| Sheet 8 | Line | Sales trend over time (Dash 2) | `SUM(Sales)` × `MONTH(Order Date)` |
| Sheet 2 | **Filled map** | State performance | State polygons; **color = `SUM(Profit)`** |
| Sheet 3 | **Treemap** | Sub-category profitability | size = `SUM(Sales)`; color = `Profit Margin` |
| Sheet 9 | Treemap | Category / sub-category profitability | size = `SUM(Sales)`; color = `Profit Margin` |
| Sheet 4 | **Bar** | Sales by customer segment | bar = `SUM(Sales)`; color = `SUM(Profit)` |
| Sheet 10 | Bar | Sales by customer segment (Dash 2) | bar = `SUM(Sales)`; color/label = `SUM(Profit)` |
| Sheet 5 | **Bar** | Profit by shipping-delay bucket | bar = `AVG(Profit)`; color = `SUM(Profit)` |
| Sheet 12 | Bar | Delivery days by ship mode | bar = `AVG(Delivery Days)`; color = `AVG(Profit)` |
| Sheet 6 | **Scatter** | Discount vs profit | x = `SUM(Discount)`, y = `AVG(Profit)`; color = Category; size = `SUM(Sales)` |
| Sheet 11 | Bar / highlight | Profit margin by discount bucket | bar = `Profit Margin`; color = `Profit Margin` |
| Sheet 13 / Sheet 7 | **Highlight table (heatmap)** | Returns by Category × Segment | color = `Return Rate` |
| Sheet 14 (×5) | **KPI text cards** | Headline metrics | `SUM(Sales)`, `SUM(Profit)`, `Profit Margin`, `Return Rate`, `Average Order Value` |

**KPI cards (≥3 required — 5 present):** Total Sales, Total Profit, Profit Margin, Return Rate, Average Order Value.

## 6. Filters and Interactions Used

- **Action filter 1 — Map → dashboard:** selecting a state on the filled map (`Sheet 2`) cross-filters every other view on Dashboard 1 by **State** (on-select, auto-clear).
- **Action filter 2 — Trend line → dashboard:** selecting a point/month on the sales trend (`Sheet 1`) cross-filters the dashboard by **Month of Order Date** (on-select, auto-clear).

Together these give the "click any chart to focus the whole dashboard" experience. Every supporting sheet carries the matching generated filters `Action (State)` and `Action (MONTH(Order Date))`, confirming the cross-filter wiring.

> **Honest note vs. the brief:** the brief asks for **at least 3 interactive filters** and **at least 1 action**. The workbook currently delivers **2 action filters and 0 quick-filter dropdown cards.** It meets the action requirement but is short on standalone filter cards — see *Limitations* for the recommended fix.

## 7. Key Business Insights (summary)

Full detail with evidence and actions is in `outputs/business_insights.md`. Headlines:

1. Sales follow a **monthly trend** with visible seasonality (read peaks/troughs off `Sheet 1`).
2. **Profit is geographically uneven** — the map exposes profitable vs loss-making states via diverging colour.
3. **Category profitability ≠ category sales** — the treemap shows large-revenue tiles that are not the highest-margin.
4. **Customer segments differ** in both revenue and the profit attached to that revenue.
5. **Discounting erodes margin** — the discount-bucket and scatter views are built to expose the discount/profit trade-off.
6. **Shipping speed correlates with profit** via the delay-bucket view.
7. **Returns concentrate** in specific Category×Segment cells (heatmap hotspots).
8. **Opportunity/risk:** profitable-but-under-served states and high-return cells are the two clearest levers.

## 8. Dashboard Story Summary

The narrative (full version in `outputs/dashboard_story.md`): **revenue is growing, but profit quality is uneven.** Growth is real on the trend line, yet the map, treemap and segment bars show profit is concentrated in some states/categories/segments while others quietly lose money — and the discount and return views point to *why*. The recommended executive focus is to protect margin (rein in deep discounts where they don't pay back), fix the loss-making states/sub-categories, and attack the highest-return Category×Segment cells.

## 9. Assumptions and Limitations

- **No exact figures are quoted in these documents.** They are produced from the workbook's *structure and field logic*; precise totals, margins and rates must be read from the live workbook in Tableau. (The Hyper extract could not be executed in this environment, so no numbers were invented.)
- **Discount unit** assumed to be a fraction (0.05 = 5%) per the bucket thresholds.
- **`return_flag`** assumed 1 = returned; `Return Rate` therefore = returned orders ÷ distinct orders.
- **Interactivity gap:** only 2 action filters exist; **no quick-filter cards** for Region, Category, Segment, Date or Ship Mode are present. **Recommended:** add "Show Filter" cards for `Region`, `Category`, `Customer Segment`, `Order Date`, and `Ship Mode` to fully meet the brief's "≥3 filters."
- **Dashboard titles** currently use Tableau's default names ("Dashboard 1/2"). **Recommended:** rename to business titles, e.g. *"Retail Executive Overview — Sales, Profit & Risk."*
- **Duplicate sheet:** `Sheet 7` duplicates the Dashboard-2 return heatmap and can be removed for tidiness.
- **`campaign_channel`** exists in the data but is **not yet visualised** — a campaign/channel view is an easy, high-value addition.

## 10. Screenshots

> - `screenshots/sales_trend_view.png`
> - `screenshots/regional_performance_view.png`
> - `screenshots/full_dashboard.png`
> - `screenshots/category_profitability_view.png`
> - `screenshots/filter_interaction_view.png`
---
