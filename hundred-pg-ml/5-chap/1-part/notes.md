# Chapter 5: Basic Practice, Section 5.1 - Feature Engineering

## Executive Summary
Feature engineering is a labor-intensive process that transforms raw data into a dataset, creating informative features for machine learning algorithms to  build predictive models.

## H2 Features with High Predictive Power

**Definition**: Highly informative features, also known as **features with high predictive power**, are essential for building accurate machine learning models.

## H3 5.1.1 - One Hot Encoding
### Definition: 
One hot encoding is a technique used to convert categorical features into numerical binary features, increasing the dimensionality of the feature vectors.

### Limitations:

*   Increases dimensionality unnecessarily.
*   Confuses learning algorithms when ordered values are present.

### Solution:
Use binary features without order to avoid overfitting and unnecessary increases in dimensionality.

## H3 5.1.2 - Binning
### Definition: 
Binning is a technique used to convert continuous features into multiple binary features called bins or buckets based on value ranges.

### Benefits:

*   Helps learning algorithms learn using fewer examples.
*   Reduces overfitting when the exact value does not matter within a specific range.

## H3 5.1.3 - Normalization
### Definition: 
Normalization is a process of converting numerical features into a standard range, typically in the interval $[-1, 1]$ or $[0, 1]$, to prevent one feature from dominating others and ensure inputs are roughly in the same range.

### Benefits:

*   Increases learning speed.
*   Prevents problems with computers due to overflow.

## H3 Key Terms

*   **Bias**: A model's tendency to overfit the training data, resulting in poor performance on unseen data.
*   **Overfitting**: When a model is too complex and fits the noise in the training data, resulting in poor generalization to new data.

*   Helps learning algorithms learn using fewer examples.
*   Reduces overfitting when the exact value does not matter within a specific range.

## H3 5.1.4 - Standardization
### Definition: 
Standardization or z score normalization is a procedure during which the feature values are rescaled so that they have the properties of a standard normal  distirbution with mu (mean) = 0, sigma (standard deviation) = 1.

### When to use normalization and when z score :
*   Unsupervied learning favors z score more 
*   preferred for features if the values for this feature are distributed in manner close to normal distribution(so called bell-curve) 
*   preferred for features having values extremely high or low that is outliers since z score will squeeze the normal values into a small range
*   everywhere else normalization is used

