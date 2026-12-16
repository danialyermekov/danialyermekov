# Danial Yermekov

**Junior Data Scientist / ML Engineer** · Astana, Kazakhstan

I work on classic machine learning for tabular data: careful validation, leakage control,
feature engineering, gradient boosting, and taking a model from a notebook to a tested service.
Open to **Junior Data Scientist / ML Engineer** roles.

[LinkedIn](https://www.linkedin.com/in/danial-yermekov) · [yermekovdanial@gmail.com](mailto:yermekovdanial@gmail.com) · [Telegram @danialermekov](https://t.me/danialermekov) · [CV](https://drive.google.com/drive/folders/1MLZvUa3ReQ9LJRaQ0AGPLE4LuZTEkYy3?usp=sharing)

## Featured Projects

### [Home Credit Default Risk](https://github.com/danialyermekov/home-credit-default-risk)

Credit default prediction on 307K loan applications and six related history tables.

- Multi-table feature engineering, accepted or rejected one experiment at a time on 5-fold CV
- Frozen 15% holdout that stayed unread during feature work and tuning
- CatBoost + LightGBM + XGBoost ensemble: **0.793 ROC-AUC on holdout**, **0.791 on Kaggle private LB**
- SHAP-based feature pruning, Optuna tuning
- Serving layer: offline feature materialization into PostgreSQL, FastAPI prediction service, Docker, CI

`Python` `pandas` `CatBoost` `LightGBM` `XGBoost` `Optuna` `SHAP` `MLflow` `FastAPI` `PostgreSQL` `Docker`

### [Railway Ticket Demand Forecast](https://github.com/danialyermekov/railway-ticket-forecast) · KTZ internship

Demand forecasting for Kazakhstan Temir Zholy, built during my ML internship.

- ~6.2M raw records; separate direct forecasts 3, 10 and 30 days ahead
- Time-based train / validation / test split, compared against lag and moving-average baselines
- Lag, calendar, holiday, route geography and historical weather features
- CatBoost with SHAP-based feature selection: **WAPE 0.36–0.40, about 21% lower than the best naive baseline**
- Error analysis by demand level, route and date

`Python` `pandas` `CatBoost` `LightGBM` `Optuna` `SHAP`

### [CareerFlow](https://github.com/danialyermekov/careerflow) · [careerflow.live](https://careerflow.live)

Which IT profession fits your skills, measured against vacancies open to Kazakhstan, collected daily.

- Daily GitHub Actions pipeline: tech vacancies from three job boards, profession and skill extraction by rules, 30-day market profiles
- Ranks 20 professions by skill match and market demand; ranking checked on labelled profiles
- Learning plan with up to three free courses per skill, refreshed weekly from Stepik, Microsoft Learn, Coursera and a hand-picked list
- SQL and Python practice in the browser (sql.js, Pyodide); optional AI assistant that answers from the user's results
- Started as a team project of three (I owned the ML and the backend); the current version replaced the classifier with live vacancy data

`Python` `FastAPI` `PostgreSQL` `React` `Docker` `GitHub Actions` `Pyodide`

### [xG Prediction](https://github.com/danialyermekov/xg-prediction) · in progress

Expected-goals model on 45,869 shots from Wyscout open event data.

- Chronological CV with match-level blocks and a held-out final block
- CatBoost model judged by log loss, Brier score and ROC-AUC, with each feature group added as a separate experiment
- FastAPI inference service, pytest, mypy strict, ruff and pre-commit, MLflow tracking

`Python` `CatBoost` `MLflow` `FastAPI` `pytest` `mypy`

## Skills

**Machine learning:** scikit-learn, CatBoost, LightGBM, XGBoost, Optuna, SHAP, MLflow

**Data:** Python, SQL, pandas, NumPy, PostgreSQL

**Engineering:** FastAPI, Docker, Git, GitHub Actions, pytest, mypy, ruff
