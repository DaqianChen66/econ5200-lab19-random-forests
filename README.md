# econ5200-lab19-random-forests
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

Compare regression models on the California Housing dataset and examine which features influence their predictions.

## Methodology

- Corrected a comparison that scored the random forest on training data while scoring the other models on held-out data.
- Compared the forest's training impurity importance (MDI) with permutation importance on the test set.
- Tuned the forest with three-fold cross-validation and compared its test results with Ridge and XGBoost.
- Used SHAP to summarize XGBoost's predictions and explain three individual predictions with waterfall plots.

## Key Findings

- The default forest's R² fell from 0.9735 on training data to 0.8046 on test data. On the same test rows, the single tree scored 0.6228 and Ridge scored 0.5759.
- Median income ranked first on both forest importance measures. Average occupancy fell from second in MDI to fourth in permutation importance, behind latitude and longitude. These rankings describe model behavior and do not establish policy effects.
- The tuned forest achieved a test R² of 0.8094. XGBoost reached 0.8339 and reduced RMSE by about $3,330 relative to the tuned forest.
- Latitude had the highest mean absolute SHAP value for XGBoost. The worked SHAP summary function matched all 48 checked values across three test cases.

## Files

- [Lab 19 notebook](lab_ch19_diagnostic.ipynb)
