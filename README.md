# Task 3: Linear Regression - House Price Prediction

## Objective
[cite_start]The goal of this task is to implement and understand both simple and multiple linear regression models[cite: 49]. [cite_start]This project involves predicting house prices based on features like area, bedrooms, and bathrooms using statistical modeling[cite: 56].

## Tools Used
- [cite_start]**Pandas**: For data loading and preprocessing[cite: 49].
- [cite_start]**Scikit-learn**: For splitting the dataset, training the regression model, and evaluation[cite: 49, 53].
- [cite_start]**Matplotlib**: For visualizing the regression line and actual data points[cite: 49, 55].

## Implementation Steps
1. [cite_start]**Data Preprocessing**: Imported the `Housing.csv` dataset and handled missing values[cite: 51].
2. [cite_start]**Train-Test Split**: Divided the data into training (80%) and testing (20%) sets to ensure model validation[cite: 52].
3. [cite_start]**Model Training**: Fitted a Linear Regression model using `sklearn.linear_model`[cite: 53].
4. [cite_start]**Evaluation**: Calculated key performance metrics to measure accuracy[cite: 54].

## Model Evaluation Metrics
After running the model, the following metrics were obtained:
- **Mean Absolute Error (MAE)**: [Insert your MAE value here]
- **Mean Squared Error (MSE)**: [Insert your MSE value here]
- **R-squared ($R^{2}$)**: [Insert your R2 score here]



## Key Findings
- [cite_start]**Coefficients**: The coefficients represent the estimated change in house price for every one-unit increase in the feature (e.g., square footage)[cite: 55].
- [cite_start]**Regression Fit**: The $R^{2}$ score indicates how well the independent variables explain the variance in house prices[cite: 62].

## Citations & References
- [cite_start]**Dataset**: [House Price Prediction Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)[cite: 56].
- **Libraries**:
  - Scikit-learn: Pedregosa et al., JMLR 12, pp. 2825-2830, 2011.
  - Pandas: Wes McKinney, Data structures for statistical computing in Python, 2010.
- [cite_start]**Internship Program**: Task assigned by Elevate Labs AI & ML Internship[cite: 44, 45].

---
[cite_start]*Note: This project was completed as part of the Elevate Labs AI & ML Internship requirements[cite: 46].*