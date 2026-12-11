# Machine Learning Assignments

This repository contains my implementations of various Machine Learning concepts and algorithms using Python.

## 1. Least Square Method (Simple Linear Regression)

**File:** `01_Least_Square_Method.ipynb`

In this program, I implemented Simple Linear Regression using the Least Squares Method.

### Approach

1. Created a dataset containing independent variable (X) and dependent variable (Y).
2. Calculated the required values, including X², Y² and XY.
3. Calculated the slope (b) and intercept (a) using the Least Squares formulas.
4. Used the calculated coefficients to obtain the regression equation.
5. Plotted the original data points and the regression line using Matplotlib.

## 2. Multiple Linear Regression

**File:** `02_Multiple_Linear_Regression.ipynb`

In this program, I implemented Multiple Linear Regression using three independent variables (X1, X2 and X3) to predict the dependent variable (Y).

### Approach

1. Created a dataset containing one dependent variable and three independent variables.
2. Constructed the feature matrix (X) and target vector (Y).
3. Added a column of ones to the feature matrix to account for the intercept.
4. Calculated the transpose of X and performed matrix multiplication to obtain XᵀX and XᵀY.
5. Calculated the regression coefficients using the matrix-based Least Squares Method.
6. Also implemented Multiple Linear Regression using Scikit-learn.
7. Compared actual and predicted values using a scatter plot.

## Libraries Used

- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

**Language:** Python

**Platform:** VS Code
