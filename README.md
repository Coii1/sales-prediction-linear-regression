# Custom Sales Prediction Engine 🚀

A from-scratch implementation of Multivariate Linear Regression and Gradient Descent in Python, benchmarked against scikit-learn's OLS model.

## 📌 Overview
This project predicts product sales based on cross-channel advertising budgets (TV, Radio, and Newspaper). Instead of relying on pre-built machine learning libraries for the core algorithm, it features a fully custom Gradient Descent optimization loop and Mean Squared Error (MSE) cost function built strictly using mathematical operations in NumPy.

## ✨ Key Features
* **Math From Scratch:** Hand-coded gradient calculations and cost function iterations.
* **Hyperparameter Tuning:** Systematic wrapper loops to visualize and determine the optimal learning rate (alpha) and training iterations.
* **Performance Benchmarking:** Validated against `scikit-learn`'s Ordinary Least Squares (OLS) model. The custom algorithm successfully matched the industry-standard exact weights and achieved a strong predictive R-squared score of 0.89.

## 🛠️ Tech Stack
* **Python** * **NumPy** (Linear algebra and matrix operations)
* **Matplotlib** (Data visualization and learning curves)
* **Scikit-Learn** (Data splitting, scaling, and OLS benchmarking)

## 📊 Results & Visualizations
* **Accuracy:** R-squared score of 0.89.
* **Convergence:** The algorithm smoothly minimized the cost function, proving identical performance to an exact closed-form solution. 

- Actual vs Predicted: 
	![plots/actual_vs_predicted.png](plots/actual_vs_predicted.png)
	
- Cost over Iterations: 
	![plots/cost_over_iterations.png](plots/cost_over_iterations.png)