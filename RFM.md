# 1. Purpose
The RFM (Recency, Frequency, Monetary) model is used in customer segmentation to analyze and categorize customers based on their purchasing behavior.

# 2. Justification of the choice of model

RFM model has been widely applied in many practical areas in a long history, particularly in direct marketing. RFM is very valuable in predicting response and can boost a company’s profits in a short term, and it is a long-familiar method to measure the strength of customer relationship as RFM can effectively identify valuable customers. (Hadi Roshan & Masoumeh Afsharinezhad, 2017) 

RFM analysis helps to identify which customers to invest in, which to nurture, and which are less critical to business results. Unlike demographic or psychographic segmentation, RFM analysis categorizes customers by purchase behavior, focusing on how they shop rather than who they are. This makes it a more actionable approach for sales-driven strategies.


# 2. Key Concepts and Terminology
1. Recency is a quantile from 1 to 5 that measures the difference between a customer's last transaction date and the current date.

* We calculated the difference between the most recent transaction date and the last transaction date for each customer.
* The result is measured in days, which represents the number of days since the customer's last transaction.
* This recency value is then converted into a recency score by categorizing it into five quantiles, with labels [5, 4, 3, 2, 1] (where a lower score represents longer time since last purchase).

2. Frequency is a quantile from 1 to 5 that measures how often a customer makes a transaction.
3. Monetary is a quantile from 1 to 5 that measures the amount of money involved in each transaction.



# 3. Data Preparation
○ Data sources and collection methods
○ Data dictionary
○ Initial data exploration findings
○ Data quality assessment

# 4. Data Understanding
○ Data cleaning processes
○ Feature engineering techniques
○ SQL queries used for data transformation (with explanations)
○ Final dataset structure

# 5. Modeling
○ Modeling techniques considered
○ Model selection criteria
○ Detailed description of the chosen model(s)
○ Model performance metrics and interpretation

# 6. Evaluation
○ Evaluation of model performance against business objectives
○ Limitations of the current approach
○ Suggestions for model improvements