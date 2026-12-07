# Telco Customer Churn Prediction

A subscription business only finds out customers are leaving after they've gone, and its retention team can make about 200 calls a month. This model ranks every customer by churn risk so those calls go where they matter most.

**Tech:** Python · pandas · scikit-learn · matplotlib

## Results

| Model | Accuracy | ROC AUC |
|---|---|---|
| Baseline (always predict "stays") | 73.5% | n/a |
| **Logistic Regression** (recommended) | **79.8%** | **0.840** |
| Random Forest | 79.8% | 0.837 |

- **2.8x lift:** 149 of the top 200 flagged customers (74.5%) really did churn, against a 26.5% base rate. This was scored on held-out customers only.
- **Leakage caught:** an early version scored customers the model had trained on and showed an implausible 97% precision. It was corrected before delivery.
- **Business framing:** a missed churner costs a customer's lifetime value, while an unneeded call costs a few minutes, so recall matters more than accuracy.
- **Main drivers:** tenure, total charges, monthly charges and contract type.

## Files

| File | Contents |
|---|---|
| `telco_churn.ipynb` | Full pipeline: cleaning, train/test split, models, evaluation, ranked list |
| `WRITEUP.md` | Decisions, results, break report and open questions |
| `top_200_highest_risk.csv` | The ranked deliverable: customer ID, churn probability and actual outcome |

## Run it

```bash
pip install pandas scikit-learn matplotlib
jupyter notebook telco_churn.ipynb
```

The [IBM Telco Customer Churn dataset](https://github.com/IBM/telco-customer-churn-on-icp4d) (7,043 customers) is loaded directly from GitHub.

## Next steps

- Tune the decision threshold and plot the precision-recall trade-off.
- Test class weighting to improve recall on churners (currently 50%).
- Add SHAP explanations for individual predictions.
