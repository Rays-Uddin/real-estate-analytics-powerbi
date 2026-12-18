# 🏢 Real Estate Sales and Operations Analytics

![Power BI](https://custom-icon-badges.demolab.com/badge/Power%20BI-F1C912?logo=power-bi&logoColor=fff)

## 📌 Project Overview
An end-to-end Business Intelligence and data modeling solution built in **Power BI**. Starting from a raw, normalized **OLTP** real estate dataset (1M total records across operational tables), this project transforms and models the data via **Power Query** into an **OLAP Star Schema** semantic model to analyze 50,122 core property transactions.

The solution separates executive monitoring from deep-dive exploration:
1. **Multi-Page Interactive Report:** A 4-page analytical deep-dive (**Overview**, **Analytics**, **Operations**, and **Details**) enabling dynamic slicing, toggleable time intelligence, and granular detail page.
2. **Power BI Service Dashboard:** A single-screen, at-a-glance executive command center pinning the most critical KPIs and macro trends across report pages.

---

## 🎥 Interactive Report Walkthrough
![Report Walkthrough](./images/Report_Walkthrough.gif)

---

## 📑 Table of Contents
- [1. Multi-Page Interactive Report](#-1-multi-page-interactive-report)
- [2. Power BI Dashboard (Executive View)](#-2-power-bi-dashboard-executive-view)
- [Key Insights from the Data](#-key-insights-from-the-data)
- [Technical & DAX Highlights](#-technical--dax-highlights)
- [How to Explore This Project](#-how-to-explore-this-project)

---

## 📊 1. Multi-Page Interactive Report

### Page 1: **Overview (Executive Summary)**
- Interactive version of core KPIs paired with Regional Revenue Bar-Chart, Property Type/Category Custom Bar/combo chart and top-performer leaderboards using conditional data bars: **Top 5 Clients**, **Top 5 Agents** (with market share %), and **Top 5 Suburbs** (*Gregoryview* at $832M, *Lake Samantha* at $779M).

### Page 2: **Analytics (Growth & Pricing Dynamics)**
- **Dynamic Time-Intelligence Toggles:** Bookmark and Field Parameter-driven buttons allowing users to switch between **Monthly / Weekly** granularity and **MoM / WoW / YTD** growth calculations.
- **Suburb Pricing & Property Type:** Scatter plot analyzing Suburb Revenue vs. Median Price across property categories (sized by Cancelled Deals) to uncover high-value anomalies with more risk of *Deal Fallout*.

### Page 3: **Operations (Pipeline & Deal Velocity)**
- **Cycle Time and Pipeline Tracking:** Monitors operational efficiency via **Avg Time to Close Deals (16.0 Days)** with **Pending Deals Card** paired with quarterly line chart for identifying trends of pending transactions, Scatter Plot for tracking pending deals w.r.t Revenue Suburbs.
- **Bottleneck & Risk Tables:** Ranks the **Top 20 Suburbs by Pending Value** (led by *Lake Samantha* at **$70.60M** across 29 pending deals) alongside the **Lowest-Conversion Properties (Bottom 20)** at 33.33%.

### Page 4: **Details (Drill-Through Granular Matrix)**
- Hidden drill-through page accessible via **Detail** action button on operational visuals, displaying suburb-level transaction counts, revenue, pipeline values, conversion/cancellation rates, active agents, client counts, latest transaction dates and outlier property flags.

---

##  📶 2. Power BI Dashboard (Executive View)
![Real Estate Dashboard](./images/Dashboard.png)

Pinned directly from the underlying report pages into a unified **Power BI Service Dashboard** for C-suite and leadership monitoring:
- **Top-Line Financial & Volume KPIs:** Total Value (**$112.77bn** | Avg Listing Price **$2.25M** | Price Spread **$1.01M**), Total Revenue (**$101.79bn** | Lost Revenue **$5.43bn**), Pipeline Pending Value (**$5.54bn** | Avg Pending Value **$2.26M**), Total Transactions (**50,122**), Closed Deals (**45,224**), Pending Deals (**2,455**), and Cancelled Deals (**2,443**).
- **Macro Market Distribution:** Regional revenue split (*Sydney Metro*, *Central Coast*, *Hunter Region*, *Blue Mountains*), Property Category share (**Residential leading at 40.08%**), and Revenue vs. Transaction volume by Property Type.
- **Growth & Pipeline Trajectory:** Month-over-Month Sales Growth % paired with multi-quarter Total Value vs. Revenue, Pending, and Lost Revenue trends (`FY 2023-24` to `FY 2025-26`).

---

## 💡 Key Insights from the Data
- **Residential Dominance:** Residential properties generate **40.08% ($40.80bn)** of total revenue, outperforming Commercial (20.02%), Industrial (20.03%), and Land (19.87%).
- **Cancellation Risks:** Although Residential properties generate higher revenue, it has the most cancelled deals as compared to other Categories (`Analytics page Scatter Chart`).
- **Strong Deal Conversion:** Across 50,122 transactions, the organization achieves a **90.23% conversion rate** with a rapid **16.0-day** average closing cycle.
- **High-Value Pipeline Concentration:** *Lake Samantha* holds **$70.60M** in active pending deals (86.58% closed rate), making it the highest-priority market for pipeline conversion.

---

## 🔢 Technical & DAX Highlights
- **Semantic Model and DAX Optimization:** Built a one-to-many (`1:*`) *Star-Schema* Semantic Model with fact and dimension tables, paired with optimized *DAX* measures, calculated columns, and calculated tables for better performance.
- **Dashboard vs. Report Architecture:** Leveraged Power BI Service pinboards for zero-latency executive consumption while maintaining rich cross-filtering and drill-through capabilities in the underlying `.pbix` report.
- **Synced Slicers & Performance Optimization:** Global `Region`, `Category`, and `Date` slicers paired with **Apply All** and **Clear All** buttons to prevent unnecessary query firing.
- **Custom Financial Calendar (`FY`):** Built custom fiscal year and quarter hierarchies (`Q1–Q4 FY 2023-24` through `FY 2025-26`) for accurate period-over-period comparisons.

---

## 🚀 How to Explore This Project
1. View the static [**Report pdf**](/report/Real_Estate_Analytics_Report_DOC.pdf).
2. Download the `.pbix` file from this repository and open it in **Microsoft Power BI Desktop**.
3. Use the left-hand navigation rail to switch between **Overview**, **Analytics**, and **Operations**.
