


# NexaTel Customer Retention Intelligence Dashboard

An interactive Power BI dashboard analyzing customer churn, retention drivers, service operations, regional/network performance, and prioritized account review queues for **NexaTel** as of **31 March 2026**.

- **Author:** Gurjot
- **Reporting Date:** 31 March 2026
- **Primary File:** [`Phase5_PowerBI_Dashboard_Gurjot.pbix`](./Phase5_PowerBI_Dashboard_Gurjot.pbix) (~3.84 MB)

---

## Project Contents

| File | Description |
| :--- | :--- |
| `Phase5_PowerBI_Dashboard_Gurjot.pbix` | Power BI workbook containing the embedded semantic data model (`DataModel`), custom theme, canvas assets, and 6-page PBIR report definition. |
| `README.md` | Project documentation, page guide, data model overview, and methodological caveats. |

> **Note:** Source extracts and data-refresh pipelines are not included in this repository. All modeled data is embedded directly inside the `.pbix` file.

---

## Report Pages

All pages share a **1600 × 960 px** (`FitToPage`) layout with consistent left/top navigation, **Product / Region / Segment** slicers, 8 KPI cards, a dynamic **Recommended actions** panel, and a footer.

| Page | Tab Label | Purpose & Key Visuals |
| :--- | :--- | :--- |
| **Overview** | `Overview` | Executive summary with KPIs (March churn `<2.1%` target, active customers, recurring charges, March retention, charge ARPU, departure run-rate, historical churn, March new accounts), opening-base churn trend, recurring charge trend (INR lakh), active customer mix by segment, cumulative historical status donut, coverage note, and dynamic overview insights. |
| **Drivers** | `Drivers` | Churn driver analysis comparing monthly vs. annual plans, 0–3m tenure churn, Mass segment churn, and within-product Fiber splits. Includes segment churn vs. target, March churn by tenure (`1 March` anchor), billing cycle within product (highlighting where Fiber reverses the pooled result), and a March joint-cells table. |
| **Service** | `Service` | Support and contract renewal operations covering Resolved FCR (`>78%` assumed target), resolved vs. unresolved valid tickets, all-ticket closure ratio, mean resolution hours (`<24h` provisional target), contract renewals (`>88%`), contracts due, and active renewal checks (`<=60d`). Includes open service record age bands, due contract status, FCR vs. all-ticket closure comparison, and unresolved ticket status donut. |
| **Regions** | `Regions` | Geographic and network-quality breakdown featuring regional March churn (drillable: **Region → State → City**), monthly churn by region (**April 2025–March 2026**), extra opening losses (March minus February), and prior drop-call bands (`>4%` vs. `<=4%`) vs. March churn outcome. |
| **Retention** | `Retention` | Actionable retention planning with a tenure-first **First-review list** (pre-filtered to `First review (top 10%)`), recent cohort retention matrix (acquired **2023+**, mature 3m/6m/12m horizons with eligible *n*), latest mature campaign contact response mix, and plan migration catalogue-price direction. |
| **Customer detail** | `Customer detail` *(internal: `Details`)* | **Drill-through page** bound to `Customers[Segment]`. Shows retention KPIs, a **Back to source** button, selected customer account details (plan, billing cycle, review rank, retention investigation, service action), and renewal verification queue (expired and due within 60 days). |

---

## Navigation & Interactivity

- **Page Navigation:** Use the navigation buttons across the top 5 main pages (`Overview`, `Drivers`, `Service`, `Regions`, `Retention`). In Power BI Desktop edit mode, hold **`Ctrl + Click`** on navigation buttons.
- **Slicers (per page):** Filter by `Products[Product]`, `Customers[Region]`, and `Customers[Segment]`. *(Note: slicers are configured independently per page.)*
- **Drill-Through:** Right-click a segment (e.g., on the **Active customer mix** chart) and select **Drill through → Customer detail** to preserve source segment and filter context.
- **Regional Drill-Down:** On the **Regions** page, the regional March churn bar chart supports hierarchy drill-down from `Region` → `State` → `City`.
- **Summarized Export:** Report export mode is set to `AllowSummarized`.

---

## Data Model Overview

The semantic model diagram defines **15 tables**:

| Table | Role in Report |
| :--- | :--- |
| `Customers` | Customer dimension (`Customer ID`, `Segment`, `Region`, `State`, `City`, `Cohort year`). |
| `Products` | Product dimension (`Product`). |
| `Months` | Time axis (`Month`) for monthly churn and recurring charge trends. |
| `CustomerMonth` | Monthly customer-level cohort history (`Billing cycle`, `Tenure at start`). |
| `Current` | Current account snapshot (`Status`, `Plan`, `Billing cycle`, `Review tier`, `Review rank`, `Review tenure months`, `Retention investigation`, `Service action`). |
| `Cohorts` | Recent cohort retention horizons (`Horizon months`). |
| `Contracts` | Contract renewal status (`Status`). |
| `RenewalQueue` | Expired and upcoming (`<=60d`) renewal checks (`Contract ID`, `Days to due`, `Renewal action`, `Status`). |
| `Support` | Support ticket records (`Status`). |
| `ServiceQueue` | Open service records (`Age band`). |
| `ServiceDefinitions` | Service metric definitions (`Measure`) for comparing FCR vs. all-ticket closure. |
| `Signals` | Network quality indicators (`Network band` for drop-call rate bands). |
| `Campaigns` | Retention campaign contact outcomes (`Response`). |
| `Migration` | Plan migration catalogue-price direction (`Migration`). |
| `Metrics` | Dedicated measures table — **68 distinct measures** are referenced across report visuals (KPIs, formatted display values, trends, cohort retention, service rates, and dynamic page-level insight text). |

---

## Design & Technical Metadata

- **PBIX Version:** `1.32` (`CreatedFrom: Cloud`, release `2026.09`)
- **Report Definition:** Power BI Enhanced Report Format (PBIR), version `2.0.0` (report schema `3.3.0`)
- **Base Theme:** `CY24SU06`
- **Custom Theme:** `NexaTelCorrectedV1.json`
  - **Data palette:** `#0768B8`, `#16A6D5`, `#6536B5`, `#00A57C` (good), `#F36A75` (bad), `#829BAF`, `#E3A231` (neutral)
  - **Typography:** `Segoe UI` / `Segoe UI Semibold` (`#192D46` primary text, `#596E85` labels)
- **Background Assets:** Six embedded page-specific canvas images (`OverviewCorrectedCanvas.png`, `DriversCorrectedCanvas.png`, `ServiceCorrectedCanvas.png`, `RegionsCorrectedCanvas.png`, `RetentionCorrectedCanvas.png`, `DetailsCorrectedCanvas.png`).

---

## Methodological Notes & Caveats

These caveats are embedded directly inside the dashboard and should be kept in mind when interpreting results:

- **Observational Associations:** Relationships (e.g., billing cycle, tenure, drop-call rate) indicate associations rather than proven causation.
- **Charge Proxies:** Recurring charges, ARPU, and departure run-rates are monthly charge proxies, not realized revenue or confirmed financial loss.
- **Product & Segment Scope:** Product reflects the plan at month start for churn, and the source snapshot primary product for service and cohort visuals. Segment is a snapshot attribute.
- **Acquisition Cutoff:** Source acquisition data stops on **1 March 2026**, which is noted on the **March new accounts** KPI and **Recurring charge trend**.
- **Historical vs. Monthly Status:** The **Historical status** donut on `Overview` is cumulative, not a monthly snapshot.
- **Service Targets & Denominators:** Resolved FCR (`>78%`) is marked as an assumed target and mean resolution hours (`<24h`) as provisional. Resolved FCR and all-ticket closure use different denominators.
- **Global Review Ranking:** `Review rank` identifies the global top 10% tenure-first subset (`First review (top 10%)`); applying page filters does not recompute review capacity.
- **Operational Verification:** Service records and unconfirmed `Active` due contracts should be verified before customer outreach.

---

## How to Open

1. Install **Power BI Desktop** (a recent release supporting PBIR report format `2.0.0` / CY24SU06+ is recommended).
2. Open `Phase5_PowerBI_Dashboard_Gurjot.pbix`.
3. Explore from the **Overview** page using the navigation buttons (`Ctrl + Click` in edit mode) and slicers.

