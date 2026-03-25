# Student Performance Prediction

A from-scratch implementation of **Simple Linear Regression** to predict a student's performance index based on their previous academic scores.

## Overview
This project demonstrates the core mechanics of machine learning by implementing the optimization process without high-level ML libraries. 

### Key Features:
* **Manual Gradient Descent**: Iteratively optimizes the slope ($m$) and intercept ($n$).
* **Loss Function**: Uses Mean Squared Error (MSE) to track model convergence.
* **Accuracy Metric**: Calculates the **$R^2$ Score** (currently achieving ~80.82%).
* **Visualization**: Plots the relationship between "Previous Scores" and "Performance Index" with the fitted regression line.

## Technologies Used
* **Python 3**
* **Pandas**: Data manipulation.
* **Matplotlib**: Data visualization.
* **Kagglehub**: Dataset acquisition.

## Results
The model successfully identifies a strong linear correlation, as shown in the generated plot where the red prediction line follows the trend of the actual blue data points.

---
*Status: Completed - Educational Project*