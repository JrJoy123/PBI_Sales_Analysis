# Retail Sales Dashboard — Power BI

An interactive two-page Power BI report that turns an online store's raw sales
data into a clear view of performance — revenue trends, best-selling products
and categories, and top customers and cities.

**Skills:** Power BI · data modeling (relationships) · DAX (calculated columns &
measures) · data visualization · dashboard design.

> Built on the same dataset as my
> [Retail Sales SQL Analysis](https://github.com/your-username/retail-sales-sql-analysis)
> project — the SQL project answers the questions with queries; this one turns
> them into an interactive dashboard.

---

## Dashboard

### Page 1 — Sales Overview
KPI cards (total revenue, orders, average order value, units sold), a monthly
revenue trend, and revenue broken down by category and city.

![Sales Overview](screenshots/page1-overview.png)

### Page 2 — Product & Customer Insights
Top 10 products by revenue, top customers, category revenue share, and units
sold by category.

![Product & Customer Insights](screenshots/page2-insights.png)

---

## The data model

Four tables connected by ID columns, with `order_items` as the fact table:

```
customers (1) ──< orders (1) ──< order_items >── (1) products
```

Connecting them in Power BI's model lets a single visual combine fields from
different tables — for example, a product's name with the buyer's city.

---

## Key DAX

Revenue isn't a stored column — it's calculated, which is more realistic:

```DAX
-- calculated column on order_items
Line Revenue = order_items[quantity] * RELATED(products[unit_price])

-- measures
Total Revenue   = SUM(order_items[Line Revenue])
Total Orders    = DISTINCTCOUNT(order_items[order_id])
Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
Units Sold      = SUM(order_items[quantity])
```

---

## What the report shows

- **Total revenue ≈ ₹16.6 lakh**, growing month over month.
- **Electronics** is the strongest category (~47% of revenue).
- **Bluetooth Speaker** and **Webcam HD** lead on product revenue.
- A small set of **cities and customers** drive an outsized share of sales.

---

## Skills demonstrated

- Importing and shaping data from multiple sources.
- Building a relational **data model**.
- Writing **DAX** calculated columns and measures.
- Designing **interactive** visuals with slicers and cross-filtering.
- Laying out a clean, readable **two-page dashboard**.

---

## How it was built

Step-by-step build instructions are in **[BUILD_GUIDE.md](BUILD_GUIDE.md)**.

## Files

```
retail-sales-powerbi-dashboard/
├── README.md
├── BUILD_GUIDE.md            ← click-by-click build instructions
├── Retail_Sales_Dashboard.pbix   ← (added after you build it)
├── data/                     ← the source data (same as the SQL project)
│   ├── customers.csv
│   ├── products.csv
│   ├── orders.csv
│   └── order_items.csv
└── screenshots/              ← dashboard images for this README
    ├── page1-overview.png
    └── page2-insights.png
```
