# Credit Risk Scorecard \& Portfolio Profitability Optimizer

## Project Overview

An end-to-end retail banking credit risk analytics framework demonstrating the translation of complex machine learning probabilities of default (PD) into an actionable 300–900 Credit Scorecard and an optimized Underwriting Policy.

### Key Business Achievements:

* **Champion Model:** Logistic Regression (AUC: **72.88%**) selected over XGBoost (AUC: **70.87%**) for regulatory (RBI/Basel III) compliance and high explainability.
* **Financial Optimization:** Discovered the optimal credit score cut-off (**550**) to maximize net interest spread while keeping the overall Non-Performing Asset (NPA) rate at a controlled **5.48%**.
* **Projected Portfolio Profit:** Maximizes Net Portfolio Profit to **₹3.51 Crores (₹35,096,505)** on a test book of 3,000 borrowers.

\---

## Underwriting \& Pricing Strategy (3-Tier Framework)

|Underwriting Tier|Score Band|% of Book|Segment NPA|Credit Policy Action|
|-|-|-|-|-|
|**Tier 1: Prime**|`>= 625`|27.8%|2.9%|Auto-Approve at Standard APR (11% Spread)|
|**Tier 2: Near-Prime**|`550 - 624`|47.0%|7.0%|Approve with Risk-Based Pricing (+2% APR)|
|**Tier 3: High-Risk**|`< 550`|25.2%|18.1%|Auto-Reject (Expected Loss exceeds margin)|

\---

## Deliverables in this Launch Pack:

1. **`Ritam\_Credit\_Risk\_Simulator\_Final.xlsx`**: Interactive Excel model featuring dynamic LGD/NIM inputs, live formulas (`SUMIFS`, `COUNTIFS`), and integrated risk vs. profit charts.
2. **`Ritam\_Credit\_Policy\_Memo.pdf`**: A professional, executive-ready 1-page PDF summarizing the model results, financial trade-offs, and policy rules.
3. **`Ritam\_Credit\_Policy\_Dashboard.png`**: High-resolution visualization dashboard designed for LinkedIn/Portfolio sharing.
4. **`credit\_scorecard\_results.csv`**: Full dataset including engineered credit metrics, predicted PDs, and calculated credit scores.

