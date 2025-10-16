This notebook demonstrates the use of XGBoost and LightGBM, two popular gradient-boosting libraries, for a classification task on the "Titanic_train.csv" dataset. The notebook includes the following steps:

Data Preprocessing: The notebook starts by loading the data and performing initial data cleaning, such as dropping irrelevant columns and handling missing values. Categorical features are converted into a numerical format using label encoding.

Exploratory Data Analysis (EDA): It includes visualizations like count plots to understand the distribution of categorical variables and their relationship with the target variable (survival).

Model Building and Evaluation: Both XGBoost and LightGBM classifiers are trained on the preprocessed data. The notebook evaluates their performance using classification reports and confusion matrices, comparing their effectiveness in predicting passenger survival.
