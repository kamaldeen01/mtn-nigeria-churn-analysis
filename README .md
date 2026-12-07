# MTN Nigeria Customer Churn Analysis

A data science project analyzing customer churn patterns using the MTN Nigeria Customer Churn dataset (Kaggle). The goal wasn't just to predict churn, but to understand *why* customers leave, and to give an actionable business recommendation.

## Dataset
- **Source:** [MTN Nigeria Customer Churn (Kaggle)](https://www.kaggle.com/datasets/oluwademiladeadeniyi/mtn-nigeria-customer-churn)
- 974 purchase/plan records, aggregated to **496 unique customers**
- Overall churn rate: **29.4%**

## Approach
1. **Data cleaning** — identified that raw rows were per-purchase, not per-customer; aggregated to customer level
2. **Exploratory Data Analysis** — tested Age, Tenure, Revenue, Data Usage, Gender, Satisfaction, Review, State, Subscription Plan, and Device against churn
3. **Segmentation** — grouped customers into risk tiers based on plan billing cycle
4. **Modeling** — Logistic Regression and Random Forest, with permutation importance to validate true feature drivers

## Key Findings
- **No meaningful link to churn:** Age, Tenure, Total Revenue, Data Usage, Gender, Satisfaction Rate, Customer Review
- **Real driver: Plan type.** Customers on short-cycle plans (Daily/2-Day) churn at 40–50%, roughly double the rate of Broadband/Yearly plan customers (~25%)
- **Top stated reasons for churn:** Better Offers from Competitors, High Call Tariffs, Costly Data Plans — pricing/competition, not dissatisfaction
- Permutation importance on the Random Forest ranked Plan Segment and the 5G Broadband Router highest, though all importance values were small (test set of 100 customers)

## Modeling Results
| Model | Accuracy | Precision (churn) | Recall (churn) |
|---|---|---|---|
| Logistic Regression (scaled, balanced) | 0.50 | 0.22 | 0.28 |
| Random Forest (balanced_subsample) | 0.60 | 0.24 | 0.17 |

Neither model is highly accurate — an honest finding, not a shortcoming. It indicates churn here isn't driven by a strong individual-level signal, but by broader plan-tier pricing pressure.

## Business Recommendation
Since churn risk concentrates in short-cycle, price-sensitive plan segments rather than identifiable individual traits, retention efforts are better aimed at **segment-level strategy** (loyalty pricing, bundled upgrades for Daily/2-Day plan users) than at individual churn-risk scoring.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn

## Files
- `mtn_churn.ipynb` — full analysis notebook
- `mtn_customer_churn.csv` — dataset
