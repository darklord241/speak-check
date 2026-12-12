# Unbiased Estimators and Statistical Analysis
=====================================================

## Executive Summary

Unbiased estimators are a theoretical concept that aims to estimate true st
statistical values without bias. Bayes rule, parameter estimation, classifi
classification, regression, model-based learning, instance-based learning, 
shallow learning, and deep learning are key concepts in this chapter.

## Notations and Definitions

### Unbiased Estimators

*   Unbiased estimators possess the property of equaling the true statistic
statistical value when taken across the complete sample set.
*   This indicates that unbiased estimators have not been biased towards a 
particular output and only utilize random examples from the sample set.

### Bayes Rule: Bayes Theorem

*   **Bayes rule** is based on **Bayes theorem**, which finds the condition
conditional probability of a random variable X having a specific value give
given another variable X has a specific value of Y.
*   This involves calculating the probability of a situation occurring give
given that another situation is already present.

## Parameter Estimation

### Parameters and Their Role

*   **Parameters** are values we attempt to find out, indicating the relati
relationship between features and our target attribute.
*   Features define the interval, while the target attribute represents the
the output we're expecting.
*   **Parameters** serve as the link between these two components.

### Estimation Methods for Parameters

*   When the set of possible parameter values is finite, we can apply formu
formulas such as maximum likelihood or minimum squared error to estimate th
these parameters.
*   We aim to find the likelihood of using a particular parameter in our mo
model function and minimize squared errors to determine the optimal model f
function.

## Classification vs Regression

### Classification

*   **Classification** involves automatically assigning a label to an unlab
unlabeled example based on its target attribute.
*   Classification can handle multiple target values.
*   It is categorized into two types: binomial and multinomial.

### Regression

*   **Regression** involves predicting a real-valued label (target) given a
an unlabeled example.
*   As mentioned earlier, this concept was discussed in Chapter One, so it 
won't be covered here.

## Model-Based vs Instance-Based Learning

### Model-Based Learning

*   **Model-based learning** involves finding parameters using the provided
provided dataset and then applying these parameters to future testing data.
data.
*   In contrast, instance-based learning relies on the complete traini
training data set to determine labels for test data without drawing any spe
specific parameters from this data.

## Shallow Learning vs Deep Learning

### Shallow Learning

*   **Shallow learning** learns model parameters directly from the features
features of training examples.
*   Conversely, deep neural networks (deep learning) learn most model param
parameters not from feature values but from outputs of preceding layers.

$$w^T x + b$$

