<div align="center">

# 🚆 UK National Railway
### Customer Insights & Revenue Analysis

**Where does the revenue come from, and how is it trending?**
An end-to-end analysis of 31,653 UK rail ticket transactions, from raw data to an interactive dashboard.

![Excel](https://img.shields.io/badge/Excel-Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)

[Dashboard](#-dashboard) · [Key Insights](#-key-insights) · [Data Cleaning](#-data-cleaning) · [Power BI Model](#-power-bi-model) · [Run it yourself](#-run-it-yourself)

</div>

---

## 📊 Dashboard

![UK Railway dashboard](images/dashboard.png)

> The full report is in [`UK RAILWAY final.pbix`](UK%20Railway%20Project/UK%20RAILWAY%20final.pbix), and a PDF export is in [`UK RAILWAY dashbooard final.pdf`](UK%20Railway%20Project/UK%20RAILWAY%20dashbooard%20final.pdf).

## 🎯 At a Glance

| Total revenue | Transactions | Avg. ticket price | Period |
|:---:|:---:|:---:|:---:|
| **£741.92K** | **31,653** | **£23** | Purchases 8 Dec 2023 – 30 Apr 2024 |

The dashboard breaks revenue down by ticket class, ticket type, payment method and month, with slicers for purchase type, ticket class and month.

## 💡 Key Insights

- **Standard class drives revenue.** It brings in 79.86% of the total (£591.9K), against 20.14% for First Class (£149.3K).
- **Advance tickets earn the most** (£308.6K) despite the lowest average price (about £17.61, versus £25.52 Off-Peak and £39.20 Anytime), which points to high purchase volume.
- **Credit cards dominate payments** at about 63% of revenue (£469.1K), followed by Contactless (about 30%) and Debit Card (about 7%).
- **Monthly trend.** Revenue peaked in January (£205.1K), dropped in February (£154.1K), recovered in March (£194.8K) and slipped in April (£187.2K). April is worth monitoring.
- **Online vs station.** Online sales bring in slightly more (£382.8K, 52%) than station sales (£359.2K, 48%).

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel + Power Query | Data cleaning and transformation |
| Power BI Desktop | Data model and dashboard |
| DAX | KPI measures and a calendar table |

## 🧹 Data Cleaning

Steps applied in Power Query to produce the cleaned workbook:

1. Promoted the first row to headers and set correct data types (dates, times, whole-number price, text).
2. Replaced blank **Reason for Delay** values with `Unknown` (27,481 rows, mostly on-time journeys).
3. Filled blank **Actual Arrival Time** (1,880 rows, all cancelled journeys) with the scheduled **Arrival Time**, via a custom column.
4. Renamed columns to remove spaces (e.g. `Departure_Station`, `Date_of_Journey`).
5. Checked for duplicates. None were found, as all 31,653 transaction IDs are unique.
6. Loaded the result as an Excel table (`Railway_dataset`).

<details>
<summary><b>📋 Dataset columns (18 fields, one row per transaction)</b></summary>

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

</details>

## 🧱 Power BI Model

- **Fact table:** `railway_dataset`, the cleaned data above.
- **Calendar table:** built in DAX with `CALENDARAUTO()`, plus year, month name, quarter, weekday, week number, weekend flag and year-month columns.
- **Measures** (in a `KPIs` table):

```DAX
Total Revenue      = SUM(railway_dataset[Price])
Total Transactions = COUNTROWS(railway_dataset)
Avg. Ticket Price  = AVERAGE(railway_dataset[Price])
```

| Visual | What it shows |
|--------|---------------|
| KPI cards | Avg. ticket price, total revenue, total transactions |
| Area chart | Monthly revenue trend, January to April |
| Donut chart | Revenue by ticket class |
| Bar chart | Revenue by ticket type |
| Pie chart | Revenue by payment method |
| Slicers | Purchase Type, Ticket Class, Month Name |

## 📁 Repository Structure

```text
.
├── README.md
├── images/
│   └── dashboard.png                    # Dashboard preview
└── UK Railway Project/
    ├── railway dataset final.xlsx       # Cleaned data (Power Query output)
    ├── UK RAILWAY final.pbix            # Power BI report
    └── UK RAILWAY dashbooard final.pdf  # Dashboard PDF export
```

## ▶️ Run it yourself

1. Download [`UK RAILWAY final.pbix`](UK%20Railway%20Project/UK%20RAILWAY%20final.pbix) and open it in **Power BI Desktop**.
2. If prompted, point the data source to your local copy of `railway dataset final.xlsx` (*Transform data → Data source settings*).
3. Click **Refresh**.

## ⚠️ Notes and Limitations

- The monthly, class, type and payment charts cover January–April, so they exclude 34 transactions (£692) bought in December 2023. The KPI cards include them, which is why the chart totals sit about £0.7K below the £741.92K headline.
- Months are based on **Date of Purchase**, not journey date.
- Cancelled journeys use the scheduled arrival time as their "actual" arrival, so filter them out before using that column for delay analysis.
- Reason for Delay has overlapping labels (e.g. `Signal Failure` / `Signal failure`, `Weather` / `Weather Conditions`, `Staffing` / `Staff Shortage`) that have not been merged yet.
- The Power Query source path points to a local copy of the workbook, so update it when refreshing.

## 🔭 Possible Next Steps

- [ ] Delay and cancellation analysis by route and cause
- [ ] Refund request rate by journey status
- [ ] Revenue by route and railcard type

---

<div align="center">

Built by [Timothy Aogon](https://github.com/Timothy-Aogon)

</div>
