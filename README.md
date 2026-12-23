<div align="center">

# 📉 Telco Customer Churn Analysis

**Who leaves, why it matters, and who to reach first: Python + Tableau**

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-Tableau_Public-E97627?style=for-the-badge)](https://public.tableau.com/views/TelcoCustomerChurn_17957021568540/ChurnOverview)

🔗 **Live dashboard:** https://public.tableau.com/views/TelcoCustomerChurn_17957021568540/ChurnOverview

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

| 👥 Customers | 📉 Churn Rate | 🎯 Recall | 📈 ROC-AUC |
|:---:|:---:|:---:|:---:|
| **7,043** | **26.6%** | **79.7%** | **0.836** |

[Questions](#-business-questions) • [Approach](#-approach) • [Findings](#-key-findings) • [Models](#-model-comparison) • [Dashboard](#-dashboard) • [Recommendations](#-recommendations-hypotheses-to-test-not-proven-fixes) • [Limitations](#-limitations)

</div>

---

## 📖 Overview

End-to-end analysis of the IBM Telco Customer Churn dataset (7,043 customers, 21 columns): data cleaning, exploratory analysis with confound checks, churn prediction models, and an interactive Tableau dashboard.

## ❓ Business Questions

1. What share of customers churn?
2. How do contract, tenure, services and payment method relate to churn?
3. Which findings survive a confound check (real effect, or a side effect of another factor)?
4. Can a model rank customers by churn risk, and what drives it?

## 🛠 Tools

- Python: pandas, NumPy, matplotlib, seaborn, scikit-learn
- Tableau Public (interactive dashboards, filters, dashboard actions)

## 🔄 Approach

```mermaid
flowchart LR
    A[Cleaning] --> B[EDA + confound checks] --> C[Modelling] --> D[Interpretation] --> E[Risk scoring] --> F[Tableau]
```

1. **Cleaning:** `TotalCharges` was stored as text with blank strings that `isnull()` did not detect. Converted to numeric and dropped 11 customers with `tenure = 0` (new customers not yet billed), leaving 7,032 rows.
2. **EDA with confound checks:** every headline difference was re-tested inside another variable (for example, churn by internet service within each contract type).
3. **Modelling:** class-balanced Logistic Regression and Random Forest on a stratified 80/20 split.
4. **Interpretation:** odds ratios, Random Forest importance, and permutation importance.
5. **Risk scoring:** customers grouped into Low / Medium / High risk bands and exported to Tableau.

## 🔍 Key Findings

| Area | Finding |
|---|---|
| Overall churn | 26.6% (1,869 of 7,032 customers) |
| Contract | Month-to-month churn is 42.7% vs 11.3% (one year) and 2.8% (two year). Month-to-month customers are 55% of the base but 88.5% of churn |
| Tenure | Churn falls from 47.7% in the first 12 months to 9.5% after four years. The first year holds 31% of customers but 55.5% of churn |
| Internet service | Fiber optic customers churn more than DSL customers in every contract type (month-to-month 54.6% vs 32.2%) |
| Tech support | Looked protective (49.4% vs 22.6% among fiber customers), but within contract the gap exists only for month-to-month. Most of the raw gap was contract mix, so no causal claim is made |
| Payment method | Electronic check payers churn at 45.3% vs 15-19% for other methods, and the gap holds within every contract type |
| Monthly charges | Churners pay more overall ($74.44 vs $61.31), but less within each internet type (Simpson's paradox), so price alone is not the explanation |
| High-risk segments | Fiber optic + month-to-month + no tech support: about 26% of customers and 55% of churn (57.5% churn rate) |
| Model | Logistic Regression: recall 79.7%, ROC-AUC 0.836. Random Forest: recall 49.5%, ROC-AUC 0.818 |
| Risk bands | High risk (2,383 customers) churns at 56.5%; Medium (1,677) at 23.1%; Low (2,972) at 4.6% |

## 🤖 Model Comparison (test set: 1,407 customers, 374 churners)

| | Logistic Regression | Random Forest |
|---|---|---|
| Accuracy | 72.8% | 79.0% |
| Precision (churn) | 49.3% | 63.6% |
| Recall (churn) | 79.7% | 49.5% |
| ROC-AUC | 0.836 | 0.818 |
| Churners caught | 298 of 374 | 185 of 374 |

Always predicting "No churn" gives 73.4% accuracy, so recall and ROC-AUC are the metrics that matter. Logistic Regression was chosen because it finds more churners, ranks customers better, and its coefficients can be explained. This assumes a retention offer is cheap relative to the value of a saved customer.

## 📊 Dashboard

| Dashboard | Content |
|---|---|
| Churn Overview | KPI row, churn by contract, tenure, internet service x contract, and payment method; filters for internet service, senior citizen and contract; click any bar to filter |
| Who Is at Risk | Customers per risk band, actual churn rate per band, and a list of high-risk customers ranked by churn score |

### Churn Overview

![Churn Overview dashboard](screenshots/churn-overview.png)

### Who Is at Risk

![Who Is at Risk dashboard](screenshots/who-is-at-risk.png)

## 💡 Recommendations (hypotheses to test, not proven fixes)

- Offer incentives to move month-to-month customers onto longer contracts.
- Build a first-year onboarding and retention programme.
- Investigate fiber optic service quality and the billing experience of electronic check payers.
- Use the risk bands to prioritise outreach, then A/B test offers to measure whether they actually reduce churn.

## ⚠️ Limitations

- Observational data: all findings are correlations, not causal effects.
- Single train/test split with the default 0.5 threshold, no cross-validation or hyperparameter tuning.
- Collinear dummy columns ("No phone service", "No internet service") limit the interpretation of individual coefficients.
- Risk scores are computed for all customers, including the training data, so the risk-band churn rates are slightly optimistic. The honest performance numbers are the test-set metrics above.

## 📁 Files

- `telco_churn_analysis.ipynb`: full analysis notebook
- `telco_churn_clean.csv`: cleaned data with churn risk scores (Tableau source)
- `charts/`: charts exported from the notebook
- `screenshots/`: dashboard screenshots

## 👤 Author

**Prajienkanth**<br>
B.Tech Artificial Intelligence and Data Science (AI&DS)
