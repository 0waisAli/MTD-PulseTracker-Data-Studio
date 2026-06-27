# MTD Pulse Tracker — Looker Studio Dashboard

A month-to-date marketing performance dashboard built in Looker Studio, tracking paid ad spend pacing, website sessions, conversion events, and SQL pipeline generation across Google Ads, LinkedIn Ads, GA4, and HubSpot.

Built as a portfolio project using synthetic dummy data to replicate a real GTM analytics dashboard — demonstrating Looker Studio blend architecture, calculated field logic, and pacing formulas across multiple data sources.

🔗 **[View Live Dashboard](https://datastudio.google.com/reporting/ed94cb2e-b1d6-4d92-844b-b031cf448888)**

---

## What It Tracks

| # | Metric | Source |
|---|---|---|
| 1 | Ad Spend Pacing (MTD) | Google Ads + LinkedIn Ads + Targets |
| 2 | Paid Engagement — Clicks | Google Ads + LinkedIn Ads |
| 3 | Website Sessions | GA4 |
| 4 | Conversion Events | GA4 + HubSpot |
| 5 | SQLs Generated | HubSpot + SQL Tracker |

---

## Data Sources

- **Google Ads** — daily spend, clicks, impressions
- **LinkedIn Ads** — daily spend, clicks, impressions
- **GA4** — sessions by source/medium, conversion events
- **HubSpot** — contacts, lifecycle stages, deal records
- **SQL Tracker** — qualified pipeline deals with source and amount
- **Targets** — monthly budget and KPI targets (1-row reference sheet)

---

## Tech Stack

- **Looker Studio** — dashboard and visualization
- **Google Sheets** — data source hosting
- **Python** — synthetic data generation

---

*Portfolio project — synthetic data only.*
