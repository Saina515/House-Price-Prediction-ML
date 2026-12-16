# House-Price-Prediction-ML
A machine learning project for house price prediction using Linear Regression and Random Forest, achieving an R² score of 0.8940 on the test set.
A Machine Learning project focused on predicting residential house prices using the Ames Housing dataset. This project implements and compares Linear Regression and Random Forest models, evaluates their performance, and explores Feature Engineering techniques.

Project Overview

The goal of this project is to predict house sale prices based on various property characteristics, including:

- Overall quality and condition
- Living area and lot size
- Number of bedrooms and bathrooms
- Garage and basement features
- Construction year
- Neighborhood and location-related attributes

Dataset

- Dataset: Ames Housing Prices
- Number of Records: 1,460
- Total Columns: 81
- Target Variable: "SalePrice"
- Input Features: 79 features (excluding "Id" and "SalePrice")

Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

Machine Learning Workflow

1. Data loading and exploration
2. Handling missing values
3. Separating numerical and categorical features
4. Data preprocessing
5. Train-test splitting
6. Model training and evaluation
7. Feature Engineering
8. Model comparison and visualization
9. Saving trained models and evaluation results

Models Implemented

Three model configurations were evaluated:

- Linear Regression
- Random Forest Regressor
- Random Forest Regressor with Feature Engineering

The Random Forest models use 200 estimators and a fixed random state of 42.

Model Evaluation Results

All models were evaluated using the same test split.

Model| MAE| RMSE| R² Score
Linear Regression| $18,288.18| $29,473.87| 0.8867
Random Forest| $17,412.83| $28,512.65| 0.8940
Random Forest + Feature Engineering| $17,443.88| $29,350.65| 0.8877

Best Model

The original Random Forest model achieved the best overall performance:

- R² Score: 0.8940
- MAE: $17,412.83
- RMSE: $28,512.65

The R² score indicates that the model explains approximately 89.4% of the variance in house prices on the test set.

Feature Engineering

Three additional features were created:

- "TotalSF": Combined basement and above-ground floor areas.
- "TotalBathrooms": Total bathrooms, including half bathrooms.
- "TotalPorchSF": Combined porch and deck areas.

In this experiment, Feature Engineering did not improve the original Random Forest model's performance.

Model Saving

The trained models were saved using Joblib:

- "linear_regression_model.joblib"
- "random_forest_model.joblib"
- "random_forest_engineered_model.joblib"

Evaluation results were also exported to a CSV file.

Project Structure

House-Price-Prediction-ML/
│
├── Predicting the house prices.ipynb
├── README.md
├── requirements.txt
│
└── outputs/
    ├── plots/
    ├── models/
    └── model_evaluation_results.csv

How to Run

1. Clone or download this repository.
2. Install the required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn joblib

3. Download the Ames Housing "train.csv" dataset.
4. Open the Jupyter Notebook.
5. Run the notebook cells in order.
6. Select the downloaded "train.csv" file when prompted.

Project Goal

This project demonstrates the practical application of supervised machine learning for regression tasks, including data preprocessing, model comparison, feature engineering, and performance evaluation.

---

Author: Saina Bagheri

Project: House Price Prediction | Machine Learning

