## Table of Contents

1. [Purpose](#1-purpose)
2. [Answering the real time challenge](#2-answering-the-real-time-challenge)
3. [Data Understanding](#3-Data-Source)
   - [3.1 Data Understanding](#31-data-understanding)
   - [3.2 Data Dictionary](#32-data-dictionary)
   - [3.3 Data Exploration](#33-data-exploration)
4. [Data Preparation](#4-data-preparation)
   - [4.1 Data Cleaning Process](#41-data-cleaning-processes)
   - [4.2 Feature engineering techniques](#42-feature-engineering-techniques)
   - [4.3 SMOTE](#43-smote)
5. [Modelling](#5-modelling)
   - [5.1 Modelling techniques considered](#51-modelling-techniques-considered)
   - [5.2 Model selection criteria](#52-model-selection-criteria)
   - [5.3 Detailed description of chosen model](#53-detailed-description-of-chosen-model)
   - [5.4 Model Optimisation](#54-model-optimisation)
   - [5.5 Model performance metrics and interpretation](#55-model-performance-metrics-and-interpretation)
   - [5.6 Model performance report](#56-model-performance-report)

6. [Evaluation](#6-evaluation)
   - [6.1 Evaluation of model to meet business objectives](#61-evaluation-of-model-to-meet-business-objectives)
   - [6.2 Limitations of current approach](#62-limitations-of-current-approach)
   - [6.3 Suggestions for model improvements](#63-suggestions-for-model-improvements)

<br>

# 1. Purpose
When it comes to advertising multiple products to customers a significant problem arises. Which product should we prioritise showing to customers? Given the frequency of advertisements in our daily lives the atention span we can afford to these advertisements is fleeting at best. A poor choice of product to show our customers can lead to disastrous consequences. Not only is this a waste of advertising funds, the customer can also be annoyed by the irrelevant advertisements and take action to avoid them, either by ignoring them or blocking off our marketing channel if possible, such as muting our email advertisements. Even if a customer is potentially interested in multiple products, we should prioritise the product they want the most to maximise the likelyhood that they would do business with us, and possibly stay as a recurring customer.

Fortunately, banks have access to a large amount of data from their customers which if utilised properly, can be a powerful asset to make data driven decisions and signifcantly boost the success rate of marketing campaigns. However another problem appears: the potential of data is difficult to harness due to its cryptic and indirect nature. It is difficult to understand how seemingly irrelevant pieces of information can suggest that a customer is more receptive to a particular product.

In this part of the project we will address the question of "Which product should we prioritise showing to customers" by creating a recommendation system that is driven by data. To do this we will go through how bank data can be cleaned, processed and finally utilised to develop an intepretable machine learning model that can make the data driven recommendations.

# 2. Answering the real time challenge

In addition to the task mentioned in the problem statement, we would also like to ensure that our solution is resilient in the face of changes due to various events that happen in the world. As such, we will prepare two additional datasets alongside the original dataset to test the viability of our solution.

1. **Simulated Datasets for Real-Time Scenarios**  
   - **Pandemic Scenario (COVID-19):**  
     The dataset represents gradual changes in customer behavior and economic conditions during a pandemic.  
     - **Dynamic Scenario Simulation:** The pandemic dataset reflects evolving customer preferences and spending behaviors over time. This allows the system to adapt continuously to the scenario, mimicking real-time crises where prolonged adaptability is crucial.  

   - **Crisis Scenario (Meteor Strike):**  
     The dataset simulates abrupt changes caused by a sudden crisis event.  
     - **Crisis Simulation:** It tests the algorithm's immediate responsiveness to a single disruptive event, verifying its ability to adapt rapidly while maintaining prediction quality.

2. **Performance and Resilience Measurement**  
   - The model's output is evaluated across three datasets: the original, pandemic, and meteor scenarios.  
   - This helps measure the algorithm's resilience and ensures its predictions remain accurate even under unforeseen shifts.

---

### Adjustments for Hypothetical Meteor Dataset  

1. **Population Adjustment:**  
   - Assumes a 90% reduction in the population of Spain’s northern states due to external factors.  
   - Models population dynamics with the remaining 10% representing those who stayed or relocated.  

2. **Gross Income Adjustment:**  
   - Assumes a 20% reduction in gross income, reflecting the economic impact of workforce reductions.  
   - Proportional income loss is calculated based on an equal distribution of the population across Spain.

---

### Adjustments for Hypothetical COVID-19 Dataset  

1. **Deceased Index Adjustment:**  
   - Based on population data from Worldometer and mortality percentages from the Real Instituto Elcano.  
   - Reflects a 0.15% population decline over two years, translating to a monthly decrease of 0.00625%.  

2. **Gross Income Adjustment:**  
   - Incorporates a 10% GDP decline over two years, as reported by the Real Instituto Elcano.  
   - Adjusted as a monthly decrease of 0.4167% (1/24th per month).

---

### Why Labels Do Not Change in This Dataset  

1. **Loans:**  
   - Long-term financial commitments with minimal short-term responsiveness.  
   - Major changes, such as defaults, are rare and occur gradually due to legal and policy processes.

2. **Fixed Deposits:**  
   - Incentivized to remain until maturity, reducing premature withdrawals even during crises.  
   - Interest rate adjustments are rare and do not significantly impact stability.

3. **Credit Cards:**  
   - Cancellation during crises is less likely as customers may rely on credit for financial stability.  
   - Banks prioritize stabilizing core operations, delaying cancellation processes.

4. **Bank Accounts:**  
   - Account creation or closure reflects long-term decisions rather than short-term crises.  
   - Accounts act as financial anchors, minimizing abrupt changes in their status.

In summary, these financial products reflect long-term commitments, making their labels relatively resistant to rapid change during crises.



# 3. Data Source
# 3.1 Data Understanding
The dataset is acquired from Santander Bank, originally founded in Spain as Banco Santander, is a major global financial institution headquartered in Madrid, Spain. It operates in numerous countries across Europe, North and South America, and parts of Asia, and is known for a broad range of banking services. 

While the dataset does not contain information on any real customer due to privacy concerns, the data is still representative of typical customers. It contains information of the (hypothetical) customer such as their age, household gross income, martital status and so on. This data once prepared will provide the crucial clues of the customer's financial and social situation needed in order to develop a machine learning model that can make accurate predictions of what products we should recommend to customers.

The dataset is in spanish and hence will need to be translated to english for interpretability.

# 3.2 Data Dictionary
[DataDictionaryReco.csv](https://github.com/user-attachments/files/17774010/DataDictionaryReco.csv)

# 3.3 Data Exploration

We begin visualising and gathering insights from the data. We can also narrow down which data columns are useful should be kept for machine learning and which are redundant should be discarded. 

This section involves a few parts:
1. Plotting a graphs of a few columns to gather insight
2. Correlation matrix to find redundant data columns
3. Counting the number of unique classes in each categorical data column, which is important as we will need to convert these columns into numerical columns

3.3.1) Plotting a graphs for a few columns to gather insight

![image](https://github.com/user-attachments/assets/156a1482-8efb-44c4-809d-57be9317370e)

### Analysising distribution of gross_income and age
Majority of the customers are between 20-29 years of age and the mode of income is between 30-100k. This suggests that a large number of customers at santender are young adults who just started working. We should prioritise products that appeal to this group of people.

![image](https://github.com/user-attachments/assets/1ffaafcc-14d3-4510-b778-2c8dcc46e7c8)

### Observations from average income to age group plot
According to the plot of average gross_income to age group, the gross_income is very evenly distributed. We noticed that the income of people aged 0-9 is roughly equal to the other age groups which was very odd. After further research, we found that this column "gross_income" refers to gross income of the household rather than the individual's gross_income. The higher gross_income of age groups 0-9 and 10-19 implies that households with higher gross income are more likely to have children.

## 3.3.2 Correlation matrix

![image](https://github.com/user-attachments/assets/3730b1fb-b672-414a-ba92-7713617cbdb6)

We use a correlation matrix to determine which columns to remove, a correlation matrix determines how strongly related any two columns are to each other, in other words how similar the patterns of two columns of data are. By finding feature columns that are strongly correlated to each other we can remove redundant columns. For example the columns province_name and province_code refer to the same province and hence it is pointless for a machine learning model to use both columns. In fact it is harmful to the model as it adds noise to the data and leads to poorer model performance.

From the correlation matrix we found that the following 4 features: customer_type_start_month, spouse_employee_index, address_type, and country_residence are blank. This occured after removing all missing values which implies these columns only have one value and hence useless columns. 
In addition: 
primary_customer_status and last_primary_customer_date are highly correlated with 0.9 
activity index is correlated to customer_relation_type with -0.8
province_code and province_name are also highly correlated at 0.9 
seniority_months and contract_length are correlated at 1.0

3.3.3) Counting the number of unique classes in each categorical data column

We will utilize SMOTE and logistic regression in our project, and this will be explained later section. This requires our dataset to contain only numerical columns, hence we need to encode categorical variables. For each unique class in a categorical column, a new binary column will be created. 
For example, if a size column with 6 unique classes (S, M, L, XL, XXL, XXXL) is one hot encoded it will create 6 new binary columns: S, M, L, XL, XXL, XXXL each having a value of 0 or 1 to indicate if that is the value contained in the original column.

We wish to minimize the number of new columns created to reduce dimensionality, enhance training efficiency, and avoid overfitting. To achieve this, we will identify features with the most unique classes and consolidate those categories to lower their count.

![image](https://github.com/user-attachments/assets/9028eeca-1f63-470b-9677-c8a791cd5a19)

### Grouping values in specific columns with large numbers of unique classes
We will reduce the number of classes in province_name by grouping the provinces into 5 regions of spain, namely north, south, east, west, and central. This will be done in the next section.

Next, there are many unique classes in join_channel, but its values are in 3 letter codes such as KAB or KFF. This combined with the fact that these are in a spanish context makes it hard to decipher accurately what these codes means. We have made an attempt to translate it and noticed the join channels can vary widely from "hospital partnership" to "career expo". We hence decided not to group the values in this column as knowing which specific channel a customer joined through could be crucial information on what product they would prefer.  

Finally the column last_primary_customer_date will be removed in the next step as it is highly correlated with another column.

## tSNE plot to understand clustering of customers

![image](https://github.com/user-attachments/assets/7ca3f8e1-691c-4957-830a-815b7ee5fc37)

![image](https://github.com/user-attachments/assets/30c5069a-fa31-4af5-8c90-78d5e96017a1)

![image](https://github.com/user-attachments/assets/4e4b11b5-2c47-4761-b784-e9197fa2a6c4)

![image](https://github.com/user-attachments/assets/9d7a055f-2c08-4385-bad5-5fdcffe04ad6)

tSNE plot analysis
From the plots, for all products there is quite abit of overlap between customers who have the product and those who do not, this means that rule based seperation to classify customers who should or should not have the product would not be insufficient. There seem to be alot of customers who did not purchase products from: fixed deposits, loans and credit/debit cards, while the majority of people have accounts with santender bank. It is important to note that the minority classes tend to be on the right side of the plots and appear to be a subset of the majority classes, there is still hope that we can perform classification to predict which customers would want which product without resorting to random guessing. Machine learning would be useful for this task.


# 4. Data Preparation 
# 4.1 Data cleaning processes

This involves:  
Renaming the columns of the data to english for readability  
Reducing the number of products from 24 to 4 by grouping them into 4 broadly defined products  
Handling missing values  

4.1.1) Renaming columns

Columns were renamed according to this dictionary
[santender_translations.csv](https://github.com/user-attachments/files/17774076/santender_translations.csv)

4.1.2) Grouping all bank products into 4 broad products
The 4 product types that encompass all the products have are:

fixed-deposits  
loan  
accounts   
credit and debit cards  

The products have been grouped according to this table:
[ProductGroupingReco.csv](https://github.com/user-attachments/files/17774090/ProductGroupingReco.csv)

4.1.3) Grouping provinces into regions 
From the plot that counts the number of unique classes, we plan to reduce the number of columns created from one hot encoding of province_name columns by grouping provinces into regions. When doing this we check the distributions of province_name columns and which region they would fall under to ensure a sufficiently even distribution of rows of data into each region.

![image](https://github.com/user-attachments/assets/499cbcfc-b49c-4480-8835-9ce4d00c342f)

Checking the distribution of customers in the different provinces. We will be grouping them into 5 regions so we have to ensure the distribution is not too skewed. The most populated province is Madrid and Barcelonia, madrid is in the central and barcelonia is in the east

![image](https://github.com/user-attachments/assets/644cd50d-94e5-423d-8e12-27ac73c7d30c)

The provinces have been evenly distributed into 5 regions: North, South, East, West and Central

4.1.4) Handling missing values

Before explaining how missing data is handled we will give a brief explanation of how data is stored.
Data is organised by rows and columns, each row of data is an entry pertaining to one customer. On the other hand, each column represents one detail of all customers. This is an example of a data table, note that the first row of a data table usually contains the title of each column

| Name  | Age | Married |
|-------|-----|---------|
| Alice | 30  | Yes     |
| Bob   | 25  | No      |

When it comes to missing data, we have to make a choice based on what kind of data is in that column of data:

1) If the column is binary (either 0 or 1) we can replace the missing value with either 0 or 1, based on contextual information
2) If the column is numerical we can set the missing value to be the median of all values in that column
3) We can drop the row with the missing value if there are very few of such rows and the data column is not a crucial feature

"Gross income" and "age" are crucial features in determining a customer's economic status, which influences their likelihood of purchasing a product. Additionally, dropping rows without values in this field is not justifiable, as we cannot compel customers to disclose this information in real life, and excluding those who refuse to do so will skew the data we have of customers. Option 1 and 3 have been eliminated. Therefore, we will be imputing the median value for the missing values in this column.

![image](https://github.com/user-attachments/assets/c9ceaf08-333a-40c5-8485-b3d3a4bfa545)

### Plot to find missing values
The spouse_employee_index, which is whether the customer is a spouse of an employee in santender, has many missing values. Since there should be many more customers than employees in santender, we can assume that a person is very unlikely to be a spouse of an employee at santender. Hence we will replace any missing values of spouse_employee_index to 0.
The other columns have very few missing values, so we remove any rows with missing values in these columns.


# 4.2 Feature engineering techniques

This includes:
1) Combining columns to get more useful columns
2) Dropping redundant columns
3) One hot encoding for categorical data

 4.2.1) Combining columns

Report_date and contract_start_date do not provide much meaningful information on their own, so we combined them into contract_length by taking the difference between the two dates, which is a more insightful numerical feature

We will utilize SMOTE and logistic regression in our project, and this will be explained later section. This requires our dataset to contain only numerical columns, hence we need to encode categorical variables. For each unique class in a categorical column, a new binary column will be created.
For example, if a size column with 6 unique classes (S, M, L, XL, XXL, XXXL) is one hot encoded it will create 6 new binary columns: S, M, L, XL, XXL, XXXL each having a value of 0 or 1 to indicate if that is the value contained in the original column.

We wish to minimize the number of new columns created to reduce dimensionality, enhance training efficiency, and avoid overfitting. To achieve this, we will identify features with the most unique classes and consolidate those categories to lower their count.

From the [data exploration plot](#332-correlation-matrix), we find that province_name has the highest number of classes. We will reduce the number of classes in province_name by grouping the provinces into 5 regions of spain, namely north, south, east, west, and central. 

Another consideration from the [data exploration plot](#332-correlation-matrix) is that here are many unique classes in join_channel, but its values are in 3 letter codes such as KAB or KFF. This combined with the fact that these are in a spanish context makes it hard to decipher accurately what these codes means. We have made an attempt to translate it and noticed the join channels can vary widely from "hospital partnership" to "career expo". We hence decided not to group the values in this column as knowing which specific channel a customer joined through could be crucial information on what product they would prefer.  


 4.2.2) Dropping redundant columns

From the [correlation matrix earlier](#332-correlation-matrix), we found that the following 4 features:
customer_type_start_month,
spouse_employee_index,
address_type,
and country_residence,
are blank. This occurred after removing all missing values, which implies these columns only have one value and are hence useless columns. 

This is confirmed by this print output:
Unique values in 'customer_type_start_month': [1.] 
Unique values in 'spouse_employee_index': [0.] 
Unique values in 'address_type': [1.] 
Unique values in 'country_residence': ['ES']

In addition a few columns had strong correlation:
primary_customer_status and last_primary_customer_date are highly correlated at 0.9
activity_index is correlated to customer_relation_type at -0.8
province_code and province_name are also highly correlated at 0.9
seniority_months and contract_length are correlated at 1.0




 4.2.3) One hot encoding for categorical data

The categorical columns are: 'gender', 'customer_relation_type', 'residence_index', 'foreigner_index', 'join_channel', 'deceased_index', 'customer_segment', 'region'
After one hot encoding the number of columns went from 17 columns to 70 columns

# 4.3 SMOTE

Checking for dataset imbalance is crucial because imbalanced datasets can bias models, favoring the majority class and leading to poor performance for the minority class. This can result in high accuracy but low recall for important but rare events like fraud detection or disease diagnosis.  

We decided to use SMOTE (Synthetic Minority Over-sampling Technique) to address this imbalance because it generates synthetic samples for the minority class, rather than duplicating existing ones. This balances the class distribution without overfitting, helping the model better capture the minority class's characteristics and improving recall.  

Other methods to handle imbalance include undersampling the majority class or using class weights. Undersampling can reduce information from the majority class, while class weighting adjusts focus during training. SMOTE is preferred here because it preserves the dataset's integrity and enhances the model's ability to learn from the minority class.  

It's important to remember that imbalance only matters for target labels, not features, as we're focused on improving classification for the imbalanced target classes.  

This involves two steps:
1. Splitting the data into training and testing data, SMOTE is only run on training data. This ensures that the test data remains a true representation of real-world data, reflecting the actual distribution of class labels. If SMOTE were applied to the test set, it would distort the performance evaluation by introducing synthetic data, which could lead to overly optimistic or biased results.
2. Perform SMOTE on training data and observe the distribution of target labels before and after SMOTE

To illustrate the class imbalance in dataset we have created 4 tables each showing the class imbalance for each product. class 0 means customer does not have the product while class 1 means customer has the product

Before SMOTE:

Class imbalance for 'fixed_deposits':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |    87248 |      97.7262 |
|       1 |     2030 |       2.2738 |

Class imbalance for 'loan':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |    89141 |    99.8465   |
|       1 |      137 |     0.153453 |

Class imbalance for 'credit_card_debit_card':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |    79814 |      89.3994 |
|       1 |     9464 |      10.6006 |

Class imbalance for 'account':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       1 |    87970 |     98.5349  |
|       0 |     1308 |      1.46509 |

We notice that there is a high class imbalance, we do not have enough of the minority class to train our model. Hence we will need a method to resolve this imbalance, our plan is to use SMOTE.

After SMOTE

Class imbalance for 'fixed_deposits':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |   102680 |      85.5667 |
|       1 |    17320 |      14.4333 |

Class imbalance for 'loan':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |   104836 |      87.3633 |
|       1 |    15164 |      12.6367 |

Class imbalance for 'credit_card_debit_card':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       0 |    91186 |      75.9883 |
|       1 |    28814 |      24.0117 |

Class imbalance for 'account':
|   Class |   Counts |   Percentage |
|--------:|---------:|-------------:|
|       1 |    96119 |      80.0992 |
|       0 |    23881 |      19.9008 |

For a dataset with four binary target columns representing four products, there are 2x2x2x2 = 16 possible combinations of these binary values. However, in practice, only eight distinct combinations may be present. Achieving an even 50/50 class distribution for each combination is impractical, as this would require perfect uniformity, which is rare in real-world data.

The best achievable proportion for each class in a balanced dataset is approximately 12.5% (1/8). To address this imbalance, SMOTE (Synthetic Minority Oversampling Technique) is used to generate synthetic samples for underrepresented classes. This ensures there are enough instances of minority classes, enabling the model to train effectively and make predictions without being biased toward the majority classes.


# 5. Modelling
# 5.1 Modelling techniques considered

Given that the task is to find out which product we should prioritise showing to customers we decided to treat it as a classification problem, where we need to predict the likelihood of a customer wanting each product (hereby referred to as the desirability of the product). The approach we will take is if a customer does not have a product but the model believes a product is highly desireable to an inidividual, we will market that product to the customer. Hence after using machine learning to find out the desirability of all products, we will rank the products according to their desirability and prioritise the most desire product, if the customer does not have this product yet. The rationale behind this is that if a customer already has a product it would be a waste of resources to market the same exact product to the customer again.     
This method is also referred to as a pointwise learning to rank approach, and it excels as it is simple, flexible, and efficient for use in large datasets, like the ones that we will work with in a bank.  

Given that we can leverage bank data and the dataset we are working with has clear labels (after translation), it would be best to use supervised learning.
The list of models we considered that are supervised learning and handle classification tasks include the following models:  

Logistic Regression: Predicts the likelihood of something happening  
Decision Tree: Makes decisions based on a series of questions (like a flowchart)  
Random Forest: Combines many decision trees for more accurate predictions  
Support Vector Machines: Finds the best way to divide data into groups  
Neural Network: Learns patterns like the human brain  
Gradient Boosting: Improves predictions by learning from mistakes.  


# 5.2 Model selection criteria

We start by considering the context of our dataset and our task:  

1) The bank dataset is very large. While we are using a smaller subset of this dataset for our project, the model must be able to accomodate a large dataset   
2) We want to market to customers who actually want our product. If a customer has a low desirability score for all products, we should have a way of noticing that. This will tell us which customers to prioritise marketing to. This means we should use a model should not solely produce a ranking, but also produce a desirability score (from 0 to 1) that shows the probability the customer would want a product.  
3) The model should also be easy to interpret, a key purpose of this project is to gain insight about customer purchasing patterns.   

Based on these criteria, we chose Logistic Regression.

**Why logistic regression?**   

Handles Large Datasets: Logistic Regression is computationally efficient and can handle large datasets like those we would have from a bank.
Produces Probability Scores: It directly outputs probabilities (between 0 and 1), which can be interpreted as desirability scores.  
Interpretability: Logistic Regression models are relatively easy to interpret. Coefficients associated with each feature can provide insights into the importance of different factors influencing the outcome.  

**Why not the other models?**

Decision Trees, Random Forests, and Gradient Boosting: While these models can be highly accurate, they can be less interpretable, especially as they become more complex.  
Support Vector Machines: While effective for classification, they might not be as efficient for large datasets and can be less interpretable.  
Neural Networks: While powerful, neural networks can be complex and difficult to interpret, especially for smaller datasets. They can also be computationally expensive to train.  

In conclusion, Logistic Regression provides a good balance of accuracy, efficiency, and interpretability, making it a suitable choice for the given task and dataset. 



# 5.3 Detailed description of chosen model

Logistic Regression is a machine learning model we can use to predict the probability of an event, providing an output between 0 and 1. In the context of this task it is calculating the probability a customer wants a particular product based on information about them, we will do this for all products in the bank.

**How It Works:**

Weighted Features and Likeliness Values: Logistic Regression takes each feature (such as customer income or age) and multiplies it by a weight specific to that feature, producing a "likelihood factor." These likelihood factors represent how much each feature contributes to the final probability. All likelihood factors are then summed, forming a combined value that represents the overall likelihood that a customer would want the product.

Sigmoid Function:  
This combined likelihood value is passed through the sigmoid function, which "squeezes" it into a range between 0 and 1:

Adjusting Weights:  
During training, the weights are adjusted to minimize the difference between predicted desirability scores and actual customer interest. This helps the model to learn more accurately which features are most relevant for predicting product desirability

Now that the purpose and rationale behind the model has been explained, this is how we will implement the logistic regression model:  

For each product one logistic regression model is dedicated to calculate the desirability of that product, this is done for all products.
The desirability is ranked from highest to lowest in a list. Next we go down the list and check if the customer already has the product, if they do we skip that product and go to the next most desirable product. The final result is a list of products that we would recommend to a customer in order of ranking.



# 5.4 Model optimisation  
Here we answer two questions:

1) What performance metric(s) to use to assess the model? 
2) How to optimise model performance?

(1) What performance metric to use to assess the model?   

We used Recall (aka True Positive Rate) for 'fixed_deposits', 'loan', 'credit_card_debit_card', and True Negative Rate for 'account'. We will also provide accuracy as a measurement of overall model performance. The justification behind this will be in section 6: Choice of performance metrics to fit business objectives

(2) How to optimise model performance?  

Short answer: We use hyperparameter tuning.  

Long answer:  
   Model optimization by hyperparameter tuning involves adjusting the settings (hyperparameters) of a model to improve its performance. Hyperparameters are configurations that control the learning process but are not learned from the data itself. By tuning them, we can find the best combination that leads to higher accuracy or better performance on our chosen metric.

   For logistic regression, hyperparameter tuning typically involves adjusting settings like:

C: Controls how much the model should focus on fitting the data; lower values make it simpler.     
penalty: Determines how the model handles complexity ('l1' for Lasso, 'l2' for Ridge).      
solver: Specifies the method used to find the best solution (e.g., 'liblinear', 'saga').      
max_iter: Sets the maximum number of attempts the model can make to find the solution      

These hyperparameters can be tuned using methods like grid search or randomized search to find the best configuration for the model.  

   In addition to these settings, we can adjust the threshold that determines if the model predicts a customer will buy a product or not. This helps improve the results. During training, it's important for the model to give a clear "yes" or "no" answer so it can be judged as either correct or wrong. Changing the threshold affects the model's performance, with some thresholds improving certain metrics while others make them worse. We can plot these changes to find the best balance between accuracy and the chosen metric.

# 5.5 Model performance metrics and interpretation  
This involves two questions:

1) What performance metric(s) to use to assess the model? 
2) How to optimise model performance?

(1) What performance metric to use to assess the model?   

We used Recall (aka True Positive Rate) for 'fixed_deposits', 'loan', 'credit_card_debit_card', and True Negative Rate for 'account'. We will also provide accuracy as a measurement of overall model performance. The justification behind this will be in in a later section: Choice of performance metrics to fit business objectives

(2) How to optimise model performance?  

Short answer: We use hyperparameter tuning.  

Long answer:  
   Model optimization by hyperparameter tuning involves adjusting the settings (hyperparameters) of a model to improve its performance. Hyperparameters are configurations that control the learning process but are not learned from the data itself. By tuning them, we can find the best combination that leads to higher accuracy or better performance on our chosen metric.

   For logistic regression, hyperparameter tuning typically involves adjusting settings like:

C: Controls how much the model should focus on fitting the data; lower values make it simpler.
penalty: Determines how the model handles complexity ('l1' for Lasso, 'l2' for Ridge).
solver: Specifies the method used to find the best solution (e.g., 'liblinear', 'saga').
max_iter: Sets the maximum number of attempts the model can make to find the solution

These hyperparameters can be tuned using methods like grid search or randomized search to find the best configuration for the model.  

   In addition to these settings, we can adjust the threshold that determines if the model predicts a customer will buy a product or not. This helps improve the results. During training, it's important for the model to give a clear "yes" or "no" answer so it can be judged as either correct or wrong. Changing the threshold affects the model's performance, with some thresholds improving certain metrics while others make them worse. We can plot these changes to find the best balance between accuracy and the chosen metric.

# 5.6 Model performance report

There are 3 scenarios that we tested our model on: A normal scenario where nothing is happening, Covid-19 pandemic, and finally a situation in which a meteor hit the North of Spain
The explanation and justification of the scenarios can be found [here](#2-answering-the-real-time-challenge)
The threshold for logistic regression is chosen by referring to the graph and choosing the threshold with a good balance of the business focused metric (either recall or specificity) and general performance (accuracy). Other thresholds can be chosen for a different combination of results.

# Normal scenario

![image](https://github.com/user-attachments/assets/1ae95288-2f2b-4550-8392-9179177622ea)
Best parameters for fixed_deposits: {'penalty': 'l2', 'C': 0.001}    
Confusion Matrix for fixed_deposits at threshold 0.50:    
[[15719  1706]    
 [   77   354]]     
Recall for fixed_deposits at threshold 0.50: 0.8213     
Accuracy for fixed_deposits at threshold 0.50: 0.9001     

![image](https://github.com/user-attachments/assets/f48c3121-09bd-49e5-acdf-a4eec3848d5f)
Best parameters for loan: {'penalty': 'l1', 'C': 0.001}       
Confusion Matrix for loan at threshold 0.50:     
[[14099  3730]     
 [    3    24]]    
Recall for loan at threshold 0.50: 0.8889    
Accuracy for loan at threshold 0.50: 0.7909     

![image](https://github.com/user-attachments/assets/cb2dcd56-693a-4c09-95fc-75014b3b243f)
Best parameters for credit_card_debit_card: {'penalty': 'l1', 'C': 0.001}    
Confusion Matrix for credit_card_debit_card at threshold 0.50:     
[[11201  4776]     
 [   64  1815]]     
Recall for credit_card_debit_card at threshold 0.50: 0.9659     
Accuracy for credit_card_debit_card at threshold 0.50: 0.7289     

![image](https://github.com/user-attachments/assets/44ee5788-0930-46dd-ab4d-fa46e72284b0)
Best parameters for account: {'penalty': 'l2', 'C': 10}     
Confusion Matrix for account at threshold 0.80:      
[[  156   107]     
 [ 3902 13691]]     
Specificity for account at threshold 0.80: 0.5932     
Accuracy for account at threshold 0.80: 0.7755     

# Covid

![image](https://github.com/user-attachments/assets/2bed5617-aa70-40ce-96c7-affe2af630d0)
Best parameters for fixed_deposits: {'penalty': 'l2', 'C': 0.001}     
Confusion Matrix for fixed_deposits at threshold 0.50:     
[[15763  1723]     
 [   61   325]]     
Recall for fixed_deposits at threshold 0.50: 0.8420    
Accuracy for fixed_deposits at threshold 0.50: 0.9002    

![image](https://github.com/user-attachments/assets/3f6b3e78-04f7-4aed-9e8e-3a4e0922799a)
Best parameters for loan: {'penalty': 'l1', 'C': 0.001}     
Confusion Matrix for loan at threshold 0.50:     
[[14162  3670]     
 [    3    37]]     
Recall for loan at threshold 0.50: 0.9250     
Accuracy for loan at threshold 0.50: 0.7945    

![image](https://github.com/user-attachments/assets/a7b41f39-1245-44fc-9dfb-fc23703c1fe8)
Best parameters for credit_card_debit_card: {'penalty': 'l1', 'C': 0.001}     
Confusion Matrix for credit_card_debit_card at threshold 0.50:    
[[11185  4847]        
 [   60  1780]]      
Recall for credit_card_debit_card at threshold 0.50: 0.9674     
Accuracy for credit_card_debit_card at threshold 0.50: 0.7254     

![image](https://github.com/user-attachments/assets/ea6214db-857a-4b7e-b73e-8aa81df666fb)
Best parameters for account: {'penalty': 'l1', 'C': 1}     
Confusion Matrix for account at threshold 0.80:    
[[  160   106]    
 [ 4068 13538]]     
Specificity for account at threshold 0.80: 0.6015     
Accuracy for account at threshold 0.80: 0.7665     


# Meteor

![image](https://github.com/user-attachments/assets/d4e0bf03-86f6-4282-8206-565c756872ef)
Best parameters for fixed_deposits: {'penalty': 'l2', 'C': 0.001}     
Confusion Matrix for fixed_deposits at threshold 0.50:     
[[15758  1728]    
 [   61   325]]    
Recall for fixed_deposits at threshold 0.50: 0.8420    
Accuracy for fixed_deposits at threshold 0.50: 0.8999    

![image](https://github.com/user-attachments/assets/97f12bad-aa4e-4e1a-b282-c50b98f591fd)
Best parameters for loan: {'penalty': 'l1', 'C': 0.001}     
Confusion Matrix for loan at threshold 0.50:     
[[14162  3670]    
 [    3    37]]       
Recall for loan at threshold 0.50: 0.9250     
Accuracy for loan at threshold 0.50: 0.7945     

![image](https://github.com/user-attachments/assets/7b6e297f-26db-4ab3-bba4-685dca03acce)
Best parameters for credit_card_debit_card: {'penalty': 'l1', 'C': 0.001}    
Confusion Matrix for credit_card_debit_card at threshold 0.50:    
[[11185  4847]    
 [   60  1780]]     
Recall for credit_card_debit_card at threshold 0.50: 0.9674    
Accuracy for credit_card_debit_card at threshold 0.50: 0.7254     

![image](https://github.com/user-attachments/assets/99d67cb5-b23f-498c-983f-7031fbcf2ea9)
Best parameters for account: {'penalty': 'l1', 'C': 1}     
Confusion Matrix for account at threshold 0.80:     
[[  158   108]     
 [ 4059 13547]]     
Specificity for account at threshold 0.80: 0.5940     
Accuracy for account at threshold 0.80: 0.7668     


# 6. Evaluation
# 6.1 Evaluation of model to meet business objectives
This section includes:
1. The choice of performance metrics to fit business objectives
2. Summary report of model performance and results evaluation


**(1) The right choice of performance metrics to fit business objectives:**  
As we have observed from the data, the products 'fixed_deposits', 'loan', 'credit_card_debit_card' are rarely purchased by customers (hereby referred to as subscription rate, and this case these 3 products have a low subscription rate), while the subscription rate for account is high. 

Here is a quick explanation of what TP, FN, TN, and FP means:

TP = True Positive     
Finding willing customers: Model correctly recommends products to suitable customers (those who want the product)  
FN = False Negative:    
Missed opportunities: Model chooses not to recommend a product to a customer who actually wants it. This mistakes causes us to lose out on a potential customer

TN = True Negative      
Avoid unnecessary advertising: Model correctly chooses not to recommend the product to an customer (who does not want the product)      
FP = False Positive      
Unnecessary advertising: Model recommends poor choice of product to a customer, and customer does not want the product. This results in wasted cost of advertising

For a high subscription rate, most customers already have the product and we would not want to waste funds advertising to these customers. In addition for the customers who do not yet have this product, they are very likely to have heard of the product through word of mouth from the rest of the people already have the product. Hence in this situation we are interested in avoiding uneccessary marketing of the product to those who do not want it. Unecessary advertisements may annoy the customer (an issue outlined in the problem statment). Hence we are use specificity when dealing with the logistic regression model for account, which is the True Negative Rate (TNR) which is calculated by: True Negative (TN), False Positive (FP)
TNR = TN / (TN + FP)  
This metric rewards correct guesses for customers who do not want the product (True negatives) while punishing the model for wrongly assuming customers want the product when they do not (False Positives)  

For the products with a low subscription rate: ‘fixed_deposits’, ‘loan’, and ‘credit_card_debit_card’, we are interested in maximizing the True Positive Rate (TPR), also known as Recall. This is calculated by: True Positive (TP), False Negative (FN)  
TPR = TP / (TP + FN)   
This metric captures the proportion of actual subscribers that the model correctly identifies as wanting the product. Since only a small fraction of customers are likely to want these products, our primary objective is to accurately identify these few interested customers to ensure we can target them effectively. Missing these interested customers would mean lost opportunities for the bank. In this situation, we want to reward the model for correctly identifying interested customers (True Positives), while penalizing it for failing to recognize customers who would subscribe to the product (False Negatives).  

It is important to note that while focusing on metrics like TNR for high subscription products and TPR (or recall) for low subscription products, it's important to also report accuracy alongside those metrics. Accuracy provides a general view of the model's overall performance, reflecting its ability to make correct predictions across both positive and negative classes. For high subscription rate products, accuracy ensures that TNR improvements do not come at the expense of general performance. For low subscription rate products, accuracy helps avoid overfitting to recall by balancing the correct classification of both interested and uninterested customers.

# 6.2 Limitations of current approach
Logistic regression struggles with capturing interactions between multiple features unless these interactions are explicitly added to the model as additional features. For example, customer preferences for specific bank products may depend on the interaction between "income" and "age," or "marital status" and "product usage." If these interactions are not explicitly defined, logistic regression will treat each feature independently, failing to model the more intricate relationships between them.

In the context of a recommendation system, customer decisions are rarely driven by individual features in isolation. More commonly, a customer's likelihood of adopting a product will depend on a combination of several factors. For example, a customer with a high income might be more likely to take a premium account, but this decision could also depend on other factors like the customer’s age, location, or prior banking history. Logistic regression, by default, cannot capture such interactions unless they are manually created as new features, which adds complexity to the model.  

# 6.3 Suggestions for model improvements
Feature Engineering: While logistic regression may not capture complex relationships naturally, it can be improved by manually creating interaction terms or non-linear features. For example, combining variables like "age" and "income" to create a new feature ("age-income interaction") could help the model capture more complex patterns. This approach can be computationally efficient and relatively simple to implement, but it still does not fully overcome the limitations of linearity in the model.

Neural Networks: For more advanced improvements, neural networks can be used. They excel at identifying complex non-linear patterns in data and are particularly effective when dealing with large and diverse datasets. Neural networks learn these patterns automatically without the need for manual feature transformations. However, neural networks are computationally expensive, especially when training on large datasets. If you have access to dedicated servers with higher computational power (e.g., GPUs or distributed systems), you can handle the increased resource requirements. That said, neural networks typically require more time to train and fine-tune, so it's important to evaluate if the additional computational cost is justified by the performance improvement.  

