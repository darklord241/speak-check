## 5.3 Three sets 
*   Training Set 
*   Validation Set
*   Test Set
- Since the model cant use the last two types of sets to build the model we call it **hold out set** 
- I assume that other than Validation Sets, the requirement for other two sets are already obvious, so validation set is usually used for 
    - choosing the learning algorithm
    - finding the best values for the hyperparameters 

## 5.4 Underfitting and Overfitting 
### Underfitting
- The model is said to underfit or has a *high bias*, if it makes many mistakes on the training set itself 
- Reasons : 
    - Model is too simple for the data  
    - Features engineered are not informative enough 
- Solution is to solve the reasons that are specified , use a complex model or features with higher predictive power 

### Overfitting 
- This happens when it predicts the training examples well but not the examples from the hold out sets. 
- It is also called *high variance* mathematically that is its sensitivity to the small fluctations in the value is high. 
- Reasons :
    - Model is too complex for the data
    - Too many features with less training examples
- Solutions :
    - Use a simpler model 
    - Reduce the dimensionality of examples in the dataset 
    - Add more training data 
    - Regularize the model

## 5.5 Regularization 
- Need for this :
    - A model finds very complex relationships between all available features to predict labels of training examples perfectly 
    - As a side effect, the model also learns the *idiosyncrasies* of the training data: the noise in the values of features of training examples 
    - This noise is caused due to extrinsic artifacts which are not even related to the decision problem but are present in the training set 
- Defn : It is an umbrella term that encompasses methods that force the learning algorithm to build a less complex model 
- This leads to slighly increase the bias but significantly reduce the variance and this is usually known as the *bias-variance tradeoff*
- *C* is the hyperparameter involved here, lower value leads to a standard non regularized model whereas higher value sets the parameters to to very small values to minimize the objective which might lead to underfitting
- Types :  
    - L1 : produces a **sparse model**, a model that has most of its parameters equal to zero (provided hyperparameter C is large enough)
         : It makes feature selections by deciding which features are essential and which are not. Useful for model explainability 
    - L2 : is useful in gradient descent since this formula is differentiable
         : this is used to mazimize the performance the model on the hold-out data 

## 5.6 Model Performance Assessment 
- If the model performs well on predicting the labels of the examples from the test set then the model is said to generalize well or simply that its good
- For regression models, **mean model** which always predicts the average of the labels in the training data would be used if there was no informative features. To compare the performances of the model on the training data and testing data, we compute the **mean squared error** for each set separately and compare them to reach a conclusion 
- For classification models, the most used metrics and tools are :
    - Confusion matrix 
    - accuracy
    - cost sensitive accuracy 
    - precision/recall
    - area under the ROC curve 
### Confusion Matrix 
- It is a table that summarizes how successful the classification model is at predicting examples belonging to various classes
- Basically we find True Positive, True Negatives, False Positive, False Negatives for a binary classification model 
- **Precision** : It is the ratio of correct positive predictions to the overall number of positive predictions  
- **Recall** : It is the ratio of correct positive predcitions to the overall number of positive examples






