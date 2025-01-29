# Swiggy Performance Analysis

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=flat&logo=pandas&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

> **End-to-end delivery performance analytics on 45,584 orders** — uncovering operational bottlenecks, customer behavior patterns, and profitability drivers across India's leading food delivery network.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Dataset Overview](#dataset-overview)
- [Project Architecture](#project-architecture)
- [Dashboard](#dashboard)
- [Data Cleaning & Engineering](#data-cleaning--engineering)
- [Key Business Insights](#key-business-insights)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Conclusion](#conclusion)

---

## Problem Statement

Swiggy processes millions of orders daily across hundreds of cities. Without structured analytics, critical operational questions go unanswered:

- **Why do delivery times spike** in certain cities or time windows?
- **Where are we losing money?** Which order types, distances, or discount brackets erode margins?
- **Who are our most valuable customers?** What cuisines, payment methods, and cities drive the most revenue?
- **How do weather and traffic conditions impact SLA compliance?**
- **What is the true cost** of running long-distance deliveries vs. the revenue they generate?

This project replicates the analytical workflows used inside food-delivery companies — end-to-end, from raw data wrangling to executive dashboards — to answer these questions with data.

---

## Dataset Overview

| Attribute | Detail |
|-----------|--------|
| **Total Records** | 45,584 delivery orders |
| **Total Features** | 34 columns |
| **Missing Data** | 9 columns with missing values (< 7% each) |
| **Geographies** | Metropolitan, Urban, Semi-Urban cities across India |
| **Order Types** | Snacks, Biryani, Desserts, Chinese, Continental, Street Food, Beverages, North Indian, Italian |

### Key Column Groups

| Group | Columns |
|-------|---------|
| **Rider Metrics** | `Delivery_person_Age`, `Delivery_person_Ratings`, `Delivery_person_ID` |
| **External Factors** | `Weather_conditions`, `Road_traffic_density`, `Festival` |
| **Operational** | `Distance_km`, `Delivery_Cost`, `Time_taken (min)`, `Type_of_vehicle`, `multiple_deliveries` |
| **Financial** | `Order_Price`, `Discount_pct`, `Final_Amount`, `Commission_pct`, `Platform_Revenue`, `Profit` |
| **Customer** | `Customer_ID`, `Customer_Age`, `Cuisine`, `Payment_Method`, `City` |
| **Geo** | `Restaurant_latitude/longitude`, `Delivery_location_latitude/longitude` |

---

## Project Architecture

```
Raw Dataset (45,584 orders, 34 features)
          |
          v
+--------------------------+
|  Python  (Pandas/NumPy)  |  Null imputation - Outlier treatment
|  Data Wrangling          |  Type conversion - Feature engineering
|  swiggy_data_cleaning    |  Export cleaned CSV
+--------------------------+
          |
          v
+--------------------------+
|  Microsoft Excel         |  Pivot validation - Secondary checks
|  Quality Assurance       |  Cross-tab verification
+--------------------------+
          |
          v
+--------------------------+
|  Power BI Desktop        |  Data model + relationships
|  DAX + Dashboarding      |  KPI measures + 4-page report
+--------------------------+
          |
          v
   Executive Dashboards + Actionable Business Insights
```

---

## Dashboard

### Executive Overview
Tracks total orders, delivered percentage, cancellation rate, revenue, average delivery time, and city-wise demand trends.

<img width="1301" height="728" alt="Executive Overview" src="https://github.com/user-attachments/assets/7726f02a-fbb9-4be2-916e-cb0f29e9b452" />

---

### Delivery Operations Efficiency
Analyses the impact of traffic density, weather conditions, vehicle type, and distance on delivery SLA.

<img width="1302" height="727" alt="Delivery Operations" src="https://github.com/user-attachments/assets/cf88deb0-51d4-4eaa-b37f-f7cb7ff7e57f" />

---

### Customer Analytics & Behaviour
Segments customers by age group, preferred cuisines, payment methods, and city-type ordering patterns.

<img width="1300" height="727" alt="Customer Analytics" src="https://github.com/user-attachments/assets/56b1a146-9e0b-445f-8f41-b84ae3f9e26e" />

---

### Profitability & Finance
Breaks down revenue vs. cost vs. profit, discount impact on margins, loss-making order identification, and profit by cuisine and city.

<img width="1297" height="728" alt="Profitability & Finance" src="https://github.com/user-attachments/assets/6a47d90d-7487-484a-9657-de25f43ea85a" />

---

## Dashboard Pages

| Page | Title | KPIs and Visuals |
|------|-------|----------------|
| **1** | Executive Overview | Total orders - Delivered % - Cancellation rate - Revenue - Avg delivery time - Top cities - Hourly demand |
| **2** | Delivery Operations Efficiency | Traffic impact - Weather delay analysis - Vehicle type performance - Distance vs time heatmap - Delay root causes |
| **3** | Customer Analytics | Age-group segmentation - Cuisine preference ranking - Payment method share - City-type behavioral split |
| **4** | Profitability & Finance | Revenue-cost-profit waterfall - Discount-margin correlation - Loss-order identification - Profitability by cuisine and city |

---

## Data Cleaning & Engineering

### Missing Value Treatment

| Column | Missing Count | Missing % | Strategy Applied |
|--------|--------------|-----------|-----------------|
| `Delivery_person_Age` | 1,854 | 4.07% | Mean imputation → 30 yrs |
| `Delivery_person_Ratings` | 1,908 | 4.19% | Mean imputation → 4.6 |
| `Time_Orderd` | 1,731 | 3.80% | Forward fill |
| `Weather_conditions` | 616 | 1.35% | Mode imputation → Fog |
| `Road_traffic_density` | 601 | 1.32% | Mode imputation → Low |
| `multiple_deliveries` | 993 | 2.18% | Mean imputation → 1.0 |
| `Festival` | 228 | 0.50% | Mode imputation → No |
| `City` | 1,200 | 2.63% | Mode imputation → Metropolitian |
| `Order_Prep_Time_min` | 2,992 | 6.56% | Mode imputation → 10 min |

> All missing rates are below 7%, making imputation a statistically valid strategy that preserves the full 45,584 sample without biasing population distributions.

### Outlier Detection & Treatment

| Column | Issue Found | Action Taken |
|--------|-------------|-------------|
| `Distance_km` | Values > 500 km (GPS artifacts) | Capped at IQR x 3-sigma boundary |
| `Order_Prep_Time_min` | Epoch-time artifacts (~10^8 range) | Flagged and excluded from aggregations |
| `Delivery_Cost` | Extreme values misaligned with distance | Validated against distance-cost regression |

### Feature Engineering

| New Feature | Formula | Business Meaning |
|-------------|---------|-----------------|
| `Profit_Margin_%` | `(Profit / Order_Price) x 100` | Per-order profitability rate |
| `Is_Loss_Order` | `1 if Profit < 0 else 0` | Binary flag for unprofitable orders |
| `Hour_of_Day` | Extracted from `Time_Orderd` | Demand bucketing by hour |
| `Delivery_Efficiency_Score` | Normalized `Time_taken / Distance_km` | Rider speed-efficiency metric |
| `Discount_Bracket` | Binned `Discount_pct` (0, 1-10, 11-20, 21-30%) | Margin analysis by discount tier |

---

## Key Business Insights

| # | Insight | Data Evidence | Recommended Action |
|---|---------|---------------|-------------------|
| **1** | High traffic increases delivery time by ~25% | High/Jam density orders avg 32 min vs. 26 min baseline | Peak-hour zone pre-positioning and dynamic batching |
| **2** | Discounts > 20% consistently destroy margins | Avg profit flips to loss at 21-30% discount bracket | Hard-cap platform discounts at 18% |
| **3** | Snacks & Biryani are the highest-margin cuisines | Avg profit positive; low prep + high order frequency | Priority listing and fast-lane dispatch |
| **4** | Orders beyond 6 km frequently generate losses | Delivery cost exceeds platform revenue on 60%+ of 6+ km orders | Distance-based dynamic delivery fee |
| **5** | 7 PM to 10 PM drives 40%+ of daily order volume | Order density peaks sharply in this window | Pre-shift rider deployment before 6:30 PM |
| **6** | Metropolitan cities contribute 60%+ of revenue | Revenue concentration despite similar order counts | Tier-1 market deepening before semi-urban expansion |
| **7** | Customers aged 22-35 account for 55% of orders | Age-group distribution skewed young-adult | Loyalty program and student offers for this cohort |

---

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| **Python** | 3.10+ | Data wrangling, imputation, feature engineering, EDA |
| **Pandas** | 2.x | DataFrame transformations and pipeline |
| **NumPy** | 1.24+ | Numerical operations and outlier bounds |
| **Matplotlib** | 3.7+ | Exploratory visualizations |
| **Microsoft Excel** | 2021 | Pivot validation, cross-tab checks |
| **Power BI Desktop** | Latest | Data model, DAX measures, interactive dashboards |
| **GitHub** | — | Version control and documentation |

---

## Project Structure

```
Swiggy-Performance-Analysis/
|
+-- swiggy_data_cleaning.ipynb     # Full EDA + cleaning notebook (Pandas/NumPy)
+-- swiggy_cleaned_data.csv        # Cleaned dataset: 45,584 rows x 34 columns
+-- Swigyz-Analysis.pbix           # Power BI report (4-page dashboard)
|
+-- Dashboard/
|   +-- dashboard images/
|   |   +-- Executive Overview.png
|   |   +-- Delivery Operations.png
|   |   +-- Customer Analytics.png
|   |   +-- Profitability & Finance.png
|   +-- Inspirations/              # Design references and Swiggy brand assets
|
+-- requirements.txt               # Python dependencies
+-- README.md
```

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/munisaipraveens23-creator/Swiggy-Performance-Analysis.git
cd Swiggy-Performance-Analysis

# Install Python dependencies
pip install -r requirements.txt

# Run the cleaning notebook
jupyter notebook swiggy_data_cleaning.ipynb
```

To explore the dashboard: open `Swigyz-Analysis.pbix` in **Power BI Desktop** — all visuals are pre-built and connected to `swiggy_cleaned_data.csv`.

---

## Conclusion

This project delivers a complete, production-style analytical view of a food delivery ecosystem — demonstrating skills that directly map to the analytical work done inside Swiggy's data and business intelligence teams:

- **Operations teams** can use the traffic and distance patterns to reduce SLA breaches through routing optimisation.
- **Finance teams** gain a data-backed view of where discounts erode margins and where delivery costs exceed revenue.
- **Product teams** can act on customer segmentation and cuisine-preference signals for personalisation and ranking improvements.
- **Growth teams** get city-tier and time-of-day intelligence to guide capacity planning and market expansion decisions.

The end-to-end workflow — raw data → Python cleaning → Excel validation → Power BI dashboarding — mirrors the full analytics stack used in scaled food-tech organisations, making this a hands-on demonstration of practical, domain-relevant data skills.

---

*Built with Python, Power BI, and a genuine interest in making food delivery smarter.*

<!-- tech stack verified -->
<!-- structure validated -->
<!-- final validation pass -->
