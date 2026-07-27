# Retail Sales Dashboard 📊

A Power BI dashboard I built during my internship, digging into 1,000 retail transactions to see what's actually driving revenue, how the product categories stack up, and who's buying what.

## The Data

- **File:** `retail_sales_dataset.csv`
- **1,000 transactions**, 9 columns
- **Covers:** Jan 2023 – Jan 2024
- **Columns:** Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount

Good news — this dataset came in clean. No nulls, no duplicates, and the math checks out (`Quantity × Price per Unit` actually equals `Total Amount` on every single row, which almost never happens with real-world data). So no cleaning drama here, just straight into analysis.

## The Numbers

| Metric | Value |
|---|---|
| Total Revenue | 456K |
| Total Quantity Sold | 2,514 |
| Avg Price per Unit | 179.89 |
| Avg Customer Age | 41.39 |

## What's on the Dashboard

- **KPI cards** up top for the quick-glance numbers (avg price, revenue, quantity, age)
- **Avg order value by category** — Beauty, Electronics, and Clothing side by side
- **Gender split** — pretty much a coin flip, 51% Female / 49% Male
- **Order volume by category** — shows which category actually gets the most transactions (spoiler: Clothing edges out Electronics, Beauty trails)
- **Revenue by month** — Jan through Dec, plotted out to catch the seasonal ups and downs
- **Category slicer** so you can filter the whole thing down to just one product line

## What I Actually Found

- Revenue isn't declining, it's **seasonal** — it bounces between ~15K and ~32K depending on the month, dips hard in September, spikes in May and October.
- All three categories have pretty similar average order values (Beauty 467, Electronics 459, Clothing 443), but the real difference shows up in *how many* transactions each one gets, not how big each one is.
- Gender basically doesn't move the needle here — near 50/50 split.
- Every customer ID only shows up once, so this dataset is all one-time buyers — can't really do repeat-customer or loyalty analysis with this one.

## Built With

- **Power BI Desktop** for the modeling and visuals
- **DAX** for a couple of custom columns (`Month Name` + `MonthNumber`) to get the chart axis sorted properly

## A Bug I Ran Into (and how I fixed it)

My first draft had months sorted alphabetically instead of Jan–Dec (Power BI does this by default with text columns), which made the revenue trend look like it was tanking when it wasn't — just bad sorting making a normal seasonal pattern look like a decline.

Fix: added a `MonthNumber` column (`MONTH(Date)`) and used **Sort by Column** to tell Power BI "hey, sort Month Name by this number instead of alphabetically." Also worth knowing — the chart visual itself can have its *own* sort setting that overrides the column-level sort, so if the axis still looks wrong after fixing the column, check the visual's sort options too.
