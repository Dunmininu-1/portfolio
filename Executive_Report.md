# Telco Customer Churn: Executive Report

## Executive summary

This analysis examined 7,043 telecommunications customers. Of these, 1,869 had churned, giving an overall churn rate of **26.54%**.

Churn was most concentrated among customers with short tenure, month-to-month contracts and electronic-check payments. These patterns can help the company decide where to investigate retention opportunities. They show associations in the data; they do not prove why customers left or which action would stop them.

## Data and approach

The dataset had 7,043 rows and 21 columns. Validation found 7,043 unique customer IDs and no duplicate rows or IDs. There were 11 missing `TotalCharges` values; these were kept as missing rather than replaced with assumed amounts.

The analysis used Excel, PostgreSQL and Python for data review, validation and churn analysis. Logistic regression and a decision tree were evaluated on a stratified test set of 1,409 customers.

## Main findings

- **Tenure:** Churn was **47.44%** among customers with 0–12 months of tenure, declining to **9.51%** among those with 49–72 months.
- **Contract:** The churn rate was **42.71%** for month-to-month customers, **11.27%** for one-year contracts and **2.83%** for two-year contracts.
- **Payment method:** Customers using electronic checks had the highest payment-method churn rate, **45.29%**.
- **Service and support:** Churn was **41.89%** for fiber-optic customers and **41.64%** for customers without tech support. Customers with tech support had a **15.17%** churn rate.
- **Charges:** Customers who churned had a higher average monthly charge (**$74.44**) than those who stayed (**$61.27**). Their average total charges to date were lower (**$1,531.80** versus **$2,555.34**), which may reflect shorter customer tenure.
- **Gender:** Churn rates were similar for female (**26.92%**) and male (**26.16%**) customers.

## Model evaluation

| Model                      | Accuracy | Precision | Recall |    F1 | ROC-AUC |
| -------------------------- | -------: | --------: | -----: | ----: | ------: |
| Logistic regression        |    0.806 |     0.657 |  0.559 | 0.604 |   0.842 |
| Decision tree              |    0.798 |     0.635 |  0.567 | 0.599 |   0.830 |
| Always predict No baseline |    0.735 |     0.000 |  0.000 | 0.000 |   0.500 |

Logistic regression had the highest ROC-AUC and F1 score. The decision tree identified a slightly larger share of churned customers (higher recall). Neither model should be treated as a certainty about an individual customer.

## Recommendations

1. Review onboarding and support during customers’ first year, when observed churn was highest.
2. Investigate the electronic-check billing experience and whether customers understand their payment options.
3. Examine price, service quality and support for higher-churn customer groups, including fiber-optic customers.
4. Test proposed retention actions and measure their outcomes before scaling them.

## Limitations

The dataset is a snapshot without dated churn events, so this analysis cannot show historical churn trends. The findings describe associations, not causes. Model results come from one train/test split and a churn prediction model cannot identify which intervention will prevent a customer from leaving.
