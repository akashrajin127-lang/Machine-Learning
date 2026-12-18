# Simple Linear Regression using Python

## Project Overview

This project implements **Simple Linear Regression** using Python and Machine Learning libraries. It predicts sales based on the quantity of products using the Sample Superstore dataset.

## 1. Objective

To build a simple linear regression model that identifies the relationship between product quantity and sales and predicts sales values.

## 2. Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 3. Dataset

**Dataset:** Sample - Superstore.csv

The dataset contains sales information about products.

- **Input Feature (X):** Quantity
- **Target Variable (Y):** Sales

## 4. Project Workflow

1. Import the required Python libraries.
2. Load the Superstore dataset using Pandas.
3. Select Quantity as the input feature.
4. Select Sales as the target variable.
5. Split the dataset into training and testing sets (80% training and 20% testing).
6. Create a Linear Regression model.
7. Train the model using `fit()`.
8. Predict sales using `predict()`.
9. Compare actual and predicted sales.
10. Visualize the results using a scatter plot and regression line.

## 5. Algorithm

**Simple Linear Regression**

The linear regression equation is:

Y = mX + C

Where:
- Y = Predicted Sales
- X = Quantity
- m = Slope
- C = Intercept

## 6. Visualization

The project uses Matplotlib to display:

- Blue dots – Actual sales values.
- Red line – Predicted regression line.

## 7. Expected Output

- Actual sales values
- Predicted sales values
- Scatter plot with regression line

## 8. How to Run the Project

1. Install the required libraries:

```bash
pip install pandas matplotlib scikit-learn
```

2. Keep the dataset `Sample - Superstore.csv` in the project folder.

3. Open `SimpleLinearRegression.ipynb` in Jupyter Notebook or Google Colab.

4. Run all cells sequentially.
Output:



<img width="820" height="561" alt="image" src="https://github.com/user-attachments/assets/f60a1abf-89d3-4171-9485-57481c5eac52" />




## 9. Conclusion

This project demonstrates how Simple Linear Regression can be used to understand the relationship between product quantity and sales and predict sales using machine learning.
