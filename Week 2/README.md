# Customer Churn Prediction Using Logistic Regression

## Project Description
This project uses Machine Learning and Logistic Regression to predict whether a customer will leave a company or continue using its services. The model is trained using the Telco Customer Churn dataset.

## Objective
To build a Logistic Regression model that predicts customer churn based on customer details such as tenure, monthly charges, total charges, contract type, and internet service.

## Dataset Details
- **Dataset Name:** Telco Customer Churn
- **File Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv
- **Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Algorithm Used
**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification. It predicts whether a customer will churn (Yes) or stay (No).

## Features Used
- Tenure
- Monthly Charges
- Total Charges
- Contract
- Internet Service

**Target Variable:** Churn

## Implementation Steps
1. Import the required Python libraries.
2. Load the customer churn dataset.
3. Display the first five records.
4. Select input features and target variable.
5. Handle missing values.
6. Convert categorical data into numerical values.
7. Split the dataset into 80% training and 20% testing data.
8. Apply feature scaling.
9. Train the Logistic Regression model.
10. Predict customer churn values.
11. Calculate model accuracy.
12. Display the classification report and confusion matrix.

## Expected Output
- First five rows of the dataset.
- Preprocessed dataset.
- Predicted customer churn values (Yes/No).
- Model accuracy.
- Classification report.
- Confusion matrix.

## Conclusion
This project successfully implements Logistic Regression to predict customer churn. It helps identify customers who may leave a company and supports better customer retention strategies.
