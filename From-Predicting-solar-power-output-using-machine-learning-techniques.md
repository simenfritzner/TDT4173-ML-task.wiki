From Predicting solar power output using machine learning techniques

lenke: https://towardsdatascience.com/predicting-solar-power-output-using-machine-learning-techniques-56e7959acb1f

From the correlation plot, ambient temperature, cloud ceiling, and humidity are the top three most correlated features with solar power output. It should also be noted that latitude has a significant correlation with power output while longitude does not show the same behavior. Hence, longitude was dropped from the modeling process. Altitude is also dropped because it has a perfect correlation with pressure but does not vary for a given location.


Hyper-parameter tuning

Each of the models was tuned using the [random search cross-validation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html) approach which enables the selection of the best combination of hyper-parameters based on the performance of the model on multiple splits of the training data.
In particular, 1000 permutations of the hyper-parameters were chosen and applied to 4 splits of the training data. The test data remains unseen and will be used for the final evaluation of the models chosen across different algorithms.

Model stacking

Four disparate models (KNN, DNN, RF, and LGBM) were combined using the [stacking regressor module](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.StackingRegressor.html) in Scikit-learn- python machine learning library. A simple linear regression model was used as the meta-learner and it was trained on 4 fold cross-validated predictions of the base models as well as the original input features.


Conclusions
Standard data science techniques have been applied to predicting the solar power output in 12 different locations. The results show that LGBM is the best base model while the stacked model gave the overall best performance.

The best model may be further trained for individual locations to achieve even better scores however, that is not covered in this analysis.

Finally, the approach followed in this work can be used as a standard procedure to solve predictive analytics problems in the renewable energy space.