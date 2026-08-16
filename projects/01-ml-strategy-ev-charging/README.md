# Project 01 · Machine Learning Strategy for EV Charging

## Executive premise

A fictional national fuel-and-convenience operator needs to decide where, when, and how much EV charging capacity to install. The proposed system replaces spreadsheet-based planning with station-level forecasts for charging sessions and energy demand 12, 24, and 36 months ahead.

![First page of the branded EV charging machine-learning project brief](preview.png)

## Business goal

Prioritize charging investments that capture demand while reducing underused ports, customer turn-aways, and avoidable capital expense. The brief proposes measurable pilot targets, including improved forecast accuracy, stronger contribution margin per port, fewer underutilized installations, and a positive three-year benefit-to-cost ratio.

## Proposed system

The planning dashboard ranks sites as **invest now**, **stage design**, **monitor**, or **defer**. Recommendations include demand forecasts, prediction ranges, port counts, charger types, installation timing, economics, grid constraints, data-quality warnings, and a visible human-review status.

The recommended machine-learning problem type is **forecasting**. Inputs combine internal charging sessions, uptime, maintenance, site economics, and queue signals with external EV registrations, traffic, commuting patterns, competing charger supply, electricity costs, weather, and community-access indicators.

## Responsible implementation

- No recommendation automatically authorizes capital spending.
- Confidence ranges and staged investment limit the impact of forecast error.
- Outages, queues, and turn-aways prevent suppressed access from being mislabeled as low demand.
- Slice testing and community-access indicators help identify geographic and demographic disparities.
- Human reviewers from operations, finance, utilities, accessibility, and affected communities retain decision authority.

## Files

- [Read the PDF](Jamaal_Davis_EV_Charging_ML_Project_Brief.pdf)
- [Download the editable Word document](Jamaal_Davis_EV_Charging_ML_Project_Brief.docx)

The full brief contains the business case, system outputs, data specification, model rationale, performance gates, alternatives analysis, risk register, ROI assumptions, and source citations.
