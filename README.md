# Riven-Trisyn-1-Last-Mile-Delivery-Analytics

**Riven Trisyn — Portfolio Project 01**  
**Focus:** Transportation Analytics · Logistics Performance · Process Improvement  
**Current visualization:** Looker Studio

> **Project scope:** A four-page analytical dashboard exploring route efficiency, delivery service quality, driver activity, and opportunities for operational improvement. The transport cost analysis is a **hypothetical simulation**, not a record of realized savings.

## Explore the interactive dashboard

**[🚀 Open the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/96fb8f5b-a1be-4237-b289-82d7e3e9b122)**  
**[📄 View the four-page dashboard PDF](dashboards/looker-studio/Last-Mile-Delivery-Dashboard.pdf)**

The interactive Looker Studio report is the primary deliverable. The PDF and screenshots provide static documentation and a fallback if the live report is temporarily unavailable. Access to the live report depends on its sharing permissions.

## Project overview

Last-mile delivery requires balancing route efficiency, reliable arrival performance, and operating cost. This project organizes route- and stop-level performance indicators into a practical analytical view for identifying patterns, prioritizing investigations, and communicating potential improvement scenarios.

**Analytical questions**

- How many routes and delivery stops are represented, and what proportion of stops are late?
- How do planned and actual route distances compare?
- Where are route-sequence changes and late delivery patterns concentrated?
- Which routes warrant additional operational investigation?
- How would modeled transport costs change under hypothetical improvement assumptions?

## Dataset source & attribution

This portfolio project is based on the following openly published research dataset:

- **Dataset title:** [Last-mile delivery route deviations dataset: planned vs. actual routes](https://data.mendeley.com/datasets/kkwgfvmtxn/1)
- **Authors:** Anna Konovalenko, Lars Magnus Hvattum, and Kim Aleksander Hammer Iversen
- **Published:** 13 December 2024
- **Publisher / version:** Mendeley Data, Version 1
- **DOI:** [10.17632/kkwgfvmtxn.1](https://doi.org/10.17632/kkwgfvmtxn.1)
- **Original data file used for this project:** `routes_performance.xlsx`
- **Dataset license:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

**Suggested dataset citation:**

> Konovalenko, A., Hvattum, L. M., & Iversen, K. A. H. (2024). *Last-mile delivery route deviations dataset: planned vs. actual routes* (Version 1) [Dataset]. Mendeley Data. https://doi.org/10.17632/kkwgfvmtxn.1

**Adaptations and original contributions by Riven Trisyn:** This portfolio includes data preparation, derived performance indicators, aggregations, dashboard visualizations, operational interpretation, and proposed follow-up analyses based on the research dataset. The transport cost and savings scenarios are **additional hypothetical models created for this portfolio**, not costs, assumptions, or savings reported by the dataset authors.

**Attribution and license notice:** Credit for the underlying dataset belongs to the original authors. The source dataset is distributed under CC BY 4.0; the dashboard, calculations, interpretations, and presentation are adaptations/additions made for this portfolio. The authors of the original dataset are not presented as endorsing this analysis.

## Executive snapshot

The figures below are reproduced from the final dashboard export. They describe the analyzed dataset; they are not presented as results from a live production system.

| KPI | Dashboard value |
|---|---:|
| Total routes | **19,647** |
| Total delivery stops | **213,122** |
| Late delivery stops | **23,718** |
| Late delivery rate | **11.13%** |
| Routes with sequence changes | **76.69%** |
| Average planned route distance | **64.16 km** |
| Average actual route distance | **63.20 km** |
| Distance variance | **−1.50%** |
| Total drivers | **400** |

The stop-level late rate is approximately `23,718 / 213,122 = 11.13%` (rounded). The dashboard also reports **77.49% within-window** and **11.38% early-arrival** stop rates.

## Dashboard gallery — Looker Studio (four pages)

Explore the [interactive four-page Looker Studio report](https://datastudio.google.com/reporting/96fb8f5b-a1be-4237-b289-82d7e3e9b122). The screenshots below and the [dashboard PDF](dashboards/looker-studio/Last-Mile-Delivery-Dashboard.pdf) are static exports retained for reference.

### 1. Executive overview

A high-level view of route volume, delivery outcomes, sequence changes, distance variance, and late-delivery patterns across **Denmark** and **Norway**.

![Executive overview](dashboards/looker-studio/01-executive-overview.png)

### 2. Route efficiency & driver performance

Compares planned versus actual distance, distance variance by country, route-sequence changes, the top drivers by delivered stops, and the routes with the largest absolute distance deviations.

![Route efficiency and driver performance](dashboards/looker-studio/02-route-efficiency-driver-performance.png)

### 3. Service quality & continuous improvement

Examines early, within-window, and late arrivals; country-level time patterns; and routes with a high count or proportion of late stops for further investigation.

![Service quality and continuous improvement](dashboards/looker-studio/03-service-quality-continuous-improvement.png)

### 4. Transport cost & improvement simulation

Presents an **illustrative cost model** with an estimated cost breakdown, baseline-versus-improvement comparisons, route cost ranking, and scenario sensitivity.

![Transport cost and improvement simulation](dashboards/looker-studio/04-transport-cost-improvement-simulation.png)

## Key observations

1. **Delivery reliability:** The report records **23,718 late stops** (11.13% of stops). Country-level trend charts show variation over the displayed periods. Different patterns in absolute late-stop counts and late rates should be interpreted separately.
2. **Route execution:** The dashboard reports **76.69% of routes with sequence changes** and a **−1.50% overall distance variance**. These measures flag opportunities to study sequence adherence and route planning, but do not by themselves establish a root cause.
3. **Priority route review:** Some routes shown in the service-quality table have unusually high proportions of late stops. For example, **Route 10151** has **27 late stops out of 27** in the displayed data; such routes are candidates for deeper operational investigation.
4. **Hypothetical cost opportunity:** The modeled **10% improvement scenario** yields an estimated **IDR 7.51 million** savings, equivalent to about **0.15% of modeled baseline total cost**. A 10% scenario label should **not** be interpreted as a 10% reduction of the entire transport budget.

## Illustrative transport cost scenarios

*Currency: Indonesian rupiah (IDR). Amounts and rates are transcribed from the dashboard's hypothetical model.*

| Scenario | Estimated total cost | Potential savings vs. baseline | Potential saving rate |
|---|---:|---:|---:|
| Baseline (0%) | Rp 5,063,031,808.39 | Rp 0 | 0% |
| Improvement 5% | Rp 5,059,277,884.35 | Rp 3,753,924.04 | 0.07% |
| Improvement 10% | Rp 5,055,523,960.32 | Rp 7,507,848.08 | 0.15% |
| Improvement 15% | Rp 5,051,770,036.28 | Rp 11,261,772.12 | 0.22% |
| Improvement 20% | Rp 5,048,016,112.24 | Rp 15,015,696.15 | 0.30% |

**Important:** These are illustrative calculations based on hypothetical model assumptions. The dashboard does not establish actual operating expenditure, realized savings, an implemented intervention, or a causal effect.

## Potential operational follow-up

The dashboard supports a practical investigation sequence:

1. **Prioritize service exceptions** by late-stop count and late-stop rate, not by one metric alone.
2. **Review high-variance routes** against planning constraints and execution patterns.
3. **Segment by country and route** to distinguish rate changes from changes in delivery volume.
4. **Test improvement proposals against a stated baseline**, documenting assumptions before making claims about financial impact.
5. **Monitor after implementation** to evaluate whether service quality or costs actually improve.

These are **proposed next actions**, not interventions claimed to have been executed.

## Tools & future extensions

| Tool | Purpose | Status | Link |
|---|---|---|---|
| SQL | Data querying, transformation, and analysis | Completed — scripts not yet published | — |
| DBeaver | SQL development and query management | Completed | — |
| Microsoft Excel | Data processing and validation | Completed | — |
| Google Sheets | Spreadsheet analysis and data preparation | Completed | — |
| Looker Studio | Interactive dashboard development and visualization | Completed — four-page dashboard, PDF, and screenshots | [Explore live dashboard](https://datastudio.google.com/reporting/96fb8f5b-a1be-4237-b289-82d7e3e9b122) |
| Metabase | Additional data visualization | Planned | — |
| Power BI | Additional data visualization | Optional future extension | — |
| Public transformation scripts / reproducible dataset | Share documented processing steps and reproducibility materials | Not included in this release | — |

**Technical workflow:** SQL and DBeaver were used for querying and transforming the data; Microsoft Excel and Google Sheets supported spreadsheet processing and validation; Looker Studio was used to build the interactive report. Transformation scripts and working spreadsheets are not included in this public release, so the repository currently documents the analytical results rather than a fully reproducible pipeline.

The repository is organized around the **business problem**, not a single visualization tool. Additional implementations can be added under `dashboards/` without creating a different project for the same analytical case.

## Scope and interpretation notes

- **Current scope:** The report covers Denmark and Norway, consistent with the original research dataset. The original dataset, its authors, publication date, DOI, and CC BY 4.0 license are credited above. The dataset publication date is not treated as the date on which delivery events occurred.
- **Interactive and static views:** The Looker Studio report is linked for interactive exploration (subject to report-sharing permissions). The PDF and four screenshots are static exports in this repository; the underlying records are not provided here.
- **Definitions:** KPI labels follow the dashboard. Detailed calculation logic, schema, and transformation lineage should be published only when the source methodology is available for documentation.
- **No causal claim:** Correlations between sequence changes, distance variation, and late deliveries are investigation leads, not proof that one caused another.
- **Cost modeling:** All fuel, trip-cost, and savings figures should be read as **hypothetical estimates**. They are not realized operational results.
- **Data sharing:** This initial public version contains the dashboard exports and documentation, not a copy of the raw workbook. Any future dataset or scripts should preserve attribution and change notices, and be reviewed for privacy and appropriate publication scope before release.

## Repository structure

```text
Riven-Trisyn-1-Last-Mile-Delivery-Analytics/
├── README.md
└── dashboards/
    └── looker-studio/
        ├── 01-executive-overview.png
        ├── 02-route-efficiency-driver-performance.png
        ├── 03-service-quality-continuous-improvement.png
        ├── 04-transport-cost-improvement-simulation.png
        └── Last-Mile-Delivery-Dashboard.pdf
```

---

**Created by Riven Trisyn**  
*Business · Operations · Data Analytics · Continuous Improvement*
