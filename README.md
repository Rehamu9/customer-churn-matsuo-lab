# Reducing Customer Churn with Machine Learning

**Matsuo Lab, University of Tokyo — GCI World Program (2026)**
Reham Almirabi · [Portfolio](https://reham-almirabi.framer.website/works/customer-churn-reduction-proposal) · [LinkedIn](https://linkedin.com/in/reham-almirabi-)

![Project KPIs](images/00-cover-kpis.png)

## Problem

An anonymized telecom operator ("Company A") loses almost half its customers: **49.6% churn within 31–60 days** across 100,000 customer records. The goal was to find who is most likely to leave, why, and what a targeted retention offer could be worth.

## Data

- 100,000 customers × 100 columns: billing, usage, call quality, handset, and household attributes
- Engineered signals: failed-call rate, usage trend (last 3 vs 6 months), revenue trend (last 3 vs 6 months), revenue per minute, overage share, and an old-handset flag (handset older than 300 days)

## Key findings

- Customers with handsets older than 300 days churned at **56.3%**, versus **39.5%** for newer handsets — and 59.9% of customers already held an old handset.

![Handset age and churn](images/01-handset-age.png)

- Customers with no spending limit churned at 51.0%, versus 40.9% with a spending limit.
- The highest-churn region was NW / Rocky Mountain at 56.9%.
- Top churn drivers (permutation importance): months as a customer, handset age, and change in minutes of use.

![Churn drivers](images/03-churn-drivers.png)

## Models

80/20 train/test split (20,000 held-out customers), compared by ROC-AUC:

| Model | ROC-AUC |
|---|---|
| Logistic Regression | 0.636 |
| Random Forest | 0.674 |
| Gradient Boosting | **0.694** |

Accuracy was 63.8% versus 50% for random guessing. The model is a ranking tool for prioritizing outreach, not a precise individual prediction.

![Model results](images/02-model-results.png)

## Risk segments

Ranking customers by predicted risk concentrates churn strongly:

- Top 10% highest risk: **78.5% churned** (1.58× lift)
- Top 20% highest risk: **73.0% churned** (1.47× lift)

![Risk segments](images/04-risk-segments.png)

## Retention proposal & estimated impact

Score customers monthly, target the top 20% highest-risk segment with a bill credit plus handset-upgrade eligibility, and measure against a control group in a 12-week A/B pilot on 5,000 high-risk customers.

Estimated impact under stated assumptions (15% of targeted churners retained, $20 offer cost per targeted customer, retained customers stay 12 months):

- ~2,188 customers retained
- $1.48M revenue retained vs $0.40M offer cost
- **~$1.08M/year estimated net impact**

These are assumptions to pilot-test, not measured client results. Sensitivity: 5% success → $0.09M; 10% → $0.58M; 20% → $1.57M.

![Impact sensitivity](images/05-impact-sensitivity.png)

## Tools

Python (pandas, NumPy, scikit-learn, Matplotlib) · Google Colab

## Notebook

The full analysis notebook is linked from the [portfolio project page](https://reham-almirabi.framer.website/works/customer-churn-reduction-proposal).
