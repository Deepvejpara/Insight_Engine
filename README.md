# 🏠 House Price Prediction using Regression Models

## 📌 Project Overview

This project focuses on predicting house prices using different regression techniques and analyzing model performance using various evaluation metrics and optimization methods.

The project includes:

* Simple Linear Regression
* Multiple Linear Regression
* Polynomial Regression
* Gradient Descent Optimization
* Bias–Variance Analysis
* Model Diagnostics

---

# 📂 Dataset Features

The dataset contains the following features:

* House Area (sq.ft)
* Number of Bedrooms
* Number of Bathrooms
* Location Score
* Age of Property
* House Price (Target Variable)

---

# 🧠 Part A: Conceptual Understanding (Theory)

## 1. What are Supervised Learning Algorithms?

Supervised learning algorithms are machine learning models trained on labeled data, where both input features and corresponding output labels are known. The model learns patterns from the training data and predicts outputs for unseen data.

## 2. Difference between Regression and Classification

| Regression                      | Classification              |
| ------------------------------- | --------------------------- |
| Predicts continuous values      | Predicts categorical labels |
| Example: House Price Prediction | Example: Spam Detection     |

## 3. Explain Simple Linear Regression

Simple Linear Regression models the relationship between one independent variable and one dependent variable using a straight-line equation.

## 4. Assumptions of Linear Regression

* Linearity
* Independence
* Homoscedasticity
* Normality of Errors
* No Multicollinearity

## 5. Bias–Variance Trade-Off

Bias–Variance Trade-Off represents the balance between underfitting and overfitting.

## 6. Overfitting and Underfitting

* Underfitting occurs when the model is too simple.
* Overfitting occurs when the model learns noise from training data.

---

# 📊 Part B: Dataset Understanding & Preparation

## Tasks

1. Identify independent and dependent variables.
2. Visualize relationships between features and target variable.
3. Split the dataset into training and testing sets.

---

# 📈 Part C: Simple Linear Regression

## Tasks

1. Implement Simple Linear Regression using one feature.
2. Plot regression line and interpret slope and intercept.
3. Validate regression assumptions.

## Model Evaluation Results

| Metric            | Value               |
| ----------------- | ------------------- |
| MSE               | 66989260021849.4688 |
| MAE               | 6294593.6961        |
| RMSE              | 8184696.6970        |
| R² Score          | 0.5625              |
| Adjusted R² Score | 0.5624              |

### Interpretation

The Simple Linear Regression model achieved moderate performance but produced relatively high prediction errors, indicating that a single feature is insufficient for highly accurate predictions.

---

# 📊 Part D: Model Evaluation Metrics

## Metrics Used

* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score
* Adjusted R² Score

---

# 📈 Part E: Multiple Linear Regression

## Tasks

1. Implement Multiple Linear Regression using all relevant features.
2. Compare performance with Simple Linear Regression.
3. Explain why performance improves or degrades.

### Findings

Multiple Linear Regression significantly improved prediction accuracy because it used multiple relevant features instead of relying on only one feature.

---

# 📈 Part F: Polynomial Regression

## Tasks

1. Implement Polynomial Regression.
2. Compare Linear vs Polynomial Regression.
3. Identify overfitting or underfitting.

### Findings

Polynomial Regression captured non-linear relationships effectively and achieved the highest prediction accuracy among all models.

---

# ⚙️ Part G: Gradient Descent Optimization

## Tasks

1. Explain Gradient Descent conceptually.
2. Implement Batch Gradient Descent.
3. Implement Stochastic Gradient Descent (SGD).
4. Implement Mini-Batch Gradient Descent.
5. Compare convergence behavior and training time.

## Gradient Descent Formula

[
\theta = \theta - \alpha \frac{dJ}{d\theta}
]

### Observations

* Batch Gradient Descent produced stable convergence.
* SGD converged faster but showed noisy updates.
* Mini-Batch Gradient Descent balanced speed and stability.

---

# ⚖️ Part H: Bias–Variance & Model Diagnostics

## Model Comparison

| Model                      | Train R² | Test R² | Train RMSE | Test RMSE | R² Gap |
| -------------------------- | -------- | ------- | ---------- | --------- | ------ |
| Simple Linear Regression   | 0.5723   | 0.5625  | 8.10e+06   | 8.18e+06  | 0.0098 |
| Multiple Linear Regression | 0.9247   | 0.9178  | 3.40e+06   | 3.55e+06  | 0.0070 |
| Polynomial Regression      | 0.9685   | 0.9664  | 2.20e+06   | 2.27e+06  | 0.0020 |

## Analysis

### Simple Linear Regression

* High Bias
* Low Variance
* Slight Underfitting

### Multiple Linear Regression

* Balanced Bias and Variance
* Strong Generalization

### Polynomial Regression

* Best Performance
* Lowest Error
* Excellent Generalization

---

# 📄 Part I: Final Analysis & Reporting

## Best Performing Model

Polynomial Regression achieved the best performance because it captured non-linear relationships effectively and produced the highest R² score with the lowest prediction errors.

## Impact of Gradient Descent

Gradient Descent optimization improved model learning by minimizing the cost function iteratively.

## Evidence of Overfitting / Underfitting

* Simple Linear Regression showed slight underfitting.
* Polynomial Regression generalized well with minimal overfitting.

## Practical Business Interpretation

The model can help estimate house prices using important property features. This can support:

* Real estate pricing
* Investment analysis
* Property valuation
* Market trend analysis

---

# 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

# 📌 Conclusion

This project demonstrated the implementation and comparison of different regression models for house price prediction. Polynomial Regression achieved the best overall performance, while Gradient Descent optimization techniques provided valuable insights into model training behavior.

---

# 👨‍💻 Author

Deep Vejpara
