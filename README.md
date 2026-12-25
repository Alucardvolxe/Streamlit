# Telco Customer Churn Predictor

A Streamlit app that estimates whether a telecom customer is likely to leave.

## Features
- Single prediction from a form, or bulk prediction from a CSV file
- A choice of model: logistic regression, XGBoost, SVC, gradient boosting, KNN, random forest
- Data descriptions and a small dashboard

## Technologies Used
Python, Streamlit, scikit-learn, XGBoost, pandas, Matplotlib, Seaborn

## Setup
```bash
pip install -r requirements.txt
streamlit run app.py
```
The login is a demo only; its credentials are in `auth.py`.

## Things I Would Do Differently
- Use the selected model for predictions; the app currently always predicts with one saved pipeline
- Report accuracy, recall and F1 for each model
- Replace the hard-coded login
