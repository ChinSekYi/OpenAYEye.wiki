## Table of Contents

1. [Data Loading and Preprocessing](#1-data-loading-and-preprocessing)
2. [Data Transformation](#2-data-transformation)
3. [Models](#3-models)
4. [Pipeline](#4-pipeline)
5. [Training](#5-training)
6. [Evaluation](#6-evaluation)
   - [Loyal Customers](#61-loyal-customers)
   - [At Risk Customers](#62-at-risk-customers)
   - [New Customers](#63-new-customers)
   - [Hibernating Customers](#64-hibernating-customers)
7. [Opportunities for Targeted Marketing](#7-opportunities-for-targeted-marketing)
<br>

The customer segments given by RFM analysis are each analyzed in terms of customer engagement and churn, with the resulting models interpreted using **Shapley Additive explanations (SHAP)**.

From the `RFM` model, there are 4 segments, which are **Loyal Customers**, **At-risk Customers**, **New Customers** and **Hibernating** customers. We want to investigate how customer behaviors and preferences vary across different segments. To achieve this objective, we used SHAP, which is a method for interpreting machine learning models by attributing each feature's contribution to a prediction. It uses concepts from game theory to fairly distribute the impact of features, showing how each one influences the final output. Positive SHAP values indicate features that increase the prediction, while negative values decrease it. SHAP provides both global and local interpretability, helping to understand overall model behavior as well as individual predictions. SHAP is then conducted on merged dataset which contains customer segment, campaign and churn details.


# 1. Data Loading and Preprocessing
`churn`, `engagement` and `rfm` datasets were used. `rfm` data is used to identify the customer segments, while `churn` and `engagement` helps to provide insights on churning behavior and digital engagement. We merged `engagement` and `rfm` to obtain dataset with columns on customer segments and campaign goals and details. We merged `churn` and `rfm` to obtain dataset with columns on customer segments and whether they have exited the banks.

<br>

# 2. Data Transformation
Categorical columns are converted into ordinal using `OrdinalEncoder`, while numerical columns are scaled using the `MinMaxScaler` so that these columns can be used in various Machine Learning (ML) models in `sklearn`.

<br>

# 3. Models
`CLFSwitcher` is a custom-made class that contains all possible ML models used in this project, including `XGBClassifier`. It contains methods including `feature_importance` and `get_shap` which are useful for identifying customer behavior. Users only need to specify parameters during training to train on a specific model.

<br>

# 4. Pipeline
`Pipe` is a custom-made class that creates a pipeline object that conducts Synthetic Minority Oversampling Technique (SMOTE) on dataset which are imbalanced and creates a `CLFSwitcher` object.

<br>

# 5. Training
`CLFSwitcher` class was utilized to initialize an `XGBClassifier`. This classifier is then passed into a pipeline object, which is then optimized using `GridSearchCV`. Training was done on both `RFM_engage` and `RFM_churn` datasets to obtain two models and return the results into a dictionary.

<br>

# 6. Evaluation
`explain` is a method used to retrieve `shap` values and selected feature in a `Dataframe` for analysis.
Note that all axes are scaled for subsequent plots. x-axis represents the intensity of the variable that affects the customer's decision. y-axis is the shap value, where higher positive values mean that customer will have a higher chance of doing that action, while negative values mean that customer will less likely to do that action. In the case of `RFM_engage`, the action that we investigate is whether customer will convert or not, while in the case of `RFM_churn`, the action that we investigate is whether customer will churn or not.

## 6.1 Loyal Customers
### 6.1.1 RFM_engage
![image](https://github.com/user-attachments/assets/925c6feb-97c8-4c67-b1b6-85e6a4538fa3)
To increase conversion:
* Targeted campaigns during December to January.
* Focus on high-income individuals.
* Higher campaign budget
* Type of campaign: Conversion

### 6.1.1 RFM_churn
![image](https://github.com/user-attachments/assets/5d44b3a5-0dfe-497a-af7c-85d8b7f45288)
To reduce churn:
* Retain higher-age customers
* Retain female customers

## 6.2 At Risk Customers
### 6.2.1 RFM_engage
![image](https://github.com/user-attachments/assets/fc0cf706-b88c-48bb-bdf2-70828ca2d80d)
To increase conversion:
* Targeted campaigns from October to December.
* Focus on high-income individuals and Families.
* Type of campaign: Conversion

### 6.2.2 RFM_churn
![image](https://github.com/user-attachments/assets/836da5ec-43ef-41a1-8388-09ff4c3fe5bc)
To reduce churn:
* Retain lower-age customers
* Retain lower-income customers

## 6.3 New Customers
### 6.3.1 RFM_engage
![image](https://github.com/user-attachments/assets/9cc3d647-bc4c-4776-b552-24f690b8128c)
To increase conversion:
* Targeted campaigns from November to December.
* Focus on high-income individuals.
* Lower campaign budget
* Type of campaign: Conversion

### 6.3.2 RFM_churn
![image](https://github.com/user-attachments/assets/8afa8bcb-8000-4159-b221-025f8f3ba9b8)
To reduce churn:
* Retain higher-age customers
* Retain lower-income customers
* Retain lower total-debt customers

## 6.4 Hibernating Customers
### 6.4.1 RFM_engage
![image](https://github.com/user-attachments/assets/75823b2b-ddb1-4b7d-bdac-b61ed064df99)
To increase conversion:
* Targeted campaigns in March.
* Focus on high-income individuals.
* Higher campaign budget
* Type of campaign: Conversion

### 6.4.2 RFM_churn
![image](https://github.com/user-attachments/assets/86694161-b4b6-4994-9d7a-27ff52cca7ec)
To reduce churn:
* Focus on customers with lower total debt

<br>

# 7. Opportunities for Targeted Marketing
From the `RFM_engage` plots, we should conduct **conversion** campaigns for all 4 groups of customers at specific timing for each segment. In general, conducting campaigns during the peak months such as **January** and **December** are effective for most customer segment types except for Hibernating customers. We should also target customers with **higher-income**. For Hibernating customers, much **more campaign budget** is required for them to convert as compared to other customer segments.

From the `RFM_churn` plots, we should retain customers with **higher age** and **lower debt** to reduce the likelihood of them exiting from the bank.