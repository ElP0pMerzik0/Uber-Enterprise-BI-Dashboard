# Uber Operations & Financial Analytics

### Power BI Business Intelligence Solution

---

## Project Overview
This repository contains an end-to-end Power BI solution that transforms raw Uber ride logs into strategic operational insights. The project addresses core business challenges, including rider cancellation patterns, fleet utilization metrics, geographical demand hubs, and revenue conversion trends.

---

## Core Business Insights & Solved Problems

### 1. Operations & Performance Hub
* **Key Indicators:** Tracks Completed vs. Lost bookings, Total/Average distance, and twin quality metrics (Rider and Driver ratings).
* **Geospatial Density:** Maps out high-volume pickup and drop-off hubs to assist in efficient fleet distribution.

### 2. Financial Deep-Dive
* **Revenue Segments:** Breaks down gross earnings by Customer Profile, Vehicle Class, and Payment Channels.
* **Temporal Trends:** Identifies seasonal shifts and growth velocity across Monthly and Quarterly (QTR) views.

### 3. Fleet & User Cohorts
* **Asset Optimization:** Measures individual vehicle booking frequencies and percentage revenue contributions to optimize fleet expansion.
* **Churn Analytics:** Segments platform users into cohorts (First-time, Returning, Regular) and categorizes distinct cancellation reasons to tackle revenue leakage.

---

## Technical Stack & Engineering

* **Data Engineering (ETL):** Built clean data pipelines via Power Query to handle structural anomalies, normalize missing records, and standardize multi-format timestamps.
* **Modeling Architecture:** Organized the data layer using a high-performance **Star Schema** to eliminate redundant cross-filtering and optimize query speed.
* **Analytical Calculations:** Authored optimized DAX measures covering complex Time Intelligence (YTD, QoQ), dynamic distributions, and safe error-handling ratios.
* **Interface & UX:** Features a premium Dark Mode UI design system, equipped with a responsive, toggleable left filter panel for granular data slicing (Fiscal Year, Month, Operational Items).

---

## Dashboard Architecture
* **Home Page:** Master navigation matrix.
* **Overview Page:** Macro operational health and core volume metrics.
* **Vehicle Page:** Fleet performance and yield analysis.
* **Revenue Page:** Financial breakdown and processing logs.

---

## Implementation
1. Clone this repository to your local machine.
2. Open the `.pbix` file using Power BI Desktop.
3. Access the hidden navigation drawer on the left to interact with global report filters.

---
*Developed by Abanob (El P0p) — Data Analyst & Automation Engineer*
