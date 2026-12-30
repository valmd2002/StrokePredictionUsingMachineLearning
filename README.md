Stroke Prediction Using Machine Learning

The objective of this study is to classify whether a patient had a stroke based on demographic and health attributes. This is a binary classification using supervised machine learning. with the following metrics: F1 score, Recall (target at least 80%) and PR-AUC, because stroke cases in this dataset are rare

Dataset is from Stroke Prediction Dataset of Kaggle https://www.kaggle.com/fedesoriano/stroke-prediction-dataset

Target Variable: 0 = No stroke 1 =Stroke

Tools and Technologies: Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook

Machine Learning Models: Logistic Regression, Random Forest, Decision Tree, XGBoost and SVM were used and evaluated. Class weighting is applied to address class imbalance. SVM was selected as the best Classifier Model based on the consistent high performance on both threshold independent cross validation and on test data with CV PR-AUC of 0.257 and test PR-AUC of 0.223 and Recall of 0.80 ROC-AUC:0.832 F1:0.234.  This means that out of the 50 actual stroke patients, the model successfully flagged 40 cases and missing 10.  Because the dataset is heavily imbalanced, catching those 40 stroke cases came at the cost of 252 false positives resulting in a precision of 13.7%

Confusion Matrix: True Positive: 40 True Negative: 720 False Positive: 252 False Negative: 10

Ethical AI and Fairness Audit: The final model's test prediction is audited across 4 demographic groups: Gender, Age, Residence Type and Work Type. This is to evaluate whether the model treats subgroups fairly or shows algorithmic bias The model is unbiased on non-clinical demographic features such as gender, residence type. Large disparities in Age and Work type reflect the model's strong reliance on age as the primary clinical driver of stroke. The trade off on the strong reliance on age is the high false positive rates (51%-83%) in the older subgroup and Lower sensitivity (16.73% TPR) in the younger adults <60

Limitations: There are only a few stroke cases in this dataset (only 4.87%). There are no time stamps (possible leakage). No external validation and uncalibrated scoes

Conclusion: The project demonstrates Support Vector Machine classification for stroke prediction based on the demographic and health features and highlights the importance of model evaluation, fairness assessment and responsible AI.

