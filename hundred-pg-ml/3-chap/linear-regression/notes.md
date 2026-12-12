# Linear Regression
## Executive Summary

Linear regression is a popular machine learning algorithm that models the r
relationship between a dependent variable and one or more independent varia
variables using a linear combination of features. The model consists of two
two parameters: a vector w (weight) and a bias term, which are optimized to
to minimize the root mean square error loss function.

## Detailed Technical Breakdown

### Loss Function and Optimization

* The root mean square error is used as the loss function due to its proper
properties:
	+ Squaring the loss makes it differentiable, necessary for optimization alg
algorithms like gradient descent.
	+ Squaring penalizes high variance more than low variance, reducing overfit
overfitting.
* The cost function (empirical risk) is the average loss obtained by applyi
applying the model to the training data.

### Model Formulation

* The linear regression model is represented as:
$$w^T x + b$$
where $x$ is a feature vector, $w$ is the weight vector, and $b$ is the bia
bias term.
* This model has two parameters: $w$ (weight) and $b$ (bias).

### Benefits of Linear Regression

* **Simple form**: Reduces the risk of overfitting because it's easy to imp
implement and less prone to fitting noise in training data.
* **Penalizes large errors**: Squared error loss penalizes large variance m
more heavily than small variance, preventing overfitting.

## Key Terms

### Definitions

* **Root mean square error (RMSE)**: The average squared difference between
between predicted and actual values.
* **Weight vector (w)**: A vector of coefficients that represents the relat
relationship between features and the target variable.
* **Bias term (b)**: A scalar value that adjusts the linear combination of 
features to predict the target variable.

### Technical Terms

* **Empirical risk**: The average loss obtained by applying a model to the 
training data.
* **Gradient descent**: An optimization algorithm used to minimize the root
root mean square error loss function.

