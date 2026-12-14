# WEEK 1: SALES PREDICTION USING SIMPLE LINEAR REGRESSION

## 1. Objective
To understand and implement Linear Regression using a real-world retail dataset to predict sales based on numerical input features.

## 2. Dataset Details
- **Dataset Name:** Superstore Dataset – Final
- **Dataset File:** Sample - Superstore.csv
- **Dataset Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail transaction details such as Quantity, Discount, Sales, Profit, Category and Customer Segment.

## 3. Technologies Used
- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- Matplotlib

## 4. Implementation Steps

1. Import the required Python libraries.
2. Load the Superstore dataset using Pandas.
3. Display the first five rows using `head()`.
4. Check dataset shape, column names and data types.
5. Select Quantity and Sales separately for feature analysis.
6. Select Discount and Sales separately for feature analysis.
7. Select Quantity and Discount together as input features (X).
8. Select Sales as the target variable (y).
9. Split the dataset into training and testing sets using `train_test_split()`.
10. Create a Linear Regression model using `LinearRegression()`.
11. Train the model using `fit()`.
12. Predict sales values using `predict()`.
13. Evaluate the model using MAE and R2 Score.
14. Visualize actual and predicted sales using a scatter plot.

## 5. Input Features and Target Variable

**Input Features (X):**
- Quantity
- Discount

**Target Variable (y):**
- Sales

### Separate Feature Analysis
- Quantity vs Sales
- Discount vs Sales

## 6. Model Evaluation
The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average difference between actual and predicted sales.
- **R2 Score:** Measures how well the model explains variations in sales.

## 7. Visualization
A scatter plot is created using Matplotlib to compare actual sales and predicted sales.

- X-axis: Actual Sales
- Y-axis: Predicted Sales
- Color: Blue

## 8. Learning Outcomes
- Learned to load and explore datasets using Pandas.
- Understood input features and target variables.
- Learned training and testing data splitting.
- Implemented Linear Regression using Scikit-learn.
- Predicted sales values.
- Evaluated model performance using MAE and R2 Score.
- Visualized actual and predicted sales.

## 9. Conclusion
This project helped me understand the basic concept of Linear Regression and its application in sales prediction. I learned how to analyze input features, train a machine learning model, predict sales values, evaluate model performance and visualize the results.
