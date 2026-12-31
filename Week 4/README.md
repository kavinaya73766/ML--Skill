# WEEK 4 TASK

## Project Title: Electric Vehicle Price Prediction Using Ridge Regression

### 1. Objective
To build a machine learning model using Ridge Regression to predict the price of electric cars in India based on their features.

### 2. Dataset Details
- **Dataset Name:** EV Car India Dataset
- **File Name:** ev_car_India_dataset.csv
- **Target Variable:** Price
- **Dataset Type:** Electric Vehicle Dataset

### 3. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

### 4. Data Preprocessing
- Loaded the dataset using Pandas.
- Checked dataset shape and information.
- Analyzed statistical details.
- Checked missing values.
- Checked duplicate records.
- Converted categorical features into numerical values using One-Hot Encoding.
- Separated input features and target variable.

### 5. Model Building
- Split the dataset into 80% training data and 20% testing data.
- Applied StandardScaler for feature scaling.
- Built a Ridge Regression model.
- Trained the model using training data.
- Predicted electric vehicle prices.

### 6. Model Evaluation
The model was evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 7. Hyperparameter Tuning
Tested different Alpha values:
- 0.01
- 0.1
- 1
- 10
- 100

Compared the model performance using MAE, RMSE and R² Score to identify the best Alpha value.

### 8. Data Visualization
Created visualizations:
- Alpha vs R² Score
- Alpha vs RMSE
- Alpha vs MAE
- Actual Price vs Predicted Price

### 9. Result
The Ridge Regression model was trained to predict electric vehicle prices. Different Alpha values were compared to identify the best model performance.

### 10. Conclusion
This project helped to understand Ridge Regression, data preprocessing, feature scaling, model evaluation and hyperparameter tuning for predicting electric vehicle prices.
