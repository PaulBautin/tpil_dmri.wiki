### Be aware:
* if your target variable is imbalanced (e.g., you have more samples from one target category than another), you may need special techniques for training and evaluating your machine learning model; to correct for fairness issues [fairlearn](https://fairlearn.org/)
* having redundant (or highly correlated) columns can be a problem for some machine learning algorithms;
* contrary to decision tree, linear models can only capture linear interactions, so be aware of non-linear relationships in your data.

### Scikit-Learn:
In scikit-learn an object that has a fit method is called an estimator. The method fit is composed of two elements: (i) a learning algorithm and (ii) some model states. The learning algorithm takes the training data and training target as input and sets the model states. These model states are later used to either predict (for classifiers and regressors) or transform data (for transformers).
