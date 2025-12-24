# Titanic Survival Prediction using Logistic Regression

## Short Description
This project predicts the survival of Titanic passengers using Logistic Regression.
It involves data cleaning, preprocessing, model training, and evaluation.

## Objective
- Predict the target variable `Survived` from passenger features.
- Handle missing values and categorical data.
- Evaluate model performance using **Accuracy** and **Confusion Matrix**.
- Visualize relationships and model results.

## Dataset
- File: `titanic.csv`
- Features: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`
- Target: `Survived`
- Data cleaning:
  - Dropped columns: `Ticket`, `Cabin`, `Name`, `Embarked`
  - Filled missing `Age` values with median per `Pclass`
  - Converted `Sex` to numeric (male=0, female=1)

## Tools & Libraries
- Python
- Jupyter Notebook
- pandas, seaborn, matplotlib
- scikit-learn (LogisticRegression, train_test_split, metrics)

## Methodology / Steps
1. Load dataset using pandas.
2. Explore data: countplots for `Survived`, `Sex`, `Pclass`, heatmap for missing values.
3. Clean data: drop unnecessary columns, fill missing values, encode categorical data.
4. Split data into features (X) and target (y).
5. Train-test split (70%-30%).
6. Train Logistic Regression model.
7. Predict on test set and evaluate using Accuracy and Confusion Matrix.
8. Visualize confusion matrix with heatmap.

## Results
- Confusion matrix visualizes predicted vs actual values.
- Accuracy score measures model performance.
- Visualizations show data distribution and model results.


