# Linear Model Regularization 🧠

This folder contains "from scratch" implementations of **Ridge** and **Lasso** regression using **NumPy**. These techniques are essential for controlling model complexity and improving how a model performs on new, unseen data.

## 🎯 The Goal: Balancing Bias and Variance

Standard Linear Regression often suffers from **Overfitting (High Variance)**. This happens when the model is too flexible and learns the "noise" in your training data instead of the actual patterns. Regularization helps us fix this:

* **Overfitting (High Variance):** The model is too complex, leading to great results on training data but poor results on test data.
* **Underfitting (High Bias):** The model is too simple (like a flat line) and misses the main trends.

By using an alpha parameter, we find the "Sweet Spot" where the model is simple enough to generalize well, but complex enough to be accurate.

---

## 🏗️ Implementations

### 1. Ridge Regression (L2)
Ridge focuses on keeping all your features but reducing their influence.
* **How it works:** It shrinks the coefficients of your variables so they don't become too large or unstable.
* **Bias vs. Variance:** It significantly reduces **Variance** by making the model less sensitive to small changes in the data.
* **When to use it:** When you have many features and you think most of them contribute at least a little bit to the final prediction.

### 2. Lasso Regression (L1)
Lasso is more aggressive and can actually "turn off" features.
* **How it works:** It performs **Feature Selection**. It forces the coefficients of less important variables to be exactly zero.
* **Bias vs. Variance:** It simplifies the model by removing noise. This makes the model easier to interpret because it tells you exactly which variables matter.
* **When to use it:** When you suspect that only a few of your features are truly important and you want a clean, simple model.

---

## 🛠️ Requirements
- **NumPy**: For core mathematical operations and matrix algebra.
- **Scikit-Learn**: Used only for loading the *California Housing* dataset and benchmarking the "from scratch" results.