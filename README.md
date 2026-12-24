# Digital Payments Fraud Analysis

**Question:** Where, when and how does fraud happen in a mobile-money system, and can a simple model catch it?

![Fraud insights](images/fraud_insights.png)

## Data
- **PaySim** synthetic mobile-money transactions ([Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1)): 6,362,620 transactions over 30 days, 11 columns, no missing values.
- Amounts are in local currency units. The data is **simulated**, so results describe this dataset, not real-world fraud rates.

## Tools
Python (Pandas, Seaborn), SQL (DuckDB), scikit-learn (Random Forest), Looker Studio dashboard, optional LLM layer for explanations.

## Key findings (from this analysis)
- Fraud is rare but costly: **8,213 fraud cases (0.129%)** worth about **12.06 billion** in transaction value.
- Fraud occurs **only in TRANSFER and CASH_OUT**. TRANSFER has the higher fraud rate (0.769% vs 0.184%); PAYMENT, CASH_IN and DEBIT had zero fraud.
- Fraud **rate** peaks between **3am and 5am (16-22%)**, because normal traffic is very low at night. The *count* of fraud cases is roughly flat across hours (about 270-375).
- Fraudulent transactions are much larger: average **1.47M vs 178K**, median **441K vs 75K**.
- Transactions above 500K are only about **5%** of volume but hold about **47%** of fraud cases. Fraud rate above 1M is **2.07%**.
- **97.6%** of fraudulent transfers/cash-outs empty the sender's account to zero (vs **42.7%** of normal ones).

![Model comparison](images/model_comparison.png)

## Model results (25% sample of TRANSFER + CASH_OUT, 30% test split)
| | Model A: amount, hour, type | Model B: + balance features |
|---|---|---|
| Fraud caught (recall) | 42.6% | **89.2%** |
| Precision | 5.0% | 37.4% |
| False alarms / missed fraud | 4,983 / 351 | 914 / 66 |
| PR-AUC | 0.244 | **0.824** |

**Why PR-AUC and not accuracy:** a model that always says "not fraud" scores 99.87% accuracy and catches nothing.

**Honest caveat:** the dataset notes say fraudulent transactions are cancelled in the simulation, so balance columns can leak information a real system would not have at decision time. Treat Model B as an **upper bound**. A lower alert threshold catches more fraud but creates more manual reviews; a bank should choose it by comparing the cost of a missed fraud with the cost of a review (threshold table is in the notebook).

## Recommendations
1. Add step-up checks (OTP, delay or manual review) for TRANSFER/CASH_OUT above 500K.
2. Flag transactions that drain an account to zero, especially at night (0-5am).
3. Tune the alert threshold using the cost of reviews vs the cost of missed fraud.

## AI layer
The notebook generates **reason codes** for each flagged transaction. If you set an `ANTHROPIC_API_KEY`, an LLM turns them into a short analyst note. AI drafts, I verify: every number in this README comes from my own queries.

## Dashboard
Looker Studio dashboard: **ADD YOUR PUBLISHED LINK HERE**

## About the outputs
The numbers and charts above come from my own run of this notebook on Kaggle (the full 6.4M-row file). The charts in `images/` are drawn from those query results.

## How to run
1. Open the notebook on Kaggle, add the PaySim dataset, **Run All**.
2. Or locally: `pip install -r requirements.txt`, download the CSV into this folder, run `fraud_analysis.ipynb`.
3. SQL versions of the queries are in `sql/fraud_queries.sql`.
