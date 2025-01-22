# Swiggy Performance Analysis

End-to-end delivery analytics on 45,584 Swiggy orders.
Python (Pandas) | Power BI | Excel

## Problem Statement

Food delivery platforms generate massive data every second. Without structured analytics,
identifying patterns related to distance, traffic, weather, and discounts is difficult.
This project solves that gap through analysis, modeling, and dashboarding.

## Dataset
- 45,584 order records
- 34 columns covering rider, weather, financial, and customer data

## Missing Value Analysis

9 columns contain missing values, all under 7%.
Columns: Delivery_person_Age, Delivery_person_Ratings, Time_Orderd,
Weather_conditions, Road_traffic_density, multiple_deliveries,
Festival, City, Order_Prep_Time_min

### Imputation Progress
- Delivery_person_Age: filled with mean (30 yrs)
- Delivery_person_Ratings: filled with mean (4.6)
- Weather_conditions: mode imputation (Fog)
- Road_traffic_density: mode imputation (Low)
- multiple_deliveries: mean imputation (1.0)
- Festival: mode imputation (No)
- City: mode imputation (Metropolitian)
- Order_Prep_Time_min: mode imputation (10 min)

## Data Type Fixes
- Order_Date converted to datetime format
- Time_Orderd forward-filled for continuity
- Time_Order_picked validated for consistency
- Duplicate check: 0 exact duplicates found

## Outlier Treatment
- Distance_km: GPS artifacts capped (> 500 km removed)
- Order_Prep_Time_min: epoch-time values (~10^8) flagged as invalid
- Delivery_Cost: validated against distance-based cost model

## Feature Engineering
New derived columns added:
- Profit_Margin_%: (Profit / Order_Price) x 100
- Is_Loss_Order: binary flag where Profit < 0
- Hour_of_Day: extracted from Time_Orderd
- Delivery_Efficiency_Score: normalized Time_taken / Distance_km
- Discount_Bracket: binned Discount_pct into 4 tiers

## Cleaned Dataset
Exported as swiggy_cleaned_data.csv
Rows: 45,584 | Columns: 34 | No nulls remaining

## Dashboard Plan
4-page Power BI report:
1. Executive Overview - KPIs, revenue, demand trends
2. Delivery Operations - traffic, weather, delay analysis
3. Customer Analytics - segmentation, cuisine, payment
4. Profitability & Finance - margin, discounts, loss orders

## DAX Measures Used in Power BI
- Total Orders = COUNT(OrderID)
- Delivered % = DIVIDE([Delivered Orders], [Total Orders])
- Avg Delivery Time = AVERAGE(Time_taken)
- Profit Margin = DIVIDE(SUM(Profit), SUM(Order_Price))
- Loss Order Rate = DIVIDE([Loss Orders], [Total Orders])
