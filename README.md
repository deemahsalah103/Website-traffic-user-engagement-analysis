# 📊 Website Traffic & User Engagement Analysis

Business Intelligence project analyzing website traffic, user engagement and marketing campaign performance — data cleaning and analysis in **SQL Server**, with interactive dashboards built in **Power BI**.



---

## 🎯 Business Questions
- How many website sessions are recorded each day?
- Which traffic source generates the highest number of visitors?
- Which webpage receives the most page views?
- What is the average number of page views per session?
- Which marketing campaign generates the highest number of visits?
- How many visits come from mobile devices compared to desktop devices?

---

## 📈 Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Total Visitors | Number of unique visitors |
| Total Sessions | Number of website visits |
| Total Page Views | Number of pages viewed across all sessions |
| Average Page Views per Session | Total page views ÷ total sessions |
| Top Traffic Source | Source with the highest number of sessions |
| Top Performing Campaign | Campaign with the highest number of sessions |
| Mobile vs Desktop Traffic | Share of sessions by device type |
| Returning Visitors Rate | % of visitors with more than one session |

### Problems, Goals and KPIs

| Current Problem | Business Goal | Primary KPI |
|---|---|---|
| Website traffic source performance is unclear | Identify the most effective traffic sources | Sessions by Traffic Source |
| User engagement with website pages is unknown | Improve user engagement | Average Pageviews per Session |
| High number of visits but low page interaction | Increase engagement with website content | Pages Viewed per Session |
| Marketing campaign effectiveness is difficult to evaluate | Measure campaign performance | Sessions by Campaign |
| Most visited pages are not identified | Optimize website content and navigation | Top Pages by Pageviews |
| Device usage patterns are unclear | Improve user experience across devices | Sessions by Device Type |
| Visitor retention and return visits are unknown | Increase visitor loyalty | Returning Visitors Rate |

---

## 🗂️ Dataset
- **Source:** [Web Analytics Dataset – Sessions, Pageviews and Sources](https://databasesample.com/datasets/web-analytics-dataset-sessions-pageviews-and-sources)
- **Period:** March – May 2025 (synthetic data)
- **Size:** 6 tables, 1,132 rows

---

## ⭐ Data Model — Star Schema

### 🟦 Fact Tables

#### `sessions` — Main Fact Table (Fact_Sessions)
One row per visit. Links visitors, traffic sources, campaigns and dates.

<img width="681" height="569" alt="image" src="https://github.com/user-attachments/assets/c46b88f2-69ce-42ed-8701-f319603f31d0" />

#### `pageviews` — Fact Table (page level)
One row per page viewed inside a session. Contains the measure `seconds_on_page`.

<img width="644" height="571" alt="image" src="https://github.com/user-attachments/assets/24c5c9cc-0956-4f41-896b-c7b8cd7ca81a" />


### 🟩 Dimension Tables

#### `visitors` — Dim_Visitor
Visitor device, browser and country.

<img width="625" height="574" alt="image" src="https://github.com/user-attachments/assets/8db2e9f5-427d-43a4-9a47-79e7722ab5ba" />


#### `traffic_sources` — Dim_TrafficSource
How a visit arrives (organic, paid, social, email…).

<img width="512" height="375" alt="image" src="https://github.com/user-attachments/assets/aaf9ffb3-40af-49c7-a67a-fea1bbdb6b49" />


#### `campaigns` — Dim_Campaign
Marketing campaigns with objective and daily budget.

<img width="600" height="213" alt="image" src="https://github.com/user-attachments/assets/611d4d20-c8b7-477c-8a46-e281b7c82667" />


#### `pages` — Dim_Page
Website pages and their types.

<img width="369" height="232" alt="image" src="https://github.com/user-attachments/assets/a2d732f4-bb5b-48e6-9fc6-e3e9ac6cd4a3" />

#### `TimeTable`
Created in Power BI for time analysis (Date, Month, Quarter, Year).

<img width="754" height="652" alt="image" src="https://github.com/user-attachments/assets/89e11cd4-7834-4554-8695-ef920414a629" />

## 🗂️ Data Model (Schema)

The model follows a **star schema**: `sessions` and `pageviews` are the fact tables, and the other tables are dimensions around them.

<img width="1215" height="617" alt="image" src="https://github.com/user-attachments/assets/49c75155-2475-4d26-b5d8-8fcda175e6d1" />


### 🔗 Relationships
```
TimeTable        1 ── N  sessions    (Date → started_at)
visitors         1 ── N  sessions    (visitor_id)
traffic_sources  1 ── N  sessions    (source_id)
campaigns        1 ── N  sessions    (campaign_id — optional, can be NULL)
sessions         1 ── N  pageviews   (sessions_id → session_id)
pages            1 ── N  pageviews   (page_id)
```
All relationships are **one-to-many** with **single** cross-filter direction.

---

## 🔄 BI Architecture Flow
```
CSV Files → SQL Server → Power Query → Data Model → DAX Measures → Power BI Dashboard → Business Insights
```

### Data Cleaning & Transformation
- Checked for missing values and duplicate records
- Standardized data types for IDs, dates and numeric measures
- Verified relationships between tables
- Renamed columns for readability
- Created a Date dimension for time-based analysis

---

## 🧾 SQL Queries
All queries are in [`Data Cleaning Queries`](Data%20Cleaning%20Queries).

| # | Query | Business Question |
|---|---|---|
| 0 | Duplicate IDs | Is the data clean? |
| 1 | Sessions by traffic source | Which channel brings the most visits? |
| 2 | Monthly traffic trend | Is traffic growing? |
| 3 | Sessions by day of week | What are the busiest days? |
| 4 | Sessions by device | Mobile or desktop? |
| 5 | Top countries | Where do visitors come from? |
| 6 | Most viewed pages | Which pages are most popular? |
| 7 | Conversion rate by source | Which channel brings sign-ups? |
| 8 | Conversion rate by device | Does sign-up work on every device? |
| 9 | Campaign performance | Which campaign is worth the budget? |
| 10 | Bounce rate by landing page | Where do visitors leave immediately? |

---
## 📊 Dashboard

<img width="1141" height="642" alt="image" src="https://github.com/user-attachments/assets/a5a3834a-4c39-4b52-9572-f05365d4cd9b" />


One interactive page built in Power BI:

| Visual | Shows |
|---|---|
| Cards | Sessions, visitors, page views, average page views per session, returning visitors and rate, top source, top page |
| Combo chart | Sessions and page views by country |
| Line chart | Sessions by month |
| Table | Sessions by traffic source |
| Donut chart | Sessions by device type |
| Treemap | Page views by page |
| Map | Sessions by country |
| Filter panel | Country, Quarter and Device Type |

---

## 💡 Key Results

| Question | Answer |
|---|---|
| Sessions per day | About **3** (274 sessions over 92 days) |
| Top traffic source | **Organic search**: 72 sessions (26.3%), then Direct: 67 (24.5%) |
| Most viewed page | **Home page** (`/`) |
| Average page views per session | **2.50** (685 ÷ 274) |
| Top campaign | **brand_awareness**: 27 sessions |
| Device share | **Mobile 59.5%**, Desktop 37.6%, Tablet 2.9% |
| Returning visitors | **69 of 150** visitors (46%) |
| Traffic trend | Sessions almost doubled from March to May 2025 |

---

## 🧮 DAX Measures

```dax
Total Sessions = COUNTROWS(sessions)
Total Visitors = DISTINCTCOUNT(sessions[visitor_id])
Total Pageviews = COUNTROWS(pageviews)
Avg Pageviews/Session = DIVIDE([Total Pageviews], [Total Sessions])
Returning Visitors = COUNTROWS(FILTER(VALUES(sessions[visitor_id]), [Total Sessions] > 1))
Returning Visitors Rate = DIVIDE([Returning Visitors], [Total Visitors])
```

---

## 🛠️ Problem We Solved

The line chart first showed only one `(Blank)` point. `started_at` stores the date and the time, while `TimeTable` stores the date only, so no session matched. We added a date-only column and used it for the relationship:

```dax
Session Date = DATE(YEAR(sessions[started_at]), MONTH(sessions[started_at]), DAY(sessions[started_at]))
```

---
## 🛠️ Tools
| Tool | Purpose |
|---|---|
| Microsoft SQL Server / SSMS | Data storage, cleaning and SQL analysis |
| Power Query | Data transformation (ETL) |
| DAX | KPI measures |
| Microsoft Power BI | Dashboard and visualization |
| Excel | Data review |

---

## 👥 DONE BY
- **Deemah Salah Al-Daqs** —


