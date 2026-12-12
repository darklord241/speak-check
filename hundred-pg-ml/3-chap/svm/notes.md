# **Executive Summary**
Support Vector Machine (SVM) is a classification method that defines the de
decision boundary as \(Wx - b\). It handles noisy data and non-linear relat
relationships through the hinge loss function and kernel trick, respectivel
respectively.

## # Detailed Technical Breakdown
### **Noise Handling and Hyperplane Limitations**

When dealing with noisy data, SVM employs the hinge loss function to addres
address the issue. The **hinge loss** function is defined as:
\[ c \times \left| \max(0, 1 - y(W^Tx - p)) \right| + n\]
where \(c\) is a regularization parameter, \(y\) is the label of the data p
point, \(W^T x\) represents the dot product of the weights and feature vect
vector, and \(p\) is the bias term.

### **Inherent Non-Linearity and Higher-Dimensional Spaces**

To address non-linear relationships between features, SVM uses a **kernel t
trick**. This involves mapping the original feature space to a higher-dimen
higher-dimensional space using a **kernel function**, such as the Radial Ba
Basis Function (RBF) kernel:
\[ \phi(x) = \sigma(h(x)) \]
where \(h(x)\) is a pre-processing step, and \(\sigma\) is the RBF kernel. 
The resulting decision boundary can be represented as:
\[ w^T \phi(x) - b = 0 \]

### **Optimization Algorithm**

The optimization problem for SVM can be solved using the method of Lagrange
Lagrange multipliers. This yields a convex quadratic optimization problem t
that can be efficiently solved by quadratic programming algorithms.

## # Key Terms
*   **Hinge Loss Function**: A function used in SVM to address noisy data, 
defined as \(c \times \left| \max(0, 1 - y(W^Tx - p)) \right| + n\).
*   **Kernel Trick**: A technique used in SVM to map the original feature s
space to a higher-dimensional space using a kernel function.
*   **Radial Basis Function (RBF) Kernel**: A widely used kernel function t
that maps the original feature vector to a higher-dimensional space, define
defined as \(\phi(x) = \sigma(h(x))\).
*   **Soft Margin SVMs**: An extension of traditional SVMs that allows for 
non-linear relationships between features by using a hyperplane of higher d
degree.
*   **Lagrange Multipliers**: A method used in optimization algorithms to s
solve the SVM problem efficiently.

