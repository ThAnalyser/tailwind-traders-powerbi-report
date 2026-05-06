# Tailwind Traders — End-to-End Power BI Analytics Report

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Star Schema](https://img.shields.io/badge/Star%20Schema-Data%20Model-6B48FF?style=for-the-badge)

> End-to-end Power BI analytics project for Tailwind Traders — covering data prep in Excel, star-schema modeling, DAX measures, interactive dashboards, and automated alerts via Power BI Service.

---



## Key metrics at a glance

| Metric | Value |
|--------|-------|
| Quantity purchased | 152 |
| Median sales | $222.50 |
| Stock | 14K |
| YTD profit margin | 62.30% |
| Net revenue | $13.89K |
| Gross revenue | $440.4 |




---

## Phase 1 — Data preparation (Excel)

Raw transactional data transformed into analysis-ready metrics using Excel formulas before loading into Power BI.

| Column | Formula | Description |
|--------|---------|-------------|
| Cost per unit | `=E2*0.35` | 35% of gross product price |
| Gross revenue | `=E2*H2` | Price x quantity |
| Total tax | `=G2*H2` | Tax per product x quantity |
| Net revenue | `=I2-J2` | Gross revenue minus total tax |
| Profit | `=K2-(F2*G2)` | Net revenue minus total product cost |

---

## Phase 2 — Power Query configuration

Data imported and optimized in Power Query Editor for performance and analytical accuracy.

| Table | Key optimizations |
|-------|------------------|
| **Sales** | IDs/Quantity to Whole Number; Financials to Fixed Decimal |
| **Purchases** | Filtered `ReturnStatus = "Not Returned"`; Dates to Date type |
| **Countries** | IDs to Whole Number; Country Name to Text |
| **Currency** | Python script fetches historical exchange rates |

### Python setup for currency exchange rates

```bash
# Install Python and check "Add to PATH"
pip install pandas numpy matplotlib scikit-learn

# Link Python in Power BI:
# Options > Python scripting > Set Python home directory
```

---

## Phase 3 — Data model (star schema)

All tables connected via a star-like schema in Model View to enable cross-table filtering and time intelligence.

### Table relationships

| Connection | Field | Cardinality | Cross-filter |
|------------|-------|-------------|--------------|
| Countries to Exchange | Exchange ID | 1:1 | Both |
| Sales to Countries | Country ID | Many:1 | Both |
| Purchases to Sales | Order ID | 1:1 | Both |
| Calendar to Purchases | Date | Many:1 | Single |
| Sales in USD to Sales | Order ID | 1:1 | Both |

### Calendar table (DAX)

```dax
Calendar = CALENDAR(MIN(Purchases[Date]), MAX(Purchases[Date]))
```

Columns added: Year, Quarter Number, Month Number, Month Name.

### Sales in USD calculated table

```dax
Sales in USD =
ADDCOLUMNS(
    Sales,
    "Gross Revenue USD", Sales[Gross Revenue] * RELATED(Exchange[Exchange Rate]),
    "Net Revenue USD",   Sales[Net Revenue]   * RELATED(Exchange[Exchange Rate]),
    "Profit USD",        Sales[Profit]         * RELATED(Exchange[Exchange Rate])
)
```

---

## DAX measures

All measures live in the `Sales in USD` table for a single source of truth.

### Yearly profit margin

```dax
Yearly Profit Margin =
DIVIDE(
    SUM('Sales in USD'[Profit USD]),
    SUM('Sales in USD'[Net Revenue USD])
)
```

Measures overall financial efficiency across all time.

### Quarterly profit margin

```dax
Quarterly Profit Margin =
TOTALQTD(
    DIVIDE(
        SUM('Sales in USD'[Profit USD]),
        SUM('Sales in USD'[Net Revenue USD])
    ),
    'Calendar'[Date]
)
```

Uses time intelligence to identify seasonal performance trends. Resets each quarter.

### YTD profit margin

```dax
YTD Profit Margin =
TOTALYTD(
    DIVIDE(
        SUM('Sales in USD'[Profit USD]),
        SUM('Sales in USD'[Net Revenue USD])
    ),
    'Calendar'[Date]
)
```

Tracks a running profit percentage from the start of the fiscal year to the current date.

### Median sales

```dax
Median Sales = MEDIAN('Sales in USD'[Gross Revenue USD])
```

Identifies the middle-ground of sales, removing the influence of high or low outliers.

> **Performance target:** All DAX queries validated under **200ms** using Power BI Performance Analyzer.

---

## Report pages

### Page 1 — Sales overview

Focused on volume and customer engagement.

| Visual | Type | Key insight |
|--------|------|-------------|
| Loyalty points by country | Horizontal bar | UK leads at 315 pts |
| Quantity sold by product | Column chart | Top items: Floral Wallpaper and Porcelain Tiles (6 units) |
| Median sales distribution | Pie chart | UAE dominates at 45.07% ($680.79) |
| Median sales over time | Line + trend line | Sep-Oct 2023 trajectory with regression line |
| Country slicer | Slicer | Interactive filter for all visuals |
| Stock / Quantity / Median Sales | KPI cards | At-a-glance headline metrics |

### Page 2 — Profit overview

Focused on revenue health and margins.

| Visual | Type | Key insight |
|--------|------|-------------|
| Net revenue by product | Bar chart | Modular Sofa Set leads at $928.36 |
| Yearly profit margin by country | Donut chart | Near-equal ~20% share per country |
| Profit margin over time | Area chart | Dipped to 34.38% in Oct 2023, recovered to 62.37% |
| Gross revenue | KPI visual | Tracks total revenue with date trend axis |
| Date slicer | Range slicer | Filters entire profit report by timeframe |

---

## Executive dashboard (Power BI Service)

A pinned dashboard consolidating the most critical visuals from both report pages into one high-level view.

**From Sales Overview:** Loyalty points bar, quantity sold column, median sales pie/line, and all three KPI cards.

**From Profit Overview:** Net revenue bar, profit margin donut/area, YTD profit card, gross revenue KPI.

### Mobile layout

KPIs ordered top-to-bottom for executive mobile viewing:

```
[ Net Revenue Card     ]  [ Quantity Purchased ]
[ Median Sales Card    ]  [ YTD Profit Card    ]
[  Gross Revenue KPI — Full Width              ]
[  Loyalty Points Bar Chart                    ]
[  Quantity Sold Column Chart                  ]
[  Median Sales Pie Chart                      ]
```

---

## Alerts and subscriptions

### Data alert

| Setting | Value |
|---------|-------|
| Target tile | Gross Revenue USD (KPI) |
| Condition | Below $400 |
| Frequency | At most every 24 hours |

### Report subscriptions

| Subscription name | Report page | Frequency | Time |
|-------------------|-------------|-----------|------|
| Sales weekly summary | Sales overview | Every Monday | 5:00 AM |
| Profit weekly summary | Profit overview | Mon, Wed, Fri | 6:00 AM |

End date: 12/31/2025. Report page preview and link to report both enabled.

> UAE shows highest median sales at **$680.78** (45.07% share) — confirmed before publishing.

---

## Theme

Applied the **Accessible City Park** theme throughout both report pages for high-contrast, accessible visual design.

---

## How to use this report

1. Clone the repo

```bash
git clone https://github.com/ThAnalyser/tailwind-traders-powerbi-report.git
```

2. Open `Tailwind_Traders.pbix` in Power BI Desktop (version 2.0 or later).

3. If prompted, update the Excel file path under **Transform Data > Data Source Settings**.

4. To publish, go to **Home > Publish** and select your workspace in Power BI Service.

---

## Tools and technologies

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data preparation and formula-based metric calculation |
| Power BI Desktop | Data modeling, DAX measures, and report design |
| Power Query (M) | Data loading, type optimization, and transformation |
| DAX | Calculated tables, measures, and time intelligence |
| Python (pandas, numpy) | Historical currency exchange rate retrieval |
| Power BI Service | Dashboard pinning, mobile layout, alerts, subscriptions |

---

## Author

**Raja Hanzala Muavia** — Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-ThAnalyser-181717?style=flat&logo=github)](https://github.com/ThAnalyser)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hanzalaraja-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/hanzalaraja)

---

## License

This project is for portfolio and educational demonstration purposes.
