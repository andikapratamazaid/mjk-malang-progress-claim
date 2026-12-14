# Malang Boiler Building Progress Claim Analytics — PT Modern Jaya Konstruksi

**Power BI progress claim control for a boiler building in Malang: earned weight,
critical steel items, weight concentration, and claim readiness.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Progress%20Claim%20BoQ-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![Approach](https://img.shields.io/badge/Approach-Data--Driven-00ADEE)

> A progress claim document is a control system in disguise: every item carries a
> weight, a quantity, and a progress percentage. This project reads Claim II of a
> boiler building and turns it into decisions.

## Headline insight

| Group | Weight | Earned | Completion |
|---|---|---|---|
| Structure | 93.5% | 58.1 pts | 62% |
| Architecture | 4.7% | 1.5 pts | 32% |
| Preparation | 1.8% | 0.4 pts | 25% |
| **Total** | **100%** | **60.0 pts** | **60%** |

115 items: 35 completed, 28 in progress, 52 not started. One item carries the claim:
beam B5 WF 600 at 29.8% weight and 79% complete.

## Charts

![Group earned](01_group_earned.png)

![Critical items](02_critical_items.png)

![Status](03_status.png)

## Dashboard pages

| Page | Contents |
|---|---|
| Claim Summary | KPI cards, earned weight by group |
| Critical Items | Item table with weight and progress |

## DAX measures

Total Items, Earned Weight %, Total Weight %, Completed Items, Not Started Items, Groups.

## Decisions supported

- Finish beam B5 erection as the critical path and Claim III milestone.
- Lock roof steel fabrication and delivery before the plan ramp.
- Prepare the claim-ready item list with supporting documents.
- Give every not-started item an explicit start date.

## Repository structure

README, report PDF, workbook, CSV datasets, chart images, slides, and the Power BI
project in `powerbi-dashboard.zip` on GitHub, or the `powerbi` folder locally.

## How to run

Unzip the dashboard, enable PBIP and PBIR preview features in Power BI Desktop,
and open the `.pbip` file. Data is embedded in the semantic model.

## Data honesty note

Source is the Progress Claim II BoQ document for a boiler building project in
Malang, East Java. Client and contractor names and rupiah values are anonymized
for publication. Quantities, weights, and progress percentages are as reported.
Palette sampled from the PT MJK logo: blue #11648A, magenta #EB008B, sky #00ADEE.
