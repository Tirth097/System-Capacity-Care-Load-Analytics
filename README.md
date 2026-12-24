# System Capacity & Care Load Analytics

A data analytics project focused on evaluating system capacity, analysing care workload distribution, and identifying operational pressure patterns within the Unaccompanied Alien Children (UAC) program.

## Project Overview

This project analyses program-level data to understand the relationship between system capacity and care demand. It examines operational trends, capacity utilization, workload distribution, and fluctuations over time to identify periods of potential capacity stress.

The project uses Python-based data processing, exploratory data analysis, KPI development, and an interactive Streamlit dashboard to transform raw operational data into actionable insights.

## Key Objectives

- Analyse system capacity and care workload trends.
- Compare CBP and HHS operational metrics.
- Identify periods of capacity pressure and workload fluctuations.
- Examine daily, monthly, and period-based trends.
- Evaluate capacity stress and resource utilization patterns.
- Develop data-driven insights and operational recommendations.

## Project Structure

```text
System-Capacity-Care-Load-Analytics/
│
├── Dashboard/
│   ├── app.py
│   ├── data/
│   │   └── UAC_Program_Raw.csv
│   ├── pages/
│   │   ├── 0_Overview.py
│   │   ├── 1_CBP_vs_HHS.py
│   │   ├── 2_Trends_and_Volatility.py
│   │   ├── 3_Capacity_Stress_Explorer.py
│   │   ├── 4_Period_Segmentation.py
│   │   ├── 5_Daily_Records_Table.py
│   │   └── 6_Insights_Recommendations.py
│   ├── utils/
│   │   ├── data_loader.py
│   │   └── styling.py
│   └── requirements.txt
│
├── data/
│   ├── UAC_Program_Raw.csv
│   └── Processed/
│       ├── UAC_cleaned.csv
│       ├── UAC_enriched.csv
│       ├── UAC_kpi_summary.csv
│       ├── UAC_structured.csv
│       └── UAC_validated.csv
│
├── notebook/
│   ├── N1_Data_Ingestion_and_Structuring.ipynb
│   ├── N2_Data_Quality_and_Validation.ipynb
│   ├── N3_Exploratory_Data_Analysis.ipynb
│   └── N4_Key_Performance_Indicators.ipynb
│
└── requirements.txt
```

## Analytical Workflow

1. **Data Ingestion & Structuring:** Importing raw program data and organizing it into an analysis-ready format.
2. **Data Quality & Validation:** Examining data consistency, identifying quality issues, and validating records.
3. **Data Cleaning & Enrichment:** Preparing structured datasets and generating additional analytical variables.
4. **Exploratory Data Analysis:** Investigating workload distribution, operational trends, and capacity fluctuations.
5. **KPI Development:** Calculating key operational indicators to evaluate system capacity and care load.
6. **Dashboard Development:** Presenting findings through an interactive, multi-page Streamlit dashboard.

## Interactive Dashboard

The dashboard provides dedicated analytical sections for:

- Overview and key performance indicators
- CBP vs HHS comparison
- Trends and volatility analysis
- Capacity stress exploration
- Period-based segmentation
- Daily operational records
- Insights and recommendations

## Technologies & Tools

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Dashboard Development:** Streamlit
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git & GitHub

## Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/Tirth097/System-Capacity-Care-Load-Analytics.git
cd System-Capacity-Care-Load-Analytics
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the dashboard**

```bash
streamlit run Dashboard/app.py
```

## Project Objective

To convert operational program data into meaningful analytical insights that help understand care demand, evaluate system capacity, identify workload pressures, and support informed resource planning.

## Author

**Tirth Maheshwari**  
B.Tech Computer Science & Engineering

[GitHub Profile](https://github.com/Tirth097)