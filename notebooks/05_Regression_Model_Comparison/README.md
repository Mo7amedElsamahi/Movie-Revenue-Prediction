MEMBER 5 HANDOVER - MOVIE REVENUE PREDICTION

Included:
- Regression_Models.ipynb: Member 5 notebook with all seven regression models.
- Model_Results.csv: actual test values and predictions from all seven models.
- Train_Data.csv: 80% training split, random_state=42, 29 prepared features + log_revenue.
- Test_Data.csv: 20% held-out test split, same 29 prepared features + log_revenue.
- README_Handover.txt: this file.

Important:
1. These train/test CSVs contain the raw selected columns plus 20 binary genre columns (29 features total). They are NOT OneHotEncoded/StandardScaled. Fit preprocessing within a sklearn Pipeline during GridSearchCV to avoid leakage.
2. The original split is test_size=0.20, random_state=42, matching the Member 5 notebook workflow.
3. Do not use the test data for GridSearchCV or model selection. Use training data with cross-validation, then evaluate the selected model once on the held-out test set.
4. Target variable is log_revenue, so all metrics are in logarithmic units.

Models implemented in Regression_Models.ipynb:
Original:
- Polynomial Regression (degree 2 on numerical features only)
- Support Vector Regression (SVR, RBF kernel, C=1.0, epsilon=0.1)
- Neural Network Regression (MLPRegressor, hidden layers 64/32)
- Decision Tree Regression (base tree model, default params)

Newer model versions (Bonus B1 - upgraded Decision Tree variants):
- Random Forest Regressor (n_estimators=100, random_state=42) - bagging of Decision Trees
- Extra Trees Regressor (n_estimators=100, random_state=42) - randomized ensemble of Decision Trees
- Gradient Boosting Regressor (n_estimators=100, learning_rate=0.1, max_depth=3, random_state=42) - boosted Decision Trees

Results on the held-out test set (log_revenue):
- SVR: MAE 1.0542, MSE 2.2371, RMSE 1.4957, R2 0.5406
- Gradient Boosting Regressor: MAE 1.0786, MSE 2.3359, RMSE 1.5284, R2 0.5203
- Random Forest Regressor: MAE 1.0579, MSE 2.3646, RMSE 1.5377, R2 0.5144
- Extra Trees Regressor: MAE 1.0559, MSE 2.3961, RMSE 1.5479, R2 0.5080
- Linear Regression baseline (Member 4): MAE 1.1757, MSE 2.7388, RMSE 1.6549, R2 0.4376
- Decision Tree Regression: MAE 1.2849, MSE 3.2982, RMSE 1.8161, R2 0.3227
- Neural Network Regression: MAE 2.0523, MSE 6.4793, RMSE 2.5454, R2 -0.3305
- Polynomial Regression: MAE 1.9296, MSE 7.2269, RMSE 2.6883, R2 -0.4840

Notes:
- The base Decision Tree overfits significantly (R² = 0.3227), confirming the need for ensemble methods.
- All three ensemble tree variants (Random Forest, Extra Trees, Gradient Boosting) outperform the base Decision Tree and the Linear Regression baseline.
- The newer model versions satisfy Bonus B1: ensemble Decision Tree variants as upgraded versions of the basic Decision Tree (CART).
- No GridSearchCV tuning is included in the Member 5 notebook; hyperparameter tuning is for Member 6.
