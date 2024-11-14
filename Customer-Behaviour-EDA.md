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


## 6.2 At Risk Customers

## 6.3 New Customers

## 6.4 Hibernating Customers





### 5. **Visualization of Trends**
- Plots a scatter plot of the SHAP values:


![2024-11-14 14 23 10](https://github.com/user-attachments/assets/ddf3587c-7ea4-44a2-b62f-dc29491c4fcb)

The observed trend on customer income is that customers with lower incomes tend to have a higher likelihood of churning.

![2024-11-14 14 48 42](https://github.com/user-attachments/assets/4b58db78-88d7-4f0a-87ab-2972d344f962)

The observed trend on customer debt is that customers with higher debt tend to have a higher likelihood of churning.
![2024-11-14 15 23 44](https://github.com/user-attachments/assets/ea7d1795-542a-49d6-96ad-20708579f7f6)
![2024-11-14 15 24 03](https://github.com/user-attachments/assets/570d012c-d282-4ecc-9f0c-60cfb17bb0ea)
![2024-11-14 15 24 17](https://github.com/user-attachments/assets/d0ef114f-6080-4ece-bdce-31d83c8c8d07)
![2024-11-14 15 24 07](https://github.com/user-attachments/assets/27b19878-d84d-4485-8324-eab67f593f11)





### 6. **Opportunities for Targeted Marketing**
- Target customers with lower income levels with more marketing campaigns and incentivise them with higher loans to reduce the likelihood of them churning.
- 