Models that were considered included an XGBoost Random Forest Classifier. XGBRF Classifier was not considered because of low interpretability. Switched to RFM model which contains clearer parameters for segmentation by quantiles on customer behavior data.

Models were selected on interpretability and accuracy. The resulting model was interpreted using SHAP.

SHAP (Shapley Additive explanations) is a method for interpreting machine learning models by attributing each feature's contribution to a prediction. It uses concepts from game theory to fairly distribute the impact of features, showing how each one influences the final output. Positive SHAP values indicate features that increase the prediction, while negative values decrease it. SHAP provides both global and local interpretability, helping to understand overall model behaviour as well as individual predictions.

### 1. **Data Loading**
```python
rfm = RFM(engine)
churn = RFM_churn(rfm, churn)
engage = Engagement(engine)

churn = Churn(engine)
data = churn
X = data.get_X()
y = data.get_y()
```
- Initializes and loads data using custom classes:
  - **RFM**, **Churn**, and **Engagement**: These are likely classes defined in the custom `dataset` module that load specific datasets using a database connection (`engine`).
  - The variables `X` and `y` are the features and target labels obtained from the `Churn` dataset.

### 2. **Data Transformation**
```python
ct = Transform(data)
X, y = ct.get_Xy()
```
- **Transform**: A custom transformation class from the `models` module. It takes in the dataset and transforms the data (likely preprocessing steps like scaling, encoding, or feature extraction).
- `X` and `y` are transformed versions of the original feature and target sets.

### 3. **Training the Model**
```python
def train(X, y, pipeline, parameters):
        grid_search = GridSearchCV(pipeline, parameters, cv=2, n_jobs=12, return_train_score=True, verbose=2)
        grid_search.fit(X, y)
        return grid_search, grid_search.best_estimator_[-1]
_, best_estimator = train(X, y, pipeline, parameters)
```
- Defines a `train` function that:
  - Uses **GridSearchCV** to perform hyperparameter tuning on the machine learning pipeline.
  - `cv=2`: 2-fold cross-validation is used.
  - `n_jobs=12`: Utilizes 12 CPU cores for parallel processing.
  - Returns the best estimator from the grid search.
- `best_estimator` is the final trained model.

### 4. **Explaining the Model**
```python
best_estimator.explain(data, ct)
shap_df = best_estimator.get_shap(X_col='yearly_income', y_col='churn', y_val='yes')
```
- **explain**: This method is likely part of the `best_estimator` and utilizes SHAP values to provide model interpretability, giving insights into feature importance.
- Retrieves a DataFrame of SHAP values called `shap_df`, focusing on the relationship between `yearly_income` and `churn`.

### 5. **Visualization of Trends**
- Plots a scatter plot of the SHAP values:
  - X-axis: likely the SHAP values for `yearly_income`.
  - Y-axis: the feature values or the corresponding churn probabilities.

![2024-11-14 14 23 10](https://github.com/user-attachments/assets/ddf3587c-7ea4-44a2-b62f-dc29491c4fcb)

The observed trend on customer income is that customers with lower incomes tend to have a higher likelihood of churning.

![2024-11-14 14 48 42](https://github.com/user-attachments/assets/4b58db78-88d7-4f0a-87ab-2972d344f962)

The observed trend on customer debt is that customers with higher debt tend to have a higher likelihood of churning.

### 6. **Opportunities for Targeted Marketing**
- Target customers with lower income levels with more marketing campaigns and incentivise them with higher loans to reduce the likelihood of them churning.
- 

### **Summary**
The code sets up a data science pipeline to:
1. Load and preprocess customer data related to churn prediction.
2. Train a machine learning model using hyperparameter tuning with `GridSearchCV`.
3. Use SHAP values to explain the impact of features (e.g., `yearly_income`) on customer churn.
4. Visualize the relationship using a scatter plot.
