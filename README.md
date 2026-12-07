# Financial-Stress-Prediction
Machine learning project predicting 30-day liquidity stress from mobile-money behaviour: 4 models compared, 74 lean features, and honest test evaluation.
## Summary: 
This project predicts whether a mobile-money customer will face liquidity stress in the next 30 days, using six months of their deposits, withdrawals, payments and balances. We engineered 74 behaviour features and compared four models: logistic regression, decision tree, random forest and gradient boosting. Gradient boosting performed best (test AUC 0.903). At the chosen cut-off it flags about 16% of customers, and about 60% of those flagged are truly stressed, while about 63% of all stressed customers are caught. The model doesn't use age, gender or region, and results were the same without them.
## Team:

| Student ID | GitHub | What they contributed | Where |
|---|---|---|---|
| INC-2026-025229 | [@Williamsdthird](https://github.com/Williamsdthird) | Project lead; full pipeline, README | `financial_stress_pipeline.ipynb` |
| INC-2026-069472 | [@Bukoyeadex](http://github.com/Bukoyeadex) | Feature engineering (Step 04) | `STEP 04 - FEATURE ENGINEERING - LEAN VERSION (74 FEATURES).ipynb` |
| Teammate Name | [@their-handle](https://github.com/their-handle) | Model comparison (Step 07) | `contributions/their-name/` |
| Teammate Name | [@their-handle](https://github.com/their-handle) | Model comparison (Step 07) | `contributions/their-name/` |
| Teammate Name | [@their-handle](https://github.com/their-handle) | Model comparison (Step 07) | `contributions/their-name/` |
| Teammate Name | [@their-handle](https://github.com/their-handle) | Model comparison (Step 07) | `contributions/their-name/` |
