# BuildWise: Philippine Residential Construction Cost & Duration EDA

**Capstone Project — Exploratory Data Analysis & Data Preparation Phase**

BuildWise is a preliminary construction cost and schedule estimation tool designed for small-to-medium contractors and builders in the Philippines. This repository contains the Exploratory Data Analysis (EDA) and data preparation workflow for small residential projects (*Single-Detached House*, *Townhouse*, and *Duplex*) in Philippine Pesos (PHP).

---

## Executive Summary

* Filtered 1,000 synthetic Philippine residential project records down to **806 small residential records** by removing *Low-Rise Apartment* and *Residential Condominium* rows so the analysis focuses on small residential builds.
* Identified `finish_tier` (*Low-Cost*, *Mid-Range*, *High-End*) and `project_scope` (*New Complete Construction*, *Turnkey Construction with Basic Site Works*, *House Extension or Additional Floor*, *Shell and Core*, *Major Renovation or Fit-Out*) as the primary drivers of unit cost per square meter.
* Calibrated project durations around small-contractor crew sizes and sequential workflows rather than large developer crews.
* Verified no duplicate `(project_id, estimated_total_cost_php)` records, inspected category balance and zero-count storey/type combinations, reviewed top floor-area and cost-per-sqm entries, and dropped temporary EDA columns prior to downstream modeling.

---

## Data Source
* Download here: https://github.com/dustinbillones-gif/ph-residential-construction-eda/blob/main/BuildWise_Philippine_Residential_Projects-v2.csv

* **Input Dataset:** `BuildWise_Philippine_Residential_Projects-v2.csv` (1,000 synthetic Philippine residential construction records generated with seed `42` and schedule values updated with seed `108` for small-contractor crew capacity), narrowed to **806 rows** covering *Single-Detached House*, *Townhouse*, and *Duplex* builds.
* **Reference & Modeling Basis:** Regional cost multipliers and baseline construction rates are benchmark-calibrated around Philippine construction references—including Philippine Statistics Authority (PSA) construction statistics and materials price indices, DPWH Construction Materials Price Data (CMPD), and DOLE/NWPC regional wage spreads—combined with explicit synthetic modeling assumptions and controlled random variance.
* **Scope & Academic Honesty:** All records are synthetic benchmark-calibrated data built for capstone prototyping and preliminary planning; they do not represent actual completed projects nor replace a formal Bill of Quantities (BOQ), engineering plans, or contractor quotations.

---

## Business Questions

* **Cost Drivers:** Which project attributes (`finish_tier`, `project_scope`, `structure_type`, `project_type`, `province`, `number_of_storeys`) explain the most variation in cost per square meter (`estimated_cost_per_sqm_php`), and how do finish tier and project scope interact?
* **Scale & Schedule Behavior:** How does `floor_area_sqm` relate to unit cost (`estimated_cost_per_sqm_php`), total cost (`estimated_total_cost_php`), and build timeline (`estimated_duration_weeks`) for smaller contractor teams?
* **Location Effects:** Do cost differences across provinces reflect genuine location effects after controlling for `finish_tier` and `project_scope`, or are they driven by project mix and small sample counts?
* **Data & Model Readiness:** Are there duplicate records, underrepresented categories (<30 rows), impossible or unseen type/storey/structure combinations, or extreme outliers that should inform input validation and regression modeling?

---

## Insights

* **Finish Tier & Scope Lead Unit Cost:** `finish_tier` and `project_scope` account for the largest shares of `log_cost_per_sqm` variation, with *High-End* builds and full/turnkey scopes commanding higher unit rates than *Low-Cost* tiers or partial scopes like *Shell and Core* and *Major Renovation or Fit-Out*.
* **Area Drives Total Cost & Duration:** While unit cost per square meter clusters strongly by finish tier and scope, larger `floor_area_sqm` drives higher `estimated_total_cost_php` and longer `estimated_duration_weeks`, with full scopes taking longer than partial work.
* **Controlling for Mix Clarifies Province Gaps:** Comparing provinces on residuals after removing `finish_tier` and `project_scope` helps separate true regional cost differences from finish/scope mix skew, while highlighting where small project counts require caution.
* **Guardrails & Clean Pipeline:** Checking category counts (flagging groups under 30 rows) and zero-count combinations (such as unseen `project_type` and `number_of_storeys` pairings) helps prevent invalid app inputs, while dropping `resid_after_tier_scope` and `log_cost_per_sqm` keeps helper columns out of model inputs.
```[cite: 3, 4]
