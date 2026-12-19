# FraudAnalyst
Card Fraud Analytics &amp; Dispute Operations  Two connected, end-to-end projects built on simulated credit card data:  Fraud detection pipeline (Python): transaction simulation, leakage-safe feature engineering, time-based validation, logistic regression vs XGBoost, and an alert threshold chosen by cost. Dispute and chargeback operations work
# Card Fraud Analytics & Dispute Operations

Two connected, end-to-end projects built on **simulated** credit card data:

1. **Fraud detection pipeline (Python):** transaction simulation, leakage-safe feature engineering, time-based
   validation, logistic regression vs XGBoost, and an alert threshold chosen by cost.
2. **Dispute and chargeback operations workbook (Excel):** a formula-driven case-management summary with SLA
   breach flags, open-case aging, win rates by reason code and analyst workload.

> **All data is simulated.** Fraud is injected from rules (online, foreign, night-time, high amounts, bursts on a
> compromised card), so the numbers show that the pipeline works, **not** how a model would perform on real card data.
> SLA values are assumptions for the exercise, not regulations or any bank's policy.

![Fraud patterns](images/01_fraud_patterns.png)

## 1. Fraud detection

**Approach**
- 60,591 simulated transactions over 90 days, 1.8% fraud (1,090 cases).
- **Past-only features** per card: transactions in the last 1h and 24h, minutes since the last transaction, amount versus
  the card's running average, first-time merchant, plus hour, channel, merchant category and foreign flag.
  A unit test checks that no feature sees the current or a later transaction.
- **Time-based split** (no random shuffling): days 0-55 train, 55-70 validation, 70-90 final test (13,458 transactions,
  254 frauds).
- **Alert threshold chosen on validation data only** by minimising cost, where cost = value of frauds not alerted +
  USD 4 assumed review cost per alert (alerted frauds are assumed stopped).
- Imbalance handled with class weights (logistic regression) and `scale_pos_weight` (XGBoost).

**Results on the held-out final 20 days**

| Metric | Logistic regression | XGBoost |
|---|---|---|
| PR-AUC (random = 0.019) | 0.543 | 0.542 |
| ROC-AUC | 0.917 | 0.910 |
| Alerts at cost-optimal threshold | 1,103 (8.2%) | 2,361 (17.5%) |
| Precision / recall at that threshold | 17.7% / 76.8% | 9.1% / 84.3% |
| Frauds caught if only the top 1% of transactions are reviewed | 36.6% (precision 69.4%) | 39.8% (precision 75.4%) |
| Cost with model vs no model (USD) | 9,137 vs 50,829 | 13,036 vs 50,829 |
| Net saving (USD) | 41,692 | 37,793 |

![Precision-recall](images/02_precision_recall.png)

**Reading the results honestly**
- The two models are about equal. The simpler logistic regression has the lower cost, so extra model complexity did not
  pay off here.
- The cost-optimal thresholds produce alert rates of 8-18%, far more than an operations team could review. The
  "top 1% reviewed" row shows performance under a realistic review capacity.
- The most important features (recent transaction velocity, channel, foreign flag) are the patterns that were injected
  into the simulation, so importance confirms the generator rather than discovering real fraud behaviour.

| Threshold chosen on validation | Feature importance |
|---|---|
| ![Threshold cost](images/03_threshold_cost.png) | ![Feature importance](images/04_feature_importance.png) |

## 2. Dispute and chargeback operations workbook

`results/Dispute_Operations_Workbook.xlsx` holds 1,411 simulated dispute cases (fraud and merchant disputes) created
from the transactions, with 7,102 formulas and no errors. Sheets: **Summary**, **Cases**, **Assumptions**, **Notes**.

- **Cases:** inputs plus formulas for days to acknowledge, days to provisional credit, days open, SLA flag and aging bucket.
- **Summary (all formulas):** open and closed counts, chargeback win rate, amount recovered and lost, SLA breaches, open
  aging buckets, results by reason code and open cases per analyst.
- **Assumptions (editable):** acknowledge within 2 days, provisional credit within 10 days for fraud cases, resolve within
  45 days. Changing them recalculates every flag.

Sample output: 588 open and 823 closed cases; chargeback win rate 70.1% (548 won, 234 lost); USD 65,133 recovered and
USD 22,339 lost; 656 cases with at least one SLA breach; open-case aging of 180 / 180 / 126 / 102 cases across
0-15 / 16-30 / 31-45 / 46+ days. The summary was cross-checked against an independent pandas calculation.

## Run it

```bash
pip install -r requirements.txt
python -m src.train_eval        # trains models, writes results/metrics.json and images/
python -m src.disputes          # writes results/Dispute_Operations_Workbook.xlsx
python -m pytest -q             # 9 tests
```

Formulas in the workbook calculate when opened in Excel. To pre-calculate them in a script, recalculate with LibreOffice.

## Layout

```
src/simulate.py      transaction simulator + past-only features
src/train_eval.py    time split, models, cost-based threshold, charts
src/disputes.py      dispute case simulator + Excel workbook
tests/               feature leakage, split, cost logic, dispute-case rules
results/             metrics.json, workbook
data/                2,000-row sample of the simulated transactions
```

## Glossary

- **Chargeback:** the card issuer reverses a disputed payment and takes the money back from the merchant's bank.
- **Representment:** the merchant contests the chargeback with evidence.
- **Provisional credit:** a temporary credit to the cardholder while a dispute is investigated.
- **Friendly fraud:** a cardholder disputes a purchase they actually made.
- **Card-not-present (CNP):** an online or phone purchase without the physical card.

## Limitations

- Simulated data and assumed costs and SLAs; results do not transfer to real portfolios.
- One simulated dataset and one split; no repeated runs or confidence intervals.
- No explainability tooling (for example SHAP), model monitoring or drift checks.
- The dispute workflow is simplified: no representment stage detail, networks' reason codes or regulatory timelines.

## Next steps

Repeated time-based cross-validation, SHAP explanations, a Power BI dashboard on the case data, and testing on a real
public fraud dataset.
