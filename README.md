# FedEX Logistics Performance Analysis

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of the SCMS Delivery History Dataset to understand supply chain operations, shipment trends, delivery performance, vendor contributions, and transportation costs.

The objective is to transform raw shipment data into meaningful insights that can help businesses monitor logistics performance, identify potential delivery issues, and make data-driven decisions.

## Objectives
- Analyze shipment distribution across different transportation modes.
- Evaluate delivery performance, including on-time and delayed shipments.
- Identify shipment trends across countries, vendors, and product groups.
- Analyze freight costs and shipment weight patterns.
- Examine missing values, inconsistent records, and data-quality issues.
- Provide actionable recommendations for improving supply chain operations.

## Dataset
**Dataset:** SCMS Delivery History Dataset

The dataset contains shipment-related information, including:
- Shipment Mode
- Vendor
- Country
- Product Group
- Scheduled Delivery Date
- Delivered to Client Date
- Delivery Status
- Freight Cost (USD)
- Weight (Kilograms)
- Line Item Insurance (USD)

## Tools and Technologies
- **Python** – Programming and data analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab / Jupyter Notebook** – Development environment

## Project Workflow
1. **Data Loading:** Imported the dataset into Python using Pandas.
2. **Data Understanding:** Examined dataset dimensions, data types, and statistical summaries.
3. **Data Cleaning:** Handled missing values, inconsistent records, date formats, and data types.
4. **Exploratory Data Analysis:** Analyzed shipment patterns, delivery performance, vendors, transportation modes, and freight costs.
5. **Data Visualization:** Created 20 visualizations to identify trends, comparisons, and potential operational issues.
6. **Business Recommendations:** Suggested improvements based on the findings.

## Key Areas of Analysis
- Shipment Distribution by Transportation Mode
- Shipment Distribution by Product Group
- Shipment Delivery Status Analysis
- Monthly Scheduled Shipment Trends
- Vendor Performance and Contribution
- Freight Cost Distribution by Shipment Mode
- Freight Cost vs. Shipment Weight
- Insurance Field Completion by Shipment Mode
- Country-wise Shipment Analysis

## Key Findings
The analysis highlights patterns in shipment volumes, delivery performance, transportation preferences, vendor contributions, and freight-cost variations.

It also identifies data-quality concerns, such as missing values, inconsistent records, and extreme observations that may require further investigation.

## Business Recommendations
- Monitor delivery performance using regular dashboards.
- Investigate countries, vendors, and transportation modes with higher delay rates.
- Compare freight costs across similar shipment conditions.
- Develop vendor performance scorecards.
- Improve data consistency and completeness.
- Investigate unusual freight costs and shipment weights before making operational decisions.

## How to Run the Project
1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload or place the CSV dataset in the required location.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates how Python-based data analysis can convert raw supply chain data into useful business insights. The analysis supports better understanding of logistics performance, potential delivery delays, transportation costs, vendor contributions, and data-quality improvements.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Supply Chain and Logistics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn
