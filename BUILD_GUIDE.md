# Build Guide — Retail Sales Power BI Dashboard

A complete, click-by-click guide to building this two-page report from scratch.
Written for someone opening Power BI for the first time. Takes about 1–2 hours.

> **You need:** a Windows PC and **Power BI Desktop** (free).
> Install it from the Microsoft Store (search "Power BI Desktop") or from
> https://powerbi.microsoft.com/desktop. macOS is not supported.

---

## Step 0 — The plan

We have four data files. We'll load them, connect them into a **data model**,
add a couple of small calculations, then build two report pages:

- **Page 1 – Sales Overview**: the big numbers and trends.
- **Page 2 – Product & Customer Insights**: what sells and who buys.

---

## Step 1 — Load the data

1. Open Power BI Desktop. Close the start-up splash screen.
2. On the **Home** ribbon, click **Get data → Text/CSV**.
3. Choose `data/customers.csv` → click **Load**.
4. Repeat **Get data → Text/CSV** three more times for `products.csv`,
   `orders.csv`, and `order_items.csv`.

You should now see all four tables in the **Data** pane on the right.

---

## Step 2 — Check the data types

1. Click the **Table view** icon (the grid, left edge).
2. Select the `orders` table. Click the `order_date` column header.
3. On the **Column tools** ribbon, check **Data type**. It should say **Date**.
   If it says *Text*, change it to **Date**. (This matters for Step 4.)
4. Quickly confirm: `unit_price` and `quantity` are **Whole number / Decimal**,
   not Text.

---

## Step 3 — Build the data model (relationships)

1. Click the **Model view** icon (the diagram, left edge).
2. You'll see the four tables as boxes. Power BI often draws the links
   automatically. You want these three relationships (drag from one column
   to the matching column if any are missing):

   - `orders[customer_id]`  →  `customers[customer_id]`
   - `order_items[order_id]`  →  `orders[order_id]`
   - `order_items[product_id]`  →  `products[product_id]`

3. Each line should show **1** on the dimension side (customers, orders,
   products) and **\*** (many) on `order_items` / `orders`. That's correct.

> **Why this matters:** `order_items` is the "fact" table (the actual sales
> lines). The other three describe *who, when, and what*. Connecting them lets
> one chart combine, say, a product's name with a customer's city.

---

## Step 4 — Add two calculated columns

A **calculated column** adds a new column to a table using a formula (DAX).

**4a. Line Revenue** (on the `order_items` table)
1. In the Data pane, right-click `order_items` → **New column**.
2. Type exactly:
   ```DAX
   Line Revenue = order_items[quantity] * RELATED(products[unit_price])
   ```
   `RELATED` looks up the matching `unit_price` from the related `products`
   table for each line, then multiplies by quantity.

**4b. Order Month** (on the `orders` table)
1. Right-click `orders` → **New column**.
2. Type exactly:
   ```DAX
   Order Month = FORMAT(orders[order_date], "YYYY-MM")
   ```
   This turns `2024-09-15` into `2024-09` — a clean label that sorts correctly
   on a chart axis.

---

## Step 5 — Add the measures

A **measure** is a calculation that responds to whatever you've filtered or
clicked. Create each one with right-click any table → **New measure**:

```DAX
Total Revenue = SUM(order_items[Line Revenue])
```
```DAX
Units Sold = SUM(order_items[quantity])
```
```DAX
Total Orders = DISTINCTCOUNT(order_items[order_id])
```
```DAX
Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
```
```DAX
Active Customers = DISTINCTCOUNT(orders[customer_id])
```

**Format the money measures:** click `Total Revenue`, then on the
**Measure tools** ribbon set **Format → Currency**, and (optional) change the
symbol. Do the same for `Avg Order Value`.

---

## Step 6 — Build Page 1: Sales Overview

Switch to **Report view** (the chart icon, left edge). Rename the page tab at
the bottom to **Sales Overview** (double-click it).

Build visuals by clicking a visual type in the **Visualizations** pane, then
dragging fields into its wells. Arrange them roughly like the wireframe.

**Top row — four KPI cards.** For each: click the **Card** visual, then drag
one measure into **Fields**:
- Card 1 → `Total Revenue`
- Card 2 → `Total Orders`
- Card 3 → `Avg Order Value`
- Card 4 → `Units Sold`

**Revenue trend (line chart).**
- Visual: **Line chart**
- X-axis: `orders[Order Month]`
- Y-axis: `Total Revenue`

**Revenue by category (clustered column chart).**
- Visual: **Clustered column chart**
- X-axis: `products[category]`
- Y-axis: `Total Revenue`

**Revenue by city (bar chart).**
- Visual: **Clustered bar chart**
- Y-axis: `customers[city]`
- X-axis: `Total Revenue`
- *Clean-up:* a blank city bar will appear (that's the missing-data we found in
  the SQL project). Click the visual → **Filters** pane → on `city` untick the
  blank, so the chart only shows real cities.

**Category slicer.**
- Visual: **Slicer**
- Field: `products[category]`
- This lets a viewer click a category and watch every other visual update.

---

## Step 7 — Build Page 2: Product & Customer Insights

Add a new page (the **+** at the bottom). Rename it **Product & Customer
Insights**.

**Top 10 products by revenue (bar chart).**
- Visual: **Clustered bar chart**
- Y-axis: `products[product_name]`
- X-axis: `Total Revenue`
- *Top 10 only:* Filters pane → `product_name` → **Filter type: Top N** →
  Top **10** by `Total Revenue`.

**Top customers (table).**
- Visual: **Table**
- Columns: `customers[customer_name]`, `customers[city]`, `Total Revenue`
- Sort by `Total Revenue` descending (click the column header).

**Revenue share by category (donut chart).**
- Visual: **Donut chart**
- Legend: `products[category]`
- Values: `Total Revenue`

**Units sold by category (column chart).**
- Visual: **Clustered column chart**
- X-axis: `products[category]`
- Y-axis: `Units Sold`

**City slicer.**
- Visual: **Slicer**
- Field: `customers[city]`

---

## Step 8 — Polish

- Give every visual a clear **title** (Visual → Format → General → Title).
- Add a **page title** text box at the top of each page
  ("Sales Overview", "Product & Customer Insights").
- Pick a theme: **View → Themes** → choose one you like (keep it simple).
- Make sure numbers read cleanly (currency on revenue, no long decimals).

---

## Step 9 — Save and capture

1. **File → Save as** → `Retail_Sales_Dashboard.pbix` in this folder.
2. Take a screenshot of each finished page (Windows: **Win + Shift + S**).
3. Save them into the `screenshots/` folder as `page1-overview.png` and
   `page2-insights.png`. The README already references those filenames, so the
   images will appear automatically on GitHub.

*(Optional)* If you make a free Power BI account, **Home → Publish** puts the
report online and gives you a shareable link you can add to the README.

---

## What to be ready to explain

If asked about this project, you should be able to say, in your own words:
- **The model:** "Four tables — orders, order items, customers, products —
  connected by ID columns. Order items is the fact table."
- **Revenue:** "There's no revenue column, so I calculated it as quantity ×
  unit price using a calculated column with `RELATED` to pull the price."
- **A measure vs a column:** "A column is calculated row by row and stored; a
  measure recalculates based on what's filtered or selected."
- **One insight:** "Electronics drives almost half the revenue, and a small
  group of cities and customers account for an outsized share."
