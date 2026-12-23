# Novaritis_breast_cancer_model
Predicts progression-free survival in metastatic breast cancer from the first 99 days of treatment. Gradient-boosted survival models (XGBoost Cox, LightGBM) and a Cox baseline are rank-averaged within each STUDYTYPE. Validated with per-stratum C-index, with SHAP used to find early progression drivers.
