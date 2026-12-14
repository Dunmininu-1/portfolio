# portfolio
My Data Analytics Portfolio
# Telco Customer Churn Analysis

## Project overview

This project explores customer churn for a telecommunications company. I used Excel, PostgreSQL, Python and Power BI to check and analyze the data, build churn prediction models and create an interactive dashboard.

The aim is to help business teams understand which customer groups have higher churn rates and identify areas to investigate for retention.

## Tools used

- **Excel** — initial data review and analysis
- **PostgreSQL and pgAdmin** — data import, validation and SQL analysis
- **Python, pandas and scikit-learn** — exploratory analysis and churn prediction
- **Power BI** — interactive dashboard

## Data validation

The dataset contained **7,043 customers** and **21 columns**.

- Unique customer IDs: 7,043
- Duplicate rows: 0
- Duplicate customer IDs: 0
- Missing `TotalCharges` values: 11

The missing `TotalCharges` values were kept as missing rather than replaced with assumed values.

## Key findings

- **Overall churn:** 1,869 customers or **26.54%**
- **Tenure:** churn was highest for customers with 0–12 months of tenure (**47.44%**) and lowest for customers with 49–72 months (**9.51%**).
- **Contract:** month-to-month customers had a **42.71%** churn rate, compared with **11.27%** for one-year and **2.83%** for two-year contracts.
- **Payment method:** customers using electronic checks had the highest churn rate (**45.29%**).
- **Internet service:** customers with fiber-optic service had a **41.89%** churn rate.
- **Tech support:** customers without tech support had a **41.64%** churn rate; customers with tech support had a **15.17%** rate.
- **Monthly charges:** customers who churned had higher average monthly charges (**$74.44**) than customers who stayed (**$61.27**).
- **Gender:** churn rates were similar for female (**26.92%**) and male (**26.16%**) customers.

These findings show associations in this dataset. They do not prove what caused individual customers to leave.

## Predictive model results

Models were evaluated using a held-out test set of 1,409 customers.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 0.806 | 0.657 | 0.559 | 0.604 | 0.842 |
| Decision tree | 0.798 | 0.635 | 0.567 | 0.599 | 0.830 |
| Always predict No baseline | 0.735 | 0.000 | 0.000 | 0.000 | 0.500 |

Logistic regression had the highest ROC-AUC and F1 score. The decision tree had slightly higher recall. Model predictions are estimates, not certain future cancellations.

## Recommendations to investigate

1. Review onboarding and early support for customers in their first year.
2. Investigate the payment experience for electronic-check customers.
3. Review pricing, service quality and support for customer groups with higher churn rates.
4. Test retention actions before treating them as proven solutions.

The analysis identifies groups for further investigation; it does not show which intervention will prevent churn.

## Limitations

- This is a customer snapshot without dated churn events, so it cannot show historical churn trends.
- The analysis identifies associations, not causes.
- The models were evaluated on one train/test split; performance may differ on future customers.
- A churn model does not establish which retention intervention will work.

## Project files

- `Telco_Churn_Analysis.ipynb` — Python analysis and model evaluation
- Power BI dashboard file — interactive report with Executive Overview, Customer Behaviour and Predictive Insights views
- Dashboard and SQL screenshots — visual evidence of the analysis

  ## Dashboard previews

![Executive Overview](Executive_Overview_Dashboard.png)

![Customer Behaviour](Customer_Behaviour_Dashboard.png)

![Predictive Insights](Predictive_Insight_Dashboard.png)



# Nigeria Economic Indicators Analysis (2010–2025)

## Project overview

This project analyzes six economic and demographic indicators for Nigeria from 2010 to 2025. Using Microsoft Excel, I prepared and validated World Bank data, calculated summary statistics and created an interactive dashboard to explore changes over time.

## Objectives

- Review and organize the selected indicator data.
- Calculate average, minimum and maximum values.
- Visualize indicator changes across the selected years.
- Build an Excel dashboard with KPI cards and a year slicer.
- Communicate findings and limitations clearly.

## Data source

Data was obtained from the World Bank’s [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).

- **Country:** Nigeria
- **Country code:** NGA
- **Period:** 2010–2025

The workbook retains the original data and the Series–Metadata sheet for reference.

## Indicators analyzed

- GDP growth (annual %)
- Inflation, consumer prices (annual %)
- Total population
- Unemployment, total (ILO modeled estimate)
- Foreign direct investment, net inflows (% of GDP)
- Current account balance (% of GDP)

## Data preparation and validation

A cleaned-data sheet and an analysis table were prepared from the original data. Validation checks confirmed that the selected values were numeric, no missing values were found for the selected indicators and period, no duplicate indicator names were found and four spot checks matched the source data. Valid negative values were retained.

## Dashboard and analysis

The Excel dashboard includes six indicator charts, KPI cards, a year slicer and a section summarizing selected findings. Summary statistics include the average, minimum and maximum for each indicator.

## Selected findings

- Average GDP growth: **2.93%**
- Average inflation: **15.50%**
- Highest inflation: **33.24% in 2024**
- Lowest GDP growth: **−6.37% in 2020**
- Lowest current account balance: **−3.13% of GDP in 2015**

These results describe patterns in the selected data; they do not establish the causes of economic changes.

## Limitations

The analysis is limited to six indicators and the 2010–2025 period. Export and import growth indicators were excluded because usable values were unavailable in the selected data. Indicator definitions and methods can differ, so results should be interpreted alongside the World Bank metadata.

## Tools and skills

- Microsoft Excel
- Data preparation and validation
- Descriptive statistics
- PivotTables and PivotCharts
- Dashboard design and interactive filtering
- Communicating findings and limitations

