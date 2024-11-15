## Table of Contents
1. [Purpose](#1-purpose)
2. [Model Selected and Key Features](#2-model-selected-and-key-features)
   - [Justification of the choice of model](#21-justification-of-the-choice-of-model)
   - [Key Components](#22-key-components)
3. [Data Preparation](#3-data-preparation)
   - [Data sources and collection methods](#31-data-sources-and-collection-methods)
   - [Data dictionary](#32-data-dictionary)
   - [Initial Data Exploration Findings](#33-initial-data-exploration-findings)
   - [Data Quality Assessment](#34-data-quality-assessment)
4. [Data understanding](#4-data-understanding)
5. [Modeling](#5-modeling)
6. [Results](#6-results)
7. [Evaluation](#7-evaluation)
   - [Limitations of the current approach](#71-limiations-of-the-current-approach)
   - [Suggestions for model improvements](#72-suggestions-for-model-improvements)
<br>

# 1. Purpose
The **RFM** (Recency, Frequency, Monetary) model is used in customer segmentation to analyze and categorize customers based on their purchasing behavior.
<br>

# 2. Model Selected and Key Features
## 2.1 Justification of the choice of model


RFM model has been widely applied in many practical areas in a long history, particularly in direct marketing. RFM is very valuable in predicting response and can boost a company’s profits in a short term, and it is a long-familiar method to measure the strength of customer relationship as RFM can effectively identify valuable customers (Hadi Roshan & Masoumeh Afsharinezhad, 2017). 

RFM analysis helps to identify which customers to invest in, which to nurture, and which are less critical to business results. Unlike demographic or psychographic segmentation, RFM analysis categorizes customers by purchase behavior, focusing on how they shop rather than who they are. This makes it a more actionable approach for sales-driven strategies (Pushpa Makhija, 2024).


## 2.2 Key Components

Each of its components reflects a key aspect of customer behavior:

* **Recency**: How recently a customer has made a purchase. Indicates engagement and potential interest. Customers who have purchased recently are more likely to respond to marketing efforts and promotions.
* **Frequency**: How often a customer makes a purchase. Measures loyalty and ongoing engagement. Frequent buyers have greater attachment to the business and can be targeted with loyalty programs or special offers.
* **Monetary Value**: How much a customer spends. Reflects customer value and profitability. High spenders are valuable for driving revenue and can be rewarded with exclusive perks.

<br>

# 3. Data Preparation
## 3.1 Data sources and collection methods
* We used `users` and `transactions` table from the main data sources.
* These data are collected from [Credit Card Transactions](https://www.kaggle.com/datasets/ealtman2019/credit-card-transactions/data).

## 3.2 Data dictionary

|                   | Column Name       | Data Type      | Description                                      | Example Value       | Nullable   |
|:------------------|:------------------|:---------------|:-------------------------------------------------|:--------------------|:-----------|
| customer_id       | customer_id       | object         | Unique identifier for each customer              | 1781                | False      |
| person            | person            | object         | Full name of the customer                        | Achilles Edwards    | False      |
| current_age       | current_age       | int32          | Age of the customer in years                     | 76                  | False      |
| retirement_age    | retirement_age    | int32          | Expected retirement age of the customer          | 65                  | False      |
| gender            | gender            | category       | Gender of the customer                           | Male                | False      |
| address           | address           | object         | Street address of the customer                   | 2012 Forest Avenue  | False      |
| apartment         | apartment         | int32          | Apartment number (if applicable)                 | 0                   | False      |
| city              | city              | category       | City where the customer resides                  | Hickory             | False      |
| state             | state             | category       | State where the customer resides                 | NC                  | False      |
| zipcode           | zipcode           | category       | Postal code of the customer’s address            | 28602               | False      |
| latitude          | latitude          | float64        | Geographical latitude of the customer’s address  | 36.0                | False      |
| longitude         | longitude         | float64        | Geographical longitude of the customer’s address | -81.0               | False      |
| per_capita_income | per_capita_income | float64        | Average income per person in the customer’s area | 17850.0             | False      |
| yearly_income     | yearly_income     | float64        | Yearly income of the customer                    | 21867.0             | False      |
| total_debt        | total_debt        | float64        | Total debt held by the customer                  | 21103.0             | False      |
| fico_score        | fico_score        | float64        | Customer’s FICO credit score                     | 759.0               | False      |
| num_credit_cards  | num_credit_cards  | int32          | Number of credit cards the customer owns         | 2                   | False      |
| deposits          | deposits          | int32          | Number of deposits made by the customer          | 0                   | False      |
| cards             | cards             | int32          | Number of bank cards held by the customer        | 1                   | False      |
| account           | account           | int32          | Number of bank accounts held by the customer     | 1                   | False      |
| loan              | loan              | int32          | Indicator of whether the customer has a loan     | 0                   | False      |
| amount            | amount            | float64        | Transaction amount in USD                        | 28.0                | False      |
| date              | date              | datetime64[ns] | Date of the recorded transaction                 | 2003-08-14 17:52:00 | False      |

## 3.3 Initial data exploration findings
* Raw dataset have **9994** rows and **23** columns.
The first 5 rows of dataset:

|    |   customer_id | person           |   current_age |   retirement_age | gender   | address               |   apartment | city       | state   |   zipcode |   latitude |   longitude |   per_capita_income |   yearly_income |   total_debt |   fico_score |   num_credit_cards |   deposits |   cards |   account |   loan |   amount | date                |
|---:|--------------:|:-----------------|--------------:|-----------------:|:---------|:----------------------|------------:|:-----------|:--------|----------:|-----------:|------------:|--------------------:|----------------:|-------------:|-------------:|-------------------:|-----------:|--------:|----------:|-------:|---------:|:--------------------|
|  0 |          1781 | Achilles Edwards |            76 |               65 | Male     | 2012 Forest Avenue    |         nan | Hickory    | NC      |     28602 |         36 |         -81 |               17850 |           21867 |        21103 |          759 |                  2 |          0 |       1 |         1 |      0 |       28 | 2003-08-14 17:52:00 |
|  1 |          1457 | Bryce Long       |            32 |               71 | Male     | 4725 North Street     |         nan | Toledo     | OH      |     43608 |         42 |         -84 |               12101 |           24668 |        22338 |          756 |                  1 |          0 |       0 |         1 |      0 |       42 | 2018-05-25 10:15:00 |
|  2 |          0252 | Angie Cox        |            43 |               70 | Female   | 5194 Grant Street     |           6 | Greenville | SC      |     29607 |         35 |         -82 |               24314 |           49577 |       142314 |          694 |                  3 |          0 |       0 |         1 |      0 |      -75 | 2003-09-05 17:13:00 |
|  3 |          1329 | Clay Murphy      |            50 |               64 | Male     | 4480 Hillside Avenue  |           6 | Round Lake | IL      |     60073 |         42 |         -88 |               22578 |           46039 |        79738 |          672 |                  4 |          0 |       0 |         1 |      0 |       59 | 2013-06-22 04:00:00 |
|  4 |          1234 | Santana Masvidal |            52 |               65 | Male     | 14813 El Camino Drive |         nan | Eastpointe | MI      |     48021 |         42 |         -83 |               18487 |           37686 |        41173 |          739 |                  4 |          0 |       0 |         1 |      0 |       24 | 2017-03-30 20:52:00 |


The last 5 rows of dataset:
|      |   customer_id | person         |   current_age |   retirement_age | gender   | address                      |   apartment | city      | state   |   zipcode |   latitude |   longitude |   per_capita_income |   yearly_income |   total_debt |   fico_score |   num_credit_cards |   deposits |   cards |   account |   loan |   amount | date                |
|-----:|--------------:|:---------------|--------------:|-----------------:|:---------|:-----------------------------|------------:|:----------|:--------|----------:|-----------:|------------:|--------------------:|----------------:|-------------:|-------------:|-------------------:|-----------:|--------:|----------:|-------:|---------:|:--------------------|
| 9989 |          0790 | Eduardo Torres |            42 |               73 | Male     | 663 Summit Boulevard         |         368 | Brooklyn  | NY      |     11210 |         41 |         -74 |               23316 |           47542 |         2667 |          725 |                  3 |          0 |       0 |         1 |      0 |        3 | 2008-11-03 07:36:00 |
| 9990 |          0807 | Paola Howard   |            78 |               67 | Female   | 245 Martin Luther King Drive |         nan | Fort Mill | SC      |     29715 |         35 |         -81 |               26707 |           51014 |        23366 |          759 |                  4 |          0 |       1 |         1 |      0 |        5 | 2006-08-15 08:34:00 |
| 9991 |          0067 | Janiyah Foster |            90 |               66 | Female   | 145 River Drive              |         nan | Allentown | PA      |     18102 |         41 |         -75 |               12427 |           19893 |         1712 |          566 |                  3 |          1 |       1 |         1 |      0 |     -100 | 2012-05-04 15:44:00 |
| 9992 |          0058 | Milani Merkel  |            46 |               59 | Female   | 524 Ocean Drive              |          87 | Houston   | TX      |     77056 |         30 |         -95 |               95039 |          193773 |       241571 |          660 |                  1 |          0 |       0 |         1 |      0 |       92 | 2018-02-06 16:03:00 |
| 9993 |          0598 | Valerie Scott  |            50 |               79 | Female   | 6695 River Lane              |           3 | Monroe    | MI      |     48161 |         42 |         -83 |               19736 |           40246 |        74352 |          641 |                  5 |          0 |       0 |         1 |      0 |       10 | 2012-08-14 13:19:00 |

Categorical Columns:
* `gender`: there are 5095 `Female` and 4901 `Male`.
* `num_credit_cards`: most customers have 3 `credit_cards`, less customers have 9 `credit_cards`.

|   num_credit_cards |   count |
|-------------------:|--------:|
|                  3 |    2417 |
|                  4 |    2382 |
|                  5 |    1507 |
|                  2 |    1321 |
|                  1 |     992 |
|                  6 |     858 |
|                  7 |     349 |
|                  8 |     149 |
|                  9 |      19 |

* `deposits`: There are **797** customers with deposits and **9197** with no deposits.

* `cards`: There are **8776** customers with no cards, **1218** with cards.

Numerical Columns:

![image](https://github.com/user-attachments/assets/5588cc34-8088-4a1e-94fa-e843100132ef)
* `current_age` is approximately normally distributed.

![image](https://github.com/user-attachments/assets/6fbf089b-14e7-4fef-b270-13a0a7f1dcee)
* `yearly_income` is slightly right-skewed.

![image](https://github.com/user-attachments/assets/d6d386a1-c5c1-4aff-a4dc-4aa3272be9ae)
* `total_debt` is right-skewed.

![image](https://github.com/user-attachments/assets/0c8e45dc-2c66-4825-960f-798a89e686df)
* There are negative values of `amount`.

## 3.4 Data quality assessment
**3.4.1 Completeness Check**
``` python
# rfm.df is the raw dataset
rfm.df.isna().sum()
```
* 7240 Missing values for `apartment`

``` python
# rfm.df is the raw dataset
(rfm.df == '').sum()
```
* No empty strings or placeholders.

**3.4.2 Consistency Check**
```python
## Get datatypes for each column
rfm.df.dtypes
```
* `per_captia_income`, `yearly_income`, `total_debt`, `amount` should be float instead of object
* `deposits`, `cards`, `accounts`, `loan` should be categorical instead of int.

**3.4.3 Accuracy Check**
```python
import seaborn as sns
sns.boxplot(x=rfm.df['current_age'])  # Boxplot for outliers
rfm.df[(rfm.df['current_age'] < 0) | (rfm.df['current_age'] > 100)]
```
![image](https://github.com/user-attachments/assets/c28e1940-eec8-400f-9783-4491cf1dae4a)

* `customer_id` = 103 has `current_age` 101 which is considered outlier.

**3.4.4 Validity Check**
```python
# Check if customer_id is unique
rfm.df['customer_id'].nunique() == len(rfm.df) # False
```
* There are duplicate `customer_id`, indicating that a customer have multiple transactions.

**3.4.5 Uniqueness Check**
```python
# Check if any duplicated rows
rfm.df.duplicated().sum() # 0
```
* There are no duplicated rows.

<br>

# 4. Data Understanding
**4.1 Data cleaning processes**
* `apartment` column is dropped due to large number of missing values.

**4.2 Feature engineering techniques**
* Some demographic columns such as `retirement_age`, `address` are dropped as RFM only focuses on spending behavior and not the background of the customers. Only `age`, `gender`, `yearly_income` remain.
* We renamed `current_age` as `age` to standardize with columns from other tables.
* `yearly_income` and `total_debt` are converted into float.

**4.3 SQL queries used for data transformation (with explanations)**
```python
import sqlalchemy
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from sqlalchemy import create_engine

engine = create_engine(SQLALCHEMY_DATABASE_URL)
query_string = '''SELECT u.*, t.amount, t.date
            FROM users u, transactions t
            WHERE u.customer_id = t.customer_id; '''
with engine.connect() as db:
    query_string = sqlalchemy.text(query_string)
    fetched = pd.DataFrame(db.execute(query_string).fetchall()) # results from query is inside fetched
    db.close()
```
`sqlalchemy` is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL. Firstly, we import relevant functions from `sqlalchemy`. Initialize a connection engine using the connection string defined by `SQLALCHEMY_DATABASE_URL`. This string specifies the database type. Following that, we selected all columns from `users` table, `amount` and `date` from `transactions` table and the results will be in `fetched`.

**4.4 Final dataset structure**
The first 5 rows of the `RFM` dataset:
|    |   customer_id |   age | gender   |   yearly_income |   total_debt |   deposits |   cards |   account |   loan | segment         |
|---:|--------------:|------:|:---------|----------------:|-------------:|-----------:|--------:|----------:|-------:|:----------------|
|  0 |          1781 |    76 | Male     |           21867 |        21103 |          0 |       1 |         1 |      0 | At Risk         |
|  1 |          1457 |    32 | Male     |           24668 |        22338 |          0 |       0 |         1 |      0 | Hibernating     |
|  2 |          0252 |    43 | Female   |           49577 |       142314 |          0 |       0 |         1 |      0 | Loyal Customers |
|  3 |          1329 |    50 | Male     |           46039 |        79738 |          0 |       0 |         1 |      0 | Hibernating     |
|  4 |          1234 |    52 | Male     |           37686 |        41173 |          0 |       0 |         1 |      0 | Loyal Customers |

The last 5 rows of the `RFM` dataset:
|      |   customer_id |   age | gender   |   yearly_income |   total_debt |   deposits |   cards |   account |   loan | segment       |
|-----:|--------------:|------:|:---------|----------------:|-------------:|-----------:|--------:|----------:|-------:|:--------------|
| 1561 |          1345 |    29 | Male     |           33933 |         5329 |          0 |       0 |         1 |      0 | Hibernating   |
| 1562 |          1682 |    37 | Male     |           66111 |        98102 |          0 |       0 |         1 |      0 | Hibernating   |
| 1563 |          0027 |    37 | Male     |           43638 |       104052 |          0 |       0 |         1 |      0 | New Customers |
| 1564 |          0454 |    31 | Male     |           32086 |        53595 |          0 |       0 |         1 |      0 | Hibernating   |
| 1565 |          1340 |    52 | Female   |           36472 |        80469 |          0 |       0 |         1 |      0 | Hibernating   |


<br>

# 5. Modeling

**5.1 Quantifying of Key metrics:**
* **Recency**:
    * We calculated the difference between the most recent transaction date and the last transaction date for each customer. 
    * The result is measured in days, which represents the number of days since the customer's last transaction.
    * This recency value is then converted into a recency score by categorizing it into five quantiles, with labels [5, 4, 3, 2, 1] (where a lower score represents longer time since last purchase).

* **Frequency**:
    * Calculated as the count of unique transaction dates (nunique) for each customer, representing how often a customer has made transactions.
    * The frequency values are also converted into a frequency score by ranking them into five quantiles and labeling them [1, 2, 3, 4, 5] (where a higher score represents higher transaction frequency).

* **Monetary**:
    * Calculated as the total transaction amount (sum) for each customer, representing the total amount spent.
    * These values are then categorized into a monetary score using five quantiles, labeled [1, 2, 3, 4, 5] (where a higher score means higher spending).

In short, our team chose to use quantiles in RFM segmentation. The main reason for choosing quantiles is because it allows for a standardized way to assign scores relative to other customers, making it easier to compare customers within each RFM category (recency, frequency, and monetary). This helps identify the top and bottom performers in each segment, regardless of absolute values, which might vary significantly across industries or customer bases. Furthermore, they are robust to skewness, as they split data into equal parts based on ranks rather than actual values, ensuring balanced segmentation.

<br>

# 6. Results 

After performing the RFM model on the data set, we discovered 4 distinct segments that could allow us to effectively distinguish the customers behavior. 

The followings are the customers profiling:

* **Loyal Customers** (High Frequency and Monetary Scores)
Profile: Behavior: These customers purchase frequently and spend significantly, but may not have made a very recent transaction.
Value: They are steady and reliable customers who can be nurtured into Best Customers with the right engagement.

* **At-Risk Customers** (High Frequency and Monetary, Low Recency)
Profile: These customers were previously highly engaged, but they haven’t transacted recently.
Value: They were once valuable but are now at risk of churning. They have to be re-engaged before they leave permanently.

* **New Customers** (High Recency, Low Frequency and Monetary)
Profile: These are recent customers who have made a small or one-time purchase.
Value: They are early in their journey and represent potential growth opportunities, but are still unproven.

* **Hibernating Customers** (Low Recency, Frequency, and Monetary Scores)
Profile: These customers have had minimal interaction with the bank. They are close to being considered lost. 
Value: Low current value, but it’s worth trying a reactivation strategy if banks can identify what went wrong.

<br>

# 7. Evaluation
## 7.1 Limitations of the current approach
* **Limited Behavioral Insights**:
The RFM model focuses only on past transactional behaviors (recency, frequency, and monetary value). It doesn’t account for other valuable customer behaviors, such as product preferences, browsing patterns, or service interactions, which could provide a more holistic view of customer interests.
* **Ignores Customer Lifetime and Potential Growth**:
RFM segmentation emphasizes historical purchase data, which can overlook new or low-value customers with high potential. For example, a customer may have low frequency but could represent high lifetime value if nurtured correctly, something the RFM model doesn’t capture.

## 7.2 Suggestions for model improvements

* Incorporate Additional Behavioral Metrics
    * **Beyond Transactions**: Include non-monetary behaviors, such as digital engagement (e.g., app logins, website visits), customer service interactions, or survey feedback. This can offer a more holistic view of customer engagement and identify valuable but less transactional customers.
    * **Product-Specific Metrics**: In a bank, different products (savings, credit cards, loans) have different engagement patterns. Adding product-specific metrics helps in tailoring marketing strategies according to a customer’s specific financial needs.

* Use Predictive Analytics to Anticipate Future Behavior
    * **Churn Prediction Models**: Implement predictive models to estimate the likelihood of customer churn based on various factors, such as inactivity or customer satisfaction. This helps prioritize “at-risk” customers more effectively than the RFM model alone.
    * **Propensity Modeling**: Build models to predict a customer’s likelihood of purchasing additional products (e.g., cross-sell or up-sell opportunities). This allows for targeting potential high-value customers that RFM may overlook.