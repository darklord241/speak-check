# Logistic Regression
## Executive Summary

Logistic regression is a classification learning algorithm that shares simi
similarities with linear regression in its mathematical formulation. It use
uses the standard logistic function to output values between 0 and 1, repre
representing probabilities of y being positive.

## Detailed Technical Breakdown

### Mathematical Formulation

The logistic regression function is defined as $$f(x) = \frac{1}{1 + e^{-w^
e^{-w^T x - b}}$$, where $x$ is the input data, $w$ and $b$ are the model p
parameters, and $xi$ represents individual data points.

### Optimization Objective

Unlike linear regression, which uses mean squared error as its optimization
optimization criterion, logistic regression employs **maximum likelihood** 
as its optimization objective. The maximum likelihood expression is defined
defined as $$\prod_{i=1}^{n} f(w,b|x)^{y_i}(1-f(x))$$, where $y$ is the tru
true label.

### Simplification

To simplify the optimization process, we take the logarithm of the likeliho
likelihood expression, which transforms it into a sum due to the strictly i
increasing nature of the natural logarithm function:

$$\sum_{i=1}^{n} \log(f(w,b|x)^{y_i}(1-f(x))) = \sum_{i=1}^{n} (y_i \log(f(
\log(f(w,b|x)) + (1-y_i) \log(1-f(x)))$$

### Gradient Descent Optimization

Maximizing this new log-likelihood expression is equivalent to maximizing i
its argument. The solution can be found using **gradient descent** procedur
procedures.

## Key Terms
* **Logistic function**: $f(x) = \frac{1}{1 + e^{-w^T x - b}}$
* **Maximum likelihood**: optimization objective used in logistic regressio
regression
* **Product operator**: necessary for computing the product of individual o
observation likelihoods
* **Gradient descent**: optimization procedure used to maximize the log-lik
log-likelihood expression

