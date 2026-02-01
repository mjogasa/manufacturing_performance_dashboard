# 📊 Manufacturing Performance Dashboard
## 📌 Overview
This project presents an executive manufacturing dashboard built in Excel, designed to support data-driven operational decisions by analyzing productivity, quality, cost, and capacity across production lines over time.

The dashboard integrates data cleaning, data modeling, KPI calculation, and visualization, following best practices used in real business environments.

## 🎯 Business Objective
Provide management with a clear and actionable view to answer questions such as:
- Which production line is the most productive?
- How does productivity relate to scrap rate and cost?
- Are performance differences driven by efficiency or available capacity?
- Where should improvement initiatives be prioritized?

## 🧱 Data Preparation & Cleaning
Data preparation was performed using **Power Query**, applying business and physical consistency rules:
- Removed invalid and null `Production_Line` values
- Excluded negative, null and zero values for:
    - `Units_Produced`
    - `Available_Hours`
-Removed negative and null Scrap values
- Ensured `Scrap <= Units_Produced` to maintain physical consistency
- Converted `Cost` to fixed decimal format for financial accuracy
- Standardized data types before loading the data model

These steps ensured a clean, reliable dataset ready for KPI calculation.

## 📐 Data Model & KPIs
KPIs were created as DAX measures using Power Pivot, ensuring correct aggregation and reusability across all analyses.

### Key Metrics
- **Productivity**
        (SUM(Units_Produced) - SUM(Scrap)) / SUM(Available_Hours)
- **Scrap Rate**
        SUM(Scrap) / SUM(Units_Produced)
- **Cost per Unit**
        SUM(Cost) / SUM(Units_Produced)

All KPIs are dynamically recalculated based on filters and slicers.

## 📊 Dashboard Structure
The dashboard is organized into a single executive view:
- **KPI Cards**: Productivity, Scrap Rate, Cost per Unit
- **Efficiency vs Quality**: Productivity x Scrap Rate (dual-Axis)
- **Cost Analysis**: Cost per Unit trend by year
- **Capacity Analysis**: Available Hours by Production Line
- **Interactive Filters**: Years and Production Line slicers

This structure ensures fast comprehension and decision-oriented insights.

##  📊 Dashboard Preview

![alt text](images/dashboard_overview.png)

## 🧠 Key Insights Enabled
- Identification of high-productivity lines with quality risks
- Detection of cost inefficiencies independent of production volume
- Understanding whether performance differences are driven by capacity or efficiency
- Support for prioritizing operational improvement initiatives

## 🛠 Tools & Skills Demonstrated
- Excel (Advanced)
- Power Query (ETL & Data Cleaning)
- Power Pivot (Data Modeling & DAX)
- KPI Design & Storytelling
- Data-Driven Decision Making

## 📁 Repository Structure
```
manufacturing-performance-dashboard/
│
├── data/
│   └── production_data_raw.csv
│
├── dashboard/
│   └── manufacturing_performance_dashboard.xlsx
│
├── images/
│   └── dashboard_overview.png
│
└── README.md
```

## 🚀 Conclusion
This project demonstrates a complete analytical workflow, from data cleaning and modeling to KPI calculation and executive-level visualization using Excel.

The dashboard supports data-driven operational decisions by providing clear insights into productivity, quality, cost, and capacity across production lines.

It reflects real-world analytical practices and is suitable for portfolio presentation, interviews, and managerial discussions.