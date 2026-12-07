# Financial-Stress-Prediction
Machine learning project predicting 30-day liquidity stress from mobile-money behaviour: 4 models compared, 74 lean features, and honest test evaluation.
## Summary: 
This project predicts whether a mobile-money customer will face liquidity stress in the next 30 days, using six months of their deposits, withdrawals, payments and balances. We engineered 74 behaviour features and compared four models: logistic regression, decision tree, random forest and gradient boosting. Gradient boosting performed best (test AUC 0.903). At the chosen cut-off it flags about 16% of customers, and about 60% of those flagged are truly stressed, while about 63% of all stressed customers are caught. The model doesn't use age, gender or region, and results were the same without them.
## Team:

| Contributors | GitHub | What they contributed |
|---|---|---|
| Edidiong Williams | [@Williamsdthird](https://github.com/Williamsdthird) | Project lead; STEPS_01_02_03_05_06, README |
| Adeola Bukoye | [@Bukoyeadex](http://github.com/Bukoyeadex) | Feature engineering (Step 04) |
| Ajayi Temitope | [@temitopeajayi539-dotcom](https://github.com/temitopeajayi539-dotcom) | Training the 4 models (Step 07) |
| Odia Splendid | [@Splendid-pro](https://github.com/Splendid-pro) |  Comparing/evaluating the 4 models (Step 08) |
| Ojo Ifeoluwa | [@Shopwithife](https://github.com/Shopwithife) | Best model + threshold optimization (step 09 |
| Cliffordstanley085 | [@3ricker](https://github.com/3ricker) | Final model + one test report (Step 10) |
