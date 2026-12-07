# Write-Up: Telco Customer Churn (Week 1, Track B)

*AI & ML Internship Programme, London Success Academy · August 2026 (self-directed, completed September 2026)*

## 1. One-Page Write-Up

**Track and dataset.** Track B — Make a Prediction. Built a churn-prediction model over the standard IBM/Kaggle Telco Customer Churn dataset: 7,043 customers, 21 columns covering demographics, account details, and subscribed services.

**What I built.** A full classification pipeline: load and clean the data, split into train/test before touching the model, train and compare Logistic Regression and Random Forest classifiers, evaluate against a naive baseline, inspect the confusion matrix, and produce a ranked list of the 200 customers most likely to churn, scored honestly on held-out data.

### Decisions made and why

- TotalCharges was stored as text with 11 blank values, all belonging to brand-new customers (tenure = 0) who hadn't been billed yet. Filled with 0 rather than dropping the rows or leaving them as NaN, since 0 is the factually correct value here.

- Split the data into train/test before any modelling, and evaluated the ranked list on the held-out test set only — not the full dataset — to avoid an inflated hit-rate from the model partly memorising training customers' outcomes.

- Compared two models rather than settling on one. Logistic Regression matched (slightly beat) the Random Forest on this dataset, so I'd ship the simpler, more explainable model rather than the more complex one, since the complexity wasn't earning its keep.

- Framed the false-negative/false-positive tradeoff in business terms: a missed churner costs far more than a wasted retention call, so the model should be judged on catching genuine churners (recall), not on raw accuracy.

### What I'd do differently with another week

- Tune the classification threshold explicitly and show the recall/precision tradeoff at each setting, rather than only using the ranked-list approach to sidestep the threshold question.

- Add engineered features (e.g. charges-per-month-of-tenure) to see whether they close the gap between the Logistic Regression and Random Forest, which would help confirm or disprove my hypothesis about why the simpler model wins here.

- Test class-weighting or resampling (the target is imbalanced, ~26.5% churn) to see whether it improves recall on the churn class without materially hurting precision.

## 2. Results Summary

**Baseline (always predict 'will not leave'):** 73.46% accuracy.

**Logistic Regression:** 79.84% accuracy (+6.39 points over baseline), ROC AUC 0.8404.

**Random Forest:** 79.77% accuracy (+6.32 points over baseline), ROC AUC 0.8370.

**Confusion matrix (Random Forest, test set):** TN=936, FP=99, FN=186, TP=188. Recall on the churn class: 50%. Recall on the no-churn class: 90%.

**Top-200 ranked list (held-out test set, honest scoring):** 149 of the top 200 flagged customers actually churned — 74.5% precision, versus a 26.5% population churn rate. A 2.8x lift over calling customers at random.

**Top features driving predictions:** tenure, TotalCharges, MonthlyCharges, and Contract type dominate, in that order.

## 3. Break Report

**"It worked" is not a finding — three specific things I tried to break:**

#### Break attempt 1 — which class does the model get wrong most often, and does that matter?

The model is noticeably better at identifying customers who will stay (90% recall) than customers who will leave (50% recall). It misses roughly half of genuine churners at the default 0.5 probability threshold. This is the class that matters more commercially, and it's exactly the class the model is weakest on.

#### Break attempt 2 — was the accuracy ever suspiciously good?

Yes. My first version of the top-200 list scored the full dataset (including customers the model was trained on) rather than the held-out test set, and the apparent precision came out above 97% — implausibly good. Re-running it on the test set only brought this down to a more honest 74.5%. Left unchecked, this would have been a dishonestly inflated number in the final deliverable.

#### Break attempt 3 — what kind of customer does it consistently misjudge?

Customers with very short tenure but a long-term contract (e.g. someone who signed a two-year contract last month) are the hardest cases: tenure signals high risk, contract length signals low risk, and there's very little history on that specific customer to resolve the conflict. I'd expect real-world performance to be weakest on exactly this customer profile.

## 4. One Honest Paragraph

What I still don't understand: I can see that Logistic Regression matched or slightly beat the Random Forest on this dataset, and I can name the top features, but I don't have a solid, tested explanation for why the simpler linear model wasn't beaten by the more flexible ensemble method. My working theory is that the strongest signals (tenure, charges, contract length) are close enough to linearly related to churn risk that the Random Forest's capacity to model non-linear interactions isn't earning much here — but I haven't actually tested that theory (e.g. by adding explicit interaction terms to the logistic model and checking whether the gap closes), so I'm stating it as a hypothesis, not a finding.
