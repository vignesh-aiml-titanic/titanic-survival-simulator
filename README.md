# titanic-survival-simulator
Interactive Streamlit app that estimates a Titanic passenger's survival probability from class, age, gender and fare using Logistic Regression, with feature impact charts.
# Titanic Survival Probability Simulator

## Problem Statement
An interactive app where users select passenger class, age, gender and fare to estimate survival probability using Logistic Regression, with feature impact charts.

## Team
- Member 1: Roll No. 19 (Data cleaning & EDA)
- Member 2: Roll No. 20 (Model training & evaluation)
- Member 3: Roll No. 21 (Streamlit app & documentation)

Mentors: Pardha Saradhi, Rajesh, Srikanth

## Dataset
Titanic dataset (train_and_test2.csv), 1309 records.
Download link: add your Kaggle link here.

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Streamlit

## Folder Structure
- notebooks/ : EDA and model training
- src/ : saved model and helper code
- app/ : Streamlit app
- docs/ : final report PDF and PPT

## How to Run
pip install -r requirements.txt
streamlit run app/app.py
