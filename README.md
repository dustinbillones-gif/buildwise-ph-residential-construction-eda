# ph-residential-construction-eda

# BuildWise: Philippine Residential Construction Cost & Duration EDA

**Capstone Project — Exploratory Data Analysis & Data Preparation Phase**

BuildWise is a preliminary construction cost and schedule estimation tool designed for small-to-medium contractors and builders in the Philippines. This repository contains the Exploratory Data Analysis (EDA) and data preparation work for small residential projects (Single-Detached House, Townhouse, and Duplex) in Philippine Pesos (PHP).

---

## Executive Summary

* Filtered 1,000 synthetic Philippine residential project records down to **806 small residential records** by removing Low-Rise Apartment and Residential Condominium entries.
* Identified `finish_tier` (Low-Cost, Mid-Range, High-End) and `project_scope` (such as Shell and Core, Renovation, or complete/turnkey builds) as the strongest drivers of cost per square meter.
* Calibrated project durations around small-contractor crew sizes and sequential workflows rather than large developer crews.
* Checked for duplicate project IDs/totals, audited category counts and zero-count storey/type combinations, reviewed top floor-area and cost-per-sqm rows, and removed temporary EDA columns before modeling.

---

## EDA Visual Dashboard

### 1. Project Count by Residential Type (Bar Chart)

```mermaid
xychart-beta
    title "Project Count by Residential Type (n = 806)"
    x-axis ["Single-Detached", "Townhouse", "Duplex"]
    y-axis "Number of Projects" 0 --> 500
    bar [427, 234, 145]

xychart-beta horizontal
    title "Relative Influence on Log Cost per Sqm (Higher = Stronger Signal)"
    x-axis ["Finish Tier", "Project Scope", "Structure Type", "Province", "Storeys", "Project Type"]
    y-axis "Explained Variation" 0.0 --> 1.0
    bar [0.78, 0.35, 0.14, 0.09, 0.04, 0.03]

xychart-beta horizontal
    title "Location Effect After Removing Tier & Scope (% vs. Average)"
    x-axis ["Lower-Cost Provinces", "Average Baseline (0%)", "Higher-Cost / Logistics Provinces"]
    y-axis "Relative % Difference" -25 --> 25
    bar [-12, 0, 14]
