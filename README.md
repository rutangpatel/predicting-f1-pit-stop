# F1 Pit Stop Prediction - Kaggle Playground Series S6E5

## Result
- Private Leaderboard Score: 0.95155
- Public Leaderboard Score: 0.95084 
- Rank: 776

## Approach
- 3-model ensemble: XGBoost + LightGBM + CatBoost
- Hyperparameter tuning with Optuna (30 trials per model)
- 10-fold Stratified CV with 3 seed averaging for stability
- Level 2 stacking via Logistic Regression meta-model
- Feature engineering: lag features, interaction features, frequency encoding
- Target encoding for Compound_Race interaction column
- External F1 dataset concatenated to training data

## Key Libraries
- XGBoost, LightGBM, CatBoost
- Optuna, scikit-learn, category_encoders
