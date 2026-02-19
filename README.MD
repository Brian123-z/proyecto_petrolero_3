 Oil & Gas Data Analytics Project

 # Project Overview

This project simulates a real-world data analytics workflow in the Oil &
Gas industry.

The objective was to design a complete end-to-end analytical solution
including:

-   Data cleaning and validation\
-   ETL process (CSV → MySQL)\
-   Star schema data modeling\
-   SQL analytical queries\
-   KPI development\
-   Power BI dashboard creation

This project reflects real business scenarios used in upstream oil
operations.

------------------------------------------------------------------------

 Tech Stack

-   Python (Pandas, NumPy)
-   MySQL
-   SQL (Analytical Queries & Views)
-   Power BI
-   Scikit-Learn (Machine Learning extension ready)

------------------------------------------------------------------------

# 🗂 Data Sources

The project uses simulated operational datasets:

-   wells.csv → Well master data\
-   production.csv → Daily oil, gas and water production\
-   costs.csv → Operating cost structure\
-   maintenance.csv → Maintenance events and downtime

------------------------------------------------------------------------

## 🏗 Data Modeling

A Star Schema was implemented:

### Dimension Table

-   dim_wells

### Fact Tables

-   fact_production
-   fact_costs
-   fact_maintenance

Primary and foreign keys were properly defined to ensure referential
integrity.

------------------------------------------------------------------------

##  Data Engineering Process

✔ Data validation\
✔ Null value checks\
✔ Duplicate detection\
✔ Data type corrections\
✔ Date standardization\
✔ Cost calculations\
✔ Business rule validation

ETL was implemented using Python (Pandas) + SQLAlchemy.

------------------------------------------------------------------------

## Business KPIs Developed

-   Total Production per Well\
-   Average Daily Production\
-   Total Operating Cost\
-   Cost per Barrel\
-   Maintenance Cost Impact\
-   Downtime Analysis

------------------------------------------------------------------------

##  Power BI Dashboard

The dashboard provides:

-   Performance comparison between wells\
-   Identification of high-cost operations\
-   Cost efficiency monitoring\
-   Maintenance impact visualization\
-   Executive-level KPI cards

This simulates a real Oil Operations Performance Dashboard.

------------------------------------------------------------------------

##  Business Insights Example

-   Wells with higher maintenance downtime show increased cost per
    barrel\
-   Certain fields demonstrate stronger production efficiency\
-   Cost structure directly impacts profitability metrics

------------------------------------------------------------------------

##  Project Highlights

This project demonstrates:

-   Strong data cleaning mindset\
-   Business-oriented KPI design\
-   Relational database modeling\
-   Analytical SQL skills\
-   Dashboard storytelling\
-   Real-world industry application

------------------------------------------------------------------------

##  Future Improvements

-   Predictive maintenance modeling\
-   Production forecasting using Machine Learning\
-   Automated ETL pipeline\
-   Deployment to cloud environment

------------------------------------------------------------------------

##  Author

Brian Zabala\
Aspiring Data Analyst \| SQL \| Python \| Power BI\
Focused on Industrial & Energy Analytics
