# Executive Summary
Machine learning is the process of solving practical problems by dealing with a dataset gathered through various formats and building a statistical 
model based on that data. It encompasses four types of learning: supervised, semi-supervised, unsupervised, and reinforcement learning.

# Detailed Technical Breakdown

## Types of Learning

### Supervised Learning
* Definition: Using labeled examples to create a statistical model.
* Goal: Produce a model that takes a feature vector x as input and outputs information allowing us to reduce the label for this feature vector.

### Unsupervised Learning
* Definition: Using an unlabeled dataset to find unique patterns within the data set.
* Types of models:
	+ Dimensionality reduction
	+ Outlier detection

### Semi-Supervised Learning
* Definition: Combining unlabeled and labeled datasets, where the algorithm is taught to find or compute a better model using both sets.

### Reinforcement Learning
* Definition: An agent that perceives state as a vector of features, executes a sequence of actions based on the state, and decides whether to give a reward or penalty.
* Goal: Learn a policy maximizing expected average reward.

## Supervised Learning

### Support Vector Machine (SVM)
* Definition: A supervised learning algorithm used for classification and rregression tasks.
* Equation of hyperplane: $$w^T x + b$$
* Decision boundary: The boundary separating examples of different classes is defined by two parameters: real value vector w and a real number b (weight and bias).

### Training
* Goal: Identify optimal values for w and b using the dataset.

### Prediction
* Take the text, convert it into a feature vector, multiply with the vector, subtract b, and take the sign of that result.

## Unsupervised Learning

### Dimensionality Reduction
* Definition: Reducing data size while preserving important information.
* Goal: Find unique patterns in the data set.

### Outlier Detection
* Definition: Identifying unusual values in the dataset.
* Goal: Detecting outliers to improve model accuracy.

## Semi-Supervised Learning

### Combining Labeled and Unlabeled Datasets
* Definition: Teaching the algorithm to find or compute a better model using both sets of data.

## Reinforcement Learning

### Agent Perception
* Definition: The agent perceives state as a vector of features.
* Goal: Execute sequence of actions based on state to maximize expected ave
average reward.

# Key Terms

* **Euclidean Norm**: A distance metric used in machine learning algorithms, defined as $$\sqrt{\sum_{i=1}^{n}(x_i - y_i)^2}$$
* **Hyperplane**: The decision boundary separating examples of different classes.
* **Weight and Bias (w, b)**: Parameters defining the hyperplane equation.
* **Feature Vector**: A vector representing a data point or example.
* **Kernel**: A mathematical function used to map high-dimensional feature spaces to lower-dimensional spaces, allowing for non-linear classification.

