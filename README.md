

A 5-page Power BI dashboard (`Phase4_Dashboard_Gurjot.pbix`) analyzing StreamFlix engagement, content performance, subscriber health and revenue, viewer experience, and catalogue investment.

- **Data Cutoff:** 31 May 2026
- **Prepared by:** Gurjot
- **Report File:** `Phase4_Dashboard_Gurjot.pbix` (~19.4 MB / 20,340,474 bytes)

---

## Folder Contents

| File | Size | Description |
| --- | --- | --- |
| `Phase4_Dashboard_Gurjot.pbix` | 20,340,474 bytes | Power BI Desktop workbook with embedded data model (`DataModel`) and enhanced PBIR report definition |
| `README.md` | — | Project overview and report documentation |

---

## Technical Details

Extracted from the `.pbix` metadata and report definition:

- **PBIX Version:** `1.32`
- **Source / Release Metadata:** Created from `Cloud` (`CreatedFromRelease: 2026.09`)
- **Report Format:** Enhanced Power BI Report format (PBIR) — definition version `2.0.0`, report schema `3.3.0`
- **Base Theme:** `Fluent2-CY26SU09`
- **Page Canvas Size:** `1280 × 720` (16:9) on all 5 pages
- **Report Scope:** 5 pages, 59 visuals total
- **Report Settings:** Export summarized data enabled, enhanced tooltips enabled, cross-filtering enabled by default, filter type changes allowed

> **Note on the embedded data model:** The `DataModel` inside the `.pbix` is stored in XPress9-compressed binary format (~20.29 MB). Table relationships, Power Query source steps, and DAX measure expressions are not extracted here and should be viewed inside Power BI Desktop.

---

## Report Pages

### 1. Engagement Overview (`p1`)
High-level trends in watch time, active base, completion, and churn.

- **Slicers:** Year (`Date[Year]`), Content type (`titles[type]`)
- **KPI Cards:** Total watch hours, Total subscribers, Completion (target > 60%), Churn rate (target < 30%)
- **Visuals:**
  - *Line Chart:* Monthly watch hours trend (`Date[Month Start]` vs `KPI[Watch Hours]`)
  - *Clustered Column Chart:* Watch hours by year (`Date[Year]` vs `KPI[Watch Hours]`)
  - *Clustered Column Chart:* Viewing sessions by calendar month (`Date[Month]` vs `KPI[Sessions]`)
- **Key Insights (from report):**
  - Watch time has more than doubled every year; January–May 2026 alone accounts for 67% of all hours ever recorded.
  - 74.7% of accounts are active and churn is 25.3%, both inside target; average completion is 65.3%.
  - Monthly subscriber churn has risen from 0.4% in 2019 to 1.5% in 2026.

### 2. Content Performance (`p2`)
Which genres and titles drive watch time, and how completion varies across them.

- **Slicers:** Genre (`titles[primary_genre]`), Content type (`titles[type]`)
- **KPI Card:** Hit concentration (`KPI[Hit Concentration]`)
- **Visuals:**
  - *Bar Chart:* Watch hours by genre (`titles[primary_genre]` vs `KPI[Watch Hours]`)
  - *Bar Chart:* Top 10 titles by watch hours (`titles[title_name]`, Top N = 10 by `KPI[Watch Hours]`)
  - *Bar Chart:* Avg completion rate by genre (`titles[primary_genre]` vs `KPI[Avg Completion Rate]`)
  - *Donut Chart:* Hours: Movies vs TV (`titles[type]` vs `KPI[Watch Hours]`)
- **Key Insights (from report):**
  - TV shows make up 41% of the catalogue but generate 86.5% of watch hours; all ten most-watched titles are series.
  - Drama, Comedy, and Action together deliver 40% of all hours.
  - Completion is roughly 65% in every genre, indicating genre does not explain whether content gets finished.

### 3. Subscriber Insights (`p3`)
Subscriber demographics, geographic distribution, plan mix, revenue, and retention.

- **Slicers:** Plan (`subscribers[plan_type]`), Region (`subscribers[region]`)
- **KPI Cards:** Total subscribers, Active rate (target > 70%), Monthly revenue (MRR), ARPU (per active sub), Hours per active sub
- **Visuals:**
  - *Donut Chart:* Subscribers by plan (`subscribers[plan_type]` vs `KPI[Total Subscribers]`)
  - *Clustered Column Chart:* Churn rate by plan (`subscribers[plan_type]` vs `KPI[Churn Rate]`)
  - *Clustered Column Chart:* MRR by plan (`subscribers[plan_type]` vs `KPI[MRR]`)
  - *Clustered Column Chart:* Subscribers by age group (`subscribers[age_group]` vs `KPI[Total Subscribers]`)
  - *Bar Chart:* Top 10 countries by subscribers (`subscribers[country]`, Top N = 10 by `KPI[Total Subscribers]`)
  - *Line Chart:* New subscribers per month (`subscribers[signup_month]` vs `KPI[New Subscribers]`)
- **Key Insights (from report):**
  - Premium represents 30% of accounts but 48% of monthly revenue.
  - Churn varies strongly by plan: 34% on Basic with Ads, 24% on Standard, and 18% on Premium.
  - The United States, India, and United Kingdom are the three largest markets.

### 4. Experience (`p4`)
Playback device usage, star ratings, review sentiment, and watchlist conversion.

- **Slicers:** Genre (`titles[primary_genre]`), Content type (`titles[type]`)
- **KPI Cards:** Average star rating (out of 5), Positive reviews, Watchlist conversion, Viewing sessions
- **Visuals:**
  - *Bar Chart:* Viewing sessions by device (`watch_history[device]` vs `KPI[Sessions]`)
  - *Clustered Column Chart:* Rating distribution (1–5 stars) (`ratings[rating]` vs `KPI[Ratings]`)
  - *Donut Chart:* Review sentiment (`reviews[sentiment]` vs `KPI[Reviews]`)
  - *Clustered Column Chart:* Avg completion rate by device (`watch_history[device]` vs `KPI[Avg Completion Rate]`)
- **Key Insights (from report):**
  - Smart TV (34%) and Mobile (27%) carry 61% of all sessions; completion is consistent across devices.
  - 68% of written reviews are positive and 11% negative; average rating is 3.55 out of 5.
  - 46% of titles saved to a watchlist are later watched, exceeding the 40% target.

### 5. Catalogue & Investment (`p5`)
Originals vs licensed content economics, return on spend by genre, and upcoming licence expiries.

- **Slicers:** Licence type (`titles[license_type]`), Genre (`titles[primary_genre]`)
- **KPI Cards:** Titles in catalogue, Total content spend, Watch hours per $1K spend, Originals share of watch hours
- **Visuals:**
  - *Donut Chart:* Spend: Originals vs Licensed (`titles[content_source]` vs `KPI[Content Spend]`)
  - *Donut Chart:* Hours: Originals vs Licensed (`titles[content_source]` vs `KPI[Catalogue Watch Hours]`)
  - *Bar Chart:* Watch hours per $1K spend by genre (`titles[primary_genre]` vs `KPI[Watch Hours per $1K Spend]`)
  - *Bar Chart:* Licences by expiry window (`titles[expiry_status]` vs `KPI[Titles]`, filtered to `1. Already expired`, `2. Next 6 months`, and `3. In 6-12 months`)
- **Key Insights (from report):**
  - Originals take 38% of spend but deliver 27% of hours (0.11 vs 0.19 watch hours per $1K for licensed content).
  - Animation delivers the strongest return on spend, and Horror the weakest.
  - 836 licences are already past expiry and 745 more lapse within 6 months.

---

## Data Model Overview

The model diagram (`DiagramLayout`) includes 8 tables:

| Table | Columns Referenced in Report Visuals |
| --- | --- |
| `KPI` | Measure table (see list below) |
| `Date` | `Month`, `Month Start`, `Year` |
| `titles` | `content_source`, `expiry_status`, `license_type`, `primary_genre`, `title_name`, `type` |
| `subscribers` | `age_group`, `country`, `plan_type`, `region`, `signup_month` |
| `watch_history` | `device` |
| `ratings` | `rating` |
| `reviews` | `sentiment` |
| `watchlist` | *(Present in the model diagram; not directly referenced on visual axes—likely underpins `KPI[Watchlist Conversion]`)* |

### Referenced Measures (`KPI` table)

- `Active Rate`
- `ARPU`
- `Avg Completion Rate`
- `Avg Rating`
- `Avg Watch Hours per Active Subscriber`
- `Catalogue Watch Hours`
- `Churn Rate`
- `Content Spend`
- `Hit Concentration`
- `MRR`
- `New Subscribers`
- `Originals Share of Hours`
- `Positive Review Share`
- `Ratings`
- `Reviews`
- `Sessions`
- `Titles`
- `Total Subscribers`
- `Watch Hours`
- `Watch Hours per $1K Spend`
- `Watchlist Conversion`

---

## How to Open

1. Install **Power BI Desktop** (Windows) — a current release (`2026.09` or later) is recommended since the file uses the `Fluent2-CY26SU09` theme and PBIR report format.
2. Open `Phase4_Dashboard_Gurjot.pbix` directly in Power BI Desktop.
3. Because the data model is embedded in the `.pbix`, all visuals can be explored and filtered immediately without external data files.
4. To inspect relationships, Power Query transformations, or exact DAX measure definitions, use **Model view**, **Transform data**, and the **Data** pane inside Power BI Desktop.


