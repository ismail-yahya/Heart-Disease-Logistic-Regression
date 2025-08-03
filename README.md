# Heart Disease Prediction using Logistic Regression

## Project Description

This project aims to build a machine learning model to predict the likelihood of heart disease in individuals based on health and demographic features, using the Logistic Regression algorithm.

Dataset source: [Kaggle - Personal Key Indicators of Heart Disease](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease/data)

## Workflow

1. **Import Libraries and Data**

   - Load the dataset from `heart_2020_cleaned.csv`.
   - Import essential libraries: pandas, numpy, matplotlib, seaborn, scikit-learn.

2. **Data Exploration**

   - Display dataset info and check for missing values.
   - Show descriptive statistics.
   - Visualize relationships between features and heart disease.

3. **Data Preprocessing**

   - Encode categorical columns (Label Encoding for binary columns, One-Hot Encoding for multi-class columns).
   - Split the data into training and testing sets.

4. **Model Building and Training**

   - Use Logistic Regression as the classification algorithm.
   - Train the model on the training data.

5. **Model Evaluation**

   - Evaluate using accuracy, recall, precision, F1-score, and confusion matrix.
   - Address class imbalance if needed (e.g., using `class_weight='balanced'`).

6. **Model Saving**
   - Save the trained model using joblib.

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- joblib

Install all requirements using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## How to Run

1. Place the dataset file `heart_2020_cleaned.csv` in the `2020` folder.
2. Open and run all cells in the Jupyter Notebook `HeartDiseasePrediction.ipynb`.
3. The trained model will be saved as `heart_disease_model.pkl`.
