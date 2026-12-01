# Riven-Trisyn-1-Last-Mile-Delivery-Analytics

**Riven Trisyn — Portfolio Project 01**  
**Focus:** Transportation Analytics · Logistics Performance · Process Improvement  
**Current visualization:** Looker Studio

> **Project scope:** A four-page analytical dashboard exploring route efficiency, delivery service quality, driver activity, and opportunities for operational improvement. The transport cost analysis is a **hypothetical simulation**, not a record of realized savings.

## Project overview

Last-mile delivery requires balancing route efficiency, reliable arrival performance, and operating cost. This project organizes route- and stop-level performance indicators into a practical analytical view for identifying patterns, prioritizing investigations, and communicating potential improvement scenarios.

**Analytical questions**

- How many routes and delivery stops are represented, and what proportion of stops are late?
- How do planned and actual route distances compare?
- Where are route-sequence changes and late delivery patterns concentrated?
- Which routes warrant additional operational investigation?
- How would modeled transport costs change under hypothetical improvement assumptions?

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

## Interactive dashboard — static export

The current public deliverable is a **static PDF export** of the four-page Looker Studio report. Screenshots are included below for convenient viewing on GitHub; a live interactive report link can be added later if public access is enabled.

**[View all four dashboard pages (PDF)](dashboards/looker-studio/Last-Mile-Delivery-Dashboard.pdf)**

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

**Important:** These are illustrative calculations based on model assumptions. The PDF does not establish actual operating expenditure, actual savings, an implemented intervention, or a causal effect.

## Potential operational follow-up

The dashboard supports a practical investigation sequence:

1. **Prioritize service exceptions** by late-stop count and late-stop rate, not by one metric alone.
2. **Review high-variance routes** against planning constraints and execution patterns.
3. **Segment by country and route** to distinguish rate changes from changes in delivery volume.
4. **Test improvement proposals against a stated baseline**, documenting assumptions before making claims about financial impact.
5. **Monitor after implementation** to evaluate whether service quality or costs actually improve.

These are **proposed next actions**, not interventions claimed to have been executed.

## Tools & future extensions

| Area | Status |
|---|---|
| Looker Studio dashboard | ✅ Completed — four-page PDF and screenshots included |
| Metabase visualization | Planned extension |
| Power BI visualization | Optional planned extension |
| Public data-transformation scripts / reproducible dataset | Not included in this initial public release |

The repository is organized around the **business problem**, not a single visualization tool. Additional implementations can be added under `dashboards/` without creating a different project for the same analytical case.

## Scope and interpretation notes

- **Current scope:** The exported report displays observations for Denmark and Norway. The export does not specify a verified original data source, collection dates, or data-usage license, so none are asserted here.
- **Static report:** Figures are taken from a downloaded dashboard PDF; interactive filters and underlying records are not provided in this repository.
- **Definitions:** KPI labels follow the dashboard. Detailed calculation logic, schema, and transformation lineage should be published only when the source methodology is available for documentation.
- **No causal claim:** Correlations between sequence changes, distance variation, and late deliveries are investigation leads, not proof that one caused another.
- **Cost modeling:** All fuel, trip-cost, and savings figures should be read as **hypothetical estimates**. They are not realized operational results.
- **Data sharing:** The initial public version contains only the dashboard export and this documentation. Any future dataset or scripts must be checked for redistribution rights, confidentiality, and personal information before publication.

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
