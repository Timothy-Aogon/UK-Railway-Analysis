# UK National Railway – Customer Insights & Revenue Analysis

An end-to-end analysis of UK rail ticket sales, built with **Excel (Power Query)** for data cleaning and **Power BI** for an interactive revenue dashboard.

![Dashboard](images/dashboard.png)

## Project Overview

The dataset contains **31,653 rail ticket transactions** (purchases from 8 Dec 2023 to 30 Apr 2024, journeys from 1 Jan to 30 Apr 2024). The goal was to clean the raw data and answer a simple business question: **where does the revenue come from, and how is it trending?**

The dashboard breaks revenue down by ticket class, ticket type, payment method and month, with slicers for purchase type, ticket class and month.

## Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel + Power Query | Data cleaning and transformation |
| Power BI Desktop | Data model, DAX measures, dashboard |
| DAX | KPI measures and a calendar table |

## Repository Contents

| File | Description |
|------|-------------|
| `railway_dataset.xlsx` | Original raw data (sheet `in`) |
| `railway_dataset_final.xlsx` | Cleaned data, loaded as an Excel table via Power Query |
| `UK_RAILWAY_final.pbix` | Power BI report |
| `images/dashboard.png` | Dashboard screenshot |

## Dataset

18 columns, one row per transaction.

| Column | Description |
|--------|-------------|
| Transaction ID | Unique ID per transaction |
| Date of Purchase / Time of Purchase | When the ticket was bought |
| Purchase Type | `Online` or `Station` |
| Payment Method | `Credit Card`, `Contactless`, `Debit Card` |
| Railcard | `Adult`, `Senior`, `Disabled`, or none |
| Ticket Class | `Standard` or `First Class` |
| Ticket Type | `Advance`, `Off-Peak`, `Anytime` |
| Price | Ticket price in £ |
| Departure Station / Arrival Destination | Route |
| Date of Journey | Travel date |
| Departure Time / Arrival Time | Scheduled times |
| Actual Arrival Time | Actual arrival |
| Journey Status | `On Time`, `Delayed`, `Cancelled` |
| Reason for Delay | Cause of delay, where applicable |
| Refund Request | `Yes` / `No` |

## Data Cleaning (Excel / Power Query)

Steps applied in Power Query to produce `railway_dataset_final.xlsx`:

1. Promoted the first row to headers and set correct data types (dates, times, whole-number price, text).
2. Replaced blank **Reason for Delay** values with `Unknown` (27,481 rows, mostly on-time journeys).
3. Filled blank **Actual Arrival Time** (1,880 rows, all cancelled journeys) with the scheduled **Arrival Time**, via a custom column.
4. Renamed columns to remove spaces (e.g. `Departure_Station`, `Date_of_Journey`).
5. Removed duplicate rows (none were found; all 31,653 transaction IDs are unique).
6. Loaded the result as an Excel table (`Railway_dataset`).

## Power BI Model

- **Fact table:** `railway_dataset` (the cleaned data above, same Power Query steps).
- **Calendar table:** built in DAX with `CALENDARAUTO()` plus year, month name, quarter, weekday, week number, weekend flag and year-month columns.
- **Measures** (in a `KPIs` table):

```DAX
Total Revenue      = SUM(railway_dataset[Price])
Total Transactions = COUNTROWS(railway_dataset)
Avg. Ticket Price  = AVERAGE(railway_dataset[Price])
```

## Dashboard

| Visual | What it shows |
|--------|---------------|
| KPI cards | Avg. ticket price (£23), total revenue (£741.92K), total transactions (32K) |
| Area chart | Monthly revenue trend, January to April |
| Donut chart | Revenue by ticket class |
| Bar chart | Revenue by ticket type |
| Pie chart | Revenue by payment method |
| Slicers | Purchase Type, Ticket Class, Month Name |
| Text box | Key insights |

## Key Insights

- **Standard class drives revenue:** 79.86% of the total (£591.9K) versus 20.14% for First Class (£149.3K).
- **Advance tickets earn the most** (£308.6K) even though they have the lowest average price (about £17.61 versus £25.52 Off-Peak and £39.20 Anytime), which points to high purchase volume.
- **Credit cards dominate payments:** about 63% of revenue (£469.1K), followed by Contactless (about 30%) and Debit Card (about 7%).
- **Monthly trend:** revenue peaked in January (£205.1K), dropped in February (£154.1K), recovered in March (£194.8K) and slipped slightly in April (£187.2K). April is worth monitoring.
- **Online vs station:** online sales bring in slightly more (£382.8K, 52%) than station sales (£359.2K, 48%).

## Notes and Limitations

- Monthly, class, type and payment charts are filtered to January–April, so they exclude 34 transactions (£692) bought in December 2023. The KPI cards include them, which is why the chart totals sit about £0.7K below the £741.92K headline.
- Months are based on **Date of Purchase**, not journey date.
- Cancelled journeys use the scheduled arrival time as their "actual" arrival, so avoid using that column for delay analysis without filtering them out.
- Reason for Delay has overlapping labels (e.g. `Signal Failure` / `Signal failure`, `Weather` / `Weather Conditions`, `Staffing` / `Staff Shortage`) that have not been merged yet.
- The Power Query source path in both files points to a local copy of the raw workbook. To refresh, update the file path in Power Query settings.

## How to Reproduce

1. Open `UK_RAILWAY_final.pbix` in Power BI Desktop.
2. If prompted, point the data source to your local copy of `railway_dataset.xlsx` (Transform data → Data source settings).
3. Click **Refresh**.

## Possible Next Steps

- Delay and cancellation analysis by route and cause.
- Refund request rate by journey status.
- Revenue by route and railcard type.
