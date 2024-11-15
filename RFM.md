# 1. Purpose
The RFM (Recency, Frequency, Monetary) model is used in customer segmentation to analyze and categorize customers based on their purchasing behavior.

# 2. Justification of the choice of model

RFM model has been widely applied in many practical areas in a long history, particularly in direct marketing. RFM is very valuable in predicting response and can boost a company’s profits in a short term, and it is a long-familiar method to measure the strength of customer relationship as RFM can effectively identify valuable customers (Hadi Roshan & Masoumeh Afsharinezhad, 2017). 

RFM analysis helps to identify which customers to invest in, which to nurture, and which are less critical to business results. Unlike demographic or psychographic segmentation, RFM analysis categorizes customers by purchase behavior, focusing on how they shop rather than who they are. This makes it a more actionable approach for sales-driven strategies (Pushpa Makhija, 2024).


# 2. Key Components

Each of its components reflects a key aspect of customer behavior:

* Recency: How recently a customer has made a purchase. Indicates engagement and potential interest. Customers who have purchased recently are more likely to respond to marketing efforts and promotions.
* Frequency: How often a customer makes a purchase. Measures loyalty and ongoing engagement. Frequent buyers have greater attachment to the business and can be targeted with loyalty programs or special offers.
* Monetary Value: How much a customer spends. Reflects customer value and profitability. High spenders are valuable for driving revenue and can be rewarded with exclusive perks.



# 3. Data Preparation
3.1 Data sources and collection methods
* We used users and transactions table from the main data sources.
* These data are collected from [UCI Bank Marketing Dataset](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset).

3.2 Data dictionary
* 

3.3 Initial data exploration findings
* 

3.4 Data quality assessment
3.4.1 Completeness Check
``` python
# rfm.df is the raw dataset
rfm.df.isna().sum()
```
|                   |    0 |
|:------------------|-----:|
| customer_id       |    0 |
| person            |    0 |
| current_age       |    0 |
| retirement_age    |    0 |
| gender            |    0 |
| address           |    0 |
| apartment         | 7240 |
| city              |    0 |
| state             |    0 |
| zipcode           |    0 |
| latitude          |    0 |
| longitude         |    0 |
| per_capita_income |    0 |
| yearly_income     |    0 |
| total_debt        |    0 |
| fico_score        |    0 |
| num_credit_cards  |    0 |
| deposits          |    0 |
| cards             |    0 |
| account           |    0 |
| loan              |    0 |
| amount            |    0 |
| date              |    0 |
``` python
# rfm.df is the raw dataset
(rfm.df == '').sum()
```
|                   |   0 |
|:------------------|----:|
| customer_id       |   0 |
| person            |   0 |
| current_age       |   0 |
| retirement_age    |   0 |
| gender            |   0 |
| address           |   0 |
| apartment         |   0 |
| city              |   0 |
| state             |   0 |
| zipcode           |   0 |
| latitude          |   0 |
| longitude         |   0 |
| per_capita_income |   0 |
| yearly_income     |   0 |
| total_debt        |   0 |
| fico_score        |   0 |
| num_credit_cards  |   0 |
| deposits          |   0 |
| cards             |   0 |
| account           |   0 |
| loan              |   0 |
| amount            |   0 |
| date              |   0 |

* 7240 Missing values for `apartment`
* No empty strings or placeholders.

3.4.2 Consistency Check

3.4.3 Accuracy Check

3.4.4 Validity Check

3.4.5 Uniqueness Check

3.4.6 Timeliness Check


3.4.2 

# 4. Data Understanding
4.1 Data cleaning processes
* `apartment` column is dropped due to large number of missing values.

4.2 Feature engineering techniques
* Some demographic columns such as `retirement_age`, `address` are dropped as RFM only focuses on spending behavior and not the background of the customers. Only `age`, `gender`, `yearly_income` remain.
* We renamed `current_age` as `age` to standardize with columns from other tables.
* `yearly_income` and `total_debt` are converted into float.

4.3 SQL queries used for data transformation (with explanations)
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
    fetched = pd.DataFrame(db.execute(query_string).fetchall())
    db.close()
```
sqlalchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL. Firstly, we import relevant functions from sqlalchemy. Initialize a connection engine using the connection string defined by SQLALCHEMY_DATABASE_URL. This string specifies the database type. Following that, we selected all columns from `users` table, `amount` and `date` from `transactions` table.

4.4 Final dataset structure
The first 5 rows of the RFM dataset:
|    |   customer_id |   age | gender   |   yearly_income |   total_debt |   deposits |   cards |   account |   loan | segment         |
|---:|--------------:|------:|:---------|----------------:|-------------:|-----------:|--------:|----------:|-------:|:----------------|
|  0 |          1781 |    76 | Male     |           21867 |        21103 |          0 |       1 |         1 |      0 | At Risk         |
|  1 |          1457 |    32 | Male     |           24668 |        22338 |          0 |       0 |         1 |      0 | Hibernating     |
|  2 |          0252 |    43 | Female   |           49577 |       142314 |          0 |       0 |         1 |      0 | Loyal Customers |
|  3 |          1329 |    50 | Male     |           46039 |        79738 |          0 |       0 |         1 |      0 | Hibernating     |
|  4 |          1234 |    52 | Male     |           37686 |        41173 |          0 |       0 |         1 |      0 | Loyal Customers |

The last 5 rows of the RFM dataset:
|      |   customer_id |   age | gender   |   yearly_income |   total_debt |   deposits |   cards |   account |   loan | segment       |
|-----:|--------------:|------:|:---------|----------------:|-------------:|-----------:|--------:|----------:|-------:|:--------------|
| 1561 |          1345 |    29 | Male     |           33933 |         5329 |          0 |       0 |         1 |      0 | Hibernating   |
| 1562 |          1682 |    37 | Male     |           66111 |        98102 |          0 |       0 |         1 |      0 | Hibernating   |
| 1563 |          0027 |    37 | Male     |           43638 |       104052 |          0 |       0 |         1 |      0 | New Customers |
| 1564 |          0454 |    31 | Male     |           32086 |        53595 |          0 |       0 |         1 |      0 | Hibernating   |
| 1565 |          1340 |    52 | Female   |           36472 |        80469 |          0 |       0 |         1 |      0 | Hibernating   |



# 5. Modeling
5.1 Quantifying of Key metrics:
* Recency:
    * We calculated the difference between the most recent transaction date and the last transaction date for each customer. 
    * The result is measured in days, which represents the number of days since the customer's last transaction.
    * This recency value is then converted into a recency score by categorizing it into five quantiles, with labels [5, 4, 3, 2, 1] (where a lower score represents longer time since last purchase).

* Frequency:
    * Calculated as the count of unique transaction dates (nunique) for each customer, representing how often a customer has made transactions.
    * The frequency values are also converted into a frequency score by ranking them into five quantiles and labeling them [1, 2, 3, 4, 5] (where a higher score represents higher transaction frequency).

* Monetary:
    * Calculated as the total transaction amount (sum) for each customer, representing the total amount spent.
    * These values are then categorized into a monetary score using five quantiles, labeled [1, 2, 3, 4, 5] (where a higher score means higher spending).

In short, our team chose to use quantiles in RFM segmentation. The main reason for choosing quantiles is because it allows for a standardized way to assign scores relative to other customers, making it easier to compare customers within each RFM category (recency, frequency, and monetary). This helps identify the top and bottom performers in each segment, regardless of absolute values, which might vary significantly across industries or customer bases. Furthermore, they are robust to skewness, as they split data into equal parts based on ranks rather than actual values, ensuring balanced segmentation.

# 7. Results 

After performing the RFM model on the data set, we discovered 4 distinct segments that could allow us to effectively distinguish the customers behavior. 

The followings are the customers profiling:

* Loyal Customers (High Frequency and Monetary Scores)
Profile: Behavior: These customers purchase frequently and spend significantly, but may not have made a very recent transaction.
Value: They are steady and reliable customers who can be nurtured into Best Customers with the right engagement.

* At-Risk Customers (High Frequency and Monetary, Low Recency)
Profile: These customers were previously highly engaged, but they haven’t transacted recently.
Value: They were once valuable but are now at risk of churning. They have to be re-engaged before they leave permanently.

* New Customers (High Recency, Low Frequency and Monetary)
Profile: These are recent customers who have made a small or one-time purchase.
Value: They are early in their journey and represent potential growth opportunities, but are still unproven.

* Hibernating Customers (Low Recency, Frequency, and Monetary Scores)
Profile: These customers have had minimal interaction with the bank. They are close to being considered lost. 
Value: Low current value, but it’s worth trying a reactivation strategy if banks can identify what went wrong.




# 8. Evaluation
○ Limitations of the current approach
* Limited Behavioral Insights
The RFM model focuses only on past transactional behaviors (recency, frequency, and monetary value). It doesn’t account for other valuable customer behaviors, such as product preferences, browsing patterns, or service interactions, which could provide a more holistic view of customer interests.
* Ignores Customer Lifetime and Potential Growth
RFM segmentation emphasizes historical purchase data, which can overlook new or low-value customers with high potential. For example, a customer may have low frequency but could represent high lifetime value if nurtured correctly, something the RFM model doesn’t capture.

○ Suggestions for model improvements

* Incorporate Additional Behavioral Metrics
    * Beyond Transactions: Include non-monetary behaviors, such as digital engagement (e.g., app logins, website visits), customer service interactions, or survey feedback. This can offer a more holistic view of customer engagement and identify valuable but less transactional customers.
    * Product-Specific Metrics: In a bank, different products (savings, credit cards, loans) have different engagement patterns. Adding product-specific metrics helps in tailoring marketing strategies according to a customer’s specific financial needs.

* Use Predictive Analytics to Anticipate Future Behavior
    * Churn Prediction Models: Implement predictive models to estimate the likelihood of customer churn based on various factors, such as inactivity or customer satisfaction. This helps prioritize “at-risk” customers more effectively than the RFM model alone.
    * Propensity Modeling: Build models to predict a customer’s likelihood of purchasing additional products (e.g., cross-sell or up-sell opportunities). This allows for targeting potential high-value customers that RFM may overlook.
