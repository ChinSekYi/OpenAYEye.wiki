The customer segments given by RFM analysis are each analyzed in terms of customer engagement and churn, with the resulting models interpreted using Shapley Additive explanations (SHAP).

SHAP is a method for interpreting machine learning models by attributing each feature's contribution to a prediction. It uses concepts from game theory to fairly distribute the impact of features, showing how each one influences the final output. Positive SHAP values indicate features that increase the prediction, while negative values decrease it. SHAP provides both global and local interpretability, helping to understand overall model behavior as well as individual predictions.

# 1. Data Loading and Preprocessing
`churn`, `engagement` and `rfm` datasets were used. `rfm` data is used to identify the customer segments, while `churn` and `engagement` helps to provide insights on churning behavior and digital engagement. We merged `engagement` and `rfm` to obtain dataset with columns on customer segments and campaign goals and details. We merged `churn` and `rfm` to obtain dataset with columns on customer segments and whether they have exited the banks.

# 2. Data Transformation
Categorical columns are converted into ordinal using `OrdinalEncoder`, while numerical columns are scaled using the `MinMaxScaler` so that these columns can be used in various Machine Learning (ML) models in `sklearn`.

# 3. Models
`CLFSwitcher` is a custom-made class that contains all possible ML models used in this project, including `XGBClassifier`. It contains methods including `feature_importance` and `get_shap` which are useful for identifying customer behavior. Users only need to specify parameters during training to train on a specific model.

# 4. Pipeline
`Pipe` is a custom-made class that creates a pipeline object that conducts Synthetic Minority Oversampling Technique (SMOTE) on dataset which are imbalanced and creates a `CLFSwitcher` object.

# 5. Training
CLFSwitcher class was utilized to initialize an XGBClassifier. This classifier is then passed into a pipeline object, which is then optimized using GridSearchCV. Training was done on both RFM_engage and RFM_churn to obtain two models and return the results into a dictionary.

# 6. Evaluation
`explain` is a method used to retrieve shap values and selected feature in a `Dataframe` for analysis.

## 6.1 Loyal Customers
### 6.1.1 RFM_engage
![image](https://github.com/user-attachments/assets/925c6feb-97c8-4c67-b1b6-85e6a4538fa3)
### 6.1.1 RFM_churn
![image](https://github.com/user-attachments/assets/5d44b3a5-0dfe-497a-af7c-85d8b7f45288)


## 6.2 At Risk Customers
### 6.2.1 RFM_engage
![image](https://github.com/user-attachments/assets/fc0cf706-b88c-48bb-bdf2-70828ca2d80d)
### 6.2.2 RFM_churn
![image](https://github.com/user-attachments/assets/836da5ec-43ef-41a1-8388-09ff4c3fe5bc)


## 6.3 New Customers
### 6.3.1 RFM_engage
![image](https://github.com/user-attachments/assets/9cc3d647-bc4c-4776-b552-24f690b8128c)
### 6.3.2 RFM_churn
![image](https://github.com/user-attachments/assets/8afa8bcb-8000-4159-b221-025f8f3ba9b8)

## 6.4 Hibernating Customers
### 6.4.1 RFM_engage
![image](https://github.com/user-attachments/assets/75823b2b-ddb1-4b7d-bdac-b61ed064df99)
### 6.4.2 RFM_churn
![image](https://github.com/user-attachments/assets/86694161-b4b6-4994-9d7a-27ff52cca7ec)


# 7. Opportunities for Targeted Marketing
From the RFM_engage plots, we noticed that 