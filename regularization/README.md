🏗️ Regularization Models (from scratch)
In this module, I implemented and compared three fundamental regularization techniques using NumPy. To evaluate their performance, I tested them on the California Housing dataset with consistent hyperparameters (alpha=0.1, lr=0.01, epochs=1000).
•	📊 Performance & Results 
•	Lasso (L1) Regression
    o	R² Score: 0.4937
    o	Best for: High-dimensional data with many irrelevant "noise" features.
•	Ridge (L2) Regression
    o	R² Score: 0.6062
    o	Best for: Datasets where most features contribute to the target. It performed best here because it keeps all variables in the model, merely shrinking their influence to handle correlation.
•	Elastic Net Regression
    o	R² Score: 0.5222
    o	Best for: Large-scale data with complex, grouped correlations. It offers a balanced trade-off between keeping information and simplifying the model.

🔍 Critical Insights: When to use each? 
1. Lasso Regression (L1)
  Best used when you have dozens or hundreds of features and want the model to automatically pick the most important ones.

2. Ridge Regression (L2) 
  Ideal when you have a small number of features (like 4-10) and you suspect all of them are important. Ridge prevents the model from becoming unstable due to collinearity but never eliminates a variable. In my tests, Ridge achieved the highest score because the California Housing features all carry significant predictive power.

3. Elastic Net
  The professional choice for Big Data. It is specifically designed for situations where features are highly correlated in groups. It provides the stability of Ridge while maintaining the sparsity (simplicity) of Lasso, making it more reliable than Lasso when you have more features than observations ($n > m$).

🧠 Mathematical Implementation
The core difference lies in the Gradient Descent update logic:
•	Lasso uses np.sign(weights), providing a constant force that can push weights to exactly zero.
•	Ridge uses a gradient proportional to the weight value, shrinking them significantly but keeping them non-zero.
•	Elastic Net combines both, controlled by the l1_ratio parameter.

