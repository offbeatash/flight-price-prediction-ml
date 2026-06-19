# Flight Price Prediction using Machine Learning

## Overview

This project focuses on predicting airline ticket prices using Machine Learning techniques. The objective is to analyze flight booking data, identify the factors affecting airfare, and build regression models capable of estimating flight prices accurately.

The project covers the complete machine learning workflow, including data preprocessing, exploratory data analysis, feature selection, model training, hyperparameter tuning, and performance evaluation.

---

## Dataset

The dataset contains flight booking information and ticket prices.

Features include:

- Airline
- Source City
- Destination City
- Departure Time
- Arrival Time
- Number of Stops
- Travel Class
- Duration
- Days Left Before Departure
- Price

Target Variable:

```text
Price
```

---

## Project Workflow

### 1. Data Preprocessing

- Loaded dataset using Pandas
- Checked missing values
- Encoded categorical features using Label Encoding
- Prepared data for machine learning models

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis using:

- Matplotlib
- Seaborn

Studied relationships between flight attributes and ticket prices.

### 3. Feature Selection

Applied Recursive Feature Elimination (RFE) using Linear Regression to identify the most important predictors affecting flight prices.

### 4. Model Development

Implemented and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5. Hyperparameter Tuning

Optimized Random Forest performance using:

- GridSearchCV
- RandomizedSearchCV

### 6. Model Evaluation

Models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Statsmodels
- Jupyter Notebook

---

## Project Structure

```text
flight-price-prediction-ml/
│
├── data/
│   └── Flight_Booking.csv
│
├── notebooks/
│   ├── 01_flight_price_prediction.ipynb
│   └── 02_feature_selection_rfe.ipynb
│
├── requirements.txt
├── README.md
```

---

## Machine Learning Models

### Linear Regression

Baseline regression model used for fare prediction and feature analysis.

### Decision Tree Regressor

Captures non-linear relationships between flight attributes and ticket prices.

### Random Forest Regressor

Ensemble learning algorithm that improves prediction accuracy and reduces overfitting.

---

## Feature Selection

Recursive Feature Elimination (RFE) was applied to determine the most influential features affecting airline ticket prices.

---

## Hyperparameter Optimization

Random Forest model performance was improved using:

- Randomized Search CV
- Grid Search CV

to identify optimal model parameters.

---

## Learning Outcomes

This project demonstrates:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Feature Selection (RFE)
- Regression Modeling
- Hyperparameter Tuning
- Model Evaluation
- End-to-End Machine Learning Workflow

---

## Future Improvements

- XGBoost Regressor
- LightGBM
- Flight Price Prediction Web App
- Real-Time Fare Prediction API
- Advanced Feature Engineering

---

## Author

Ashish Pise