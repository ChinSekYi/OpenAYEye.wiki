## Table of Contents

1. [Purpose](#1-purpose)
2. [Key Concepts and Terminology](#2-Key-Concepts-and-Terminology)
3. [Data Understanding](#3-data-understanding)
4. [Data Preparation](#4-data-preparation)
   - [4.1 Data Cleaning for Dataset 1](#41-data-cleaning-for-dataset-1)
   - [4.3 Join Dataset 1 & Dataset 2](#43-join-dataset-1--dataset-2)
   - [4.4 EDA](#44-eda)
5. [Modelling](#5-modelling)
   - [5.1 Model Overview](#51-model-overview)
   - [5.2 Justification for Model Structure and Benefits to Businesses](#52-justification-for-model-structure-and-benefits-to-businesses)
   - [5.3 Business Benefits and Ease for Stakeholders](#53-business-benefits-and-ease-for-stakeholders)
   - [5.4 Rationale for Using Random Forest Regressor for ROI Model](#54-rationale-for-using-random-forest-regressor-for-roi-model)
   - [5.5 Evaluation Metrics](#55-evaluation-metrics)
   - [5.6 Model with Improved Relational Data](#56-model-with-improved-relational-data)
6. [Evaluation](#6-evaluation)
   - [6.1 Results Summary](#61-results-summary)
   - [6.2 Observations](#62-observations)
   - [6.3 Key Takeaways](#63-key-takeaways)
   - [6.4 Conclusion](#64-conclusion)

<br>

# 1. Purpose
When it comes to advertising multiple products to customers a significant problem arises. Which product should we prioritise showing to customers? Given the frequency of advertisements in our daily lives the atention span we can afford to these advertisements is fleeting at best. A poor choice of product to show our customers can lead to disastrous consequences. Not only is this a waste of advertising funds, the customer can also be annoyed by the irrelevant advertisements and take action to avoid them, either by ignoring them or blocking off our marketing channel if possible, such as muting our email advertisements. Even if a customer is potentially interested in multiple products, we should prioritise the product they want the most to maximise the likelyhood that they would do business with us, and possibly stay as a recurring customer.

Fortunately, banks have access to a large amount of data from their customers which if utilised properly, can be a powerful asset to make data driven decisions and signifcantly boost the success rate of marketing campaigns. However another problem appears: the potential of data is difficult to harness due to its cryptic and indirect nature. It is difficult to understand how seemingly irrelevant pieces of information can suggest that a customer is more receptive to a particular product.

In this part of the project we will address the question of "Which product should we prioritise showing to customers" by creating a recommendation system that is driven by data. To do this we will go through how bank data can be cleaned, processed and finally utilised to develop an intepretable machine learning model that can make the data driven recommendations.

# 2. Key Concepts and Terminology
The dataset is acquired from Santander Bank, originally founded in Spain as Banco Santander, is a major global financial institution headquartered in Madrid, Spain. It operates in numerous countries across Europe, North and South America, and parts of Asia, and is known for a broad range of banking services. 

While the dataset does not contain information on any real customer due to privacy concerns, the data is still representative of typical customers. It contains information of the (hypothetical) customer such as their age, household gross income, martital status and so on. This data once prepared will provide the crucial clues of the customer's financial and social situation needed in order to develop a machine learning model that can make accurate predictions of what products we should recommend to customers.

The dataset is in spanish and hence will need to be translated to english for intepretability.

# 3. Data Preparation 
Santender bank offers many products, 24 products. We decided to simplify the problem by focusing on only 4 products in order to make the explanations and diagrams that will be used later easy to digest. As we will show in the notebook, the steps we have taken can be done for as many products as needed.

The first step to preparing the data for machine learning (ML) use is data cleaning. This involves:
1. Renaming the columns of the data to english for readability
2. Reducing the number of products from 24 to 4 by grouping them into 4 broadly defined products
3. Handling missing values
4. Combining columns to get more useful columns

# 4. Data Understanding
Now that our data has been cleaned, we can begin visualising and gathering insights from the data. We can also narrow down which data columns are useful should be kept for machine learning and which are redundant should be discarded. 

This involves a few parts:
1. Correlation matrix to find redundant data columns
2. Counting the number of unique classes in each categorical data column, which is important as we will need to convert these columns into numerical columns
3. Plotting a graphs of a few columns to gather insight

# 5. Modeling
Given that the task is to find out which product we should prioritise showing to customers we decided to treat it as a classification problem, where we need to predict the likelihood of a customer wanting each product (hereby referred to as the desirability of the product). The approach we will take is if a customer does not have a product but the model believes a product is highly desireable to an inidividual, we will market that product to the customer. Hence after using machine learning to find out the desirability of all products, we will rank the products according to their desirability and prioritise the most desire product, if the customer does not have this product yet. The rationale behind this is that if a customer already has a product it would be a waste of resources to market the same exact product to the customer again.     
This method is also referred to as a pointwise learning to rank approach, and it excels as it is simple, flexible, and efficient for use in large datasets, like the ones that we will work with in a bank.  

Given that we can leverage bank data and the dataset we are working with has clear labels (after translation), it would be best to use supervised learning. 
The list of models we considered that are supervised learning and handle classification tasks include the following models:  

- Logistic Regression: Predicts the likelihood of something happening  
- Decision Tree: Makes decisions based on a series of questions (like a flowchart)  
- Random Forest: Combines many decision trees for more accurate predictions  
- Support Vector Machines: Finds the best way to divide data into groups  
- Neural Network: Learns patterns like the human brain  
- Gradient Boosting: Improves predictions by learning from mistakes.  


# 6. Evaluation
## 6) Evaluation of model performance against business objectives
WIP points:  
(1) By choosing the right thresholds, we can get good key performance metrics without sacrificing general performance.   
(2) logistic regression shows general success, better than random guessing  

This section includes:
1. The choice of performance metrics to fit business objectives
2. Summary report of model performance and results evaluation


**(1) The right choice of performance metrics to fit business objectives:**  
As we have observed from the data, the products 'fixed_deposits', 'loan', 'credit_card_debit_card' are rarely purchased by customers (hereby referred to as subscription rate, and this case these 3 products have a low subscription rate), while the subscription rate for account is high. 

For a high subscription rate, most customers already have the product and we would not want to waste funds advertising to these customers. In addition for the customers who do not yet have this product, they are very likely to have heard of the product through word of mouth from the rest of the people already have the product. Hence in this situation we are interested in avoiding uneccessary marketing of the product to those who do not want it. Unecessary advertisements may annoy the customer (an issue outlined in the problem statment). Hence we are use specificity when dealing with the logistic regression model for account, which is the True Negative Rate (TNR) which is calculated by: True Negative (TN), False Positive (FP)
TNR = TN / (TN + FP)  
This metric rewards correct guesses for customers who do not want the product (True negatives) while punishing the model for wrongly assuming customers want the product when they do not (False Positives)  

For the products with a low subscription rate: ‘fixed_deposits’, ‘loan’, and ‘credit_card_debit_card’, we are interested in maximizing the True Positive Rate (TPR), also known as Recall. This is calculated by: True Positive (TP), False Negative (FN)  
TPR = TP / (TP + FN)   
This metric captures the proportion of actual subscribers that the model correctly identifies as wanting the product. Since only a small fraction of customers are likely to want these products, our primary objective is to accurately identify these few interested customers to ensure we can target them effectively. Missing these interested customers would mean lost revenue opportunities for the bank. In this situation, we want to reward the model for correctly identifying interested customers (True Positives), while penalizing it for failing to recognize customers who would subscribe to the product (False Negatives).  

It is important to note that while focusing on metrics like TNR for high subscription products and TPR (or recall) for low subscription products, it's important to also report accuracy alongside those metrics. Accuracy provides a general view of the model's overall performance, reflecting its ability to make correct predictions across both positive and negative classes. For high subscription rate products, accuracy ensures that TNR improvements do not come at the expense of general performance. For low subscription rate products, accuracy helps avoid overfitting to recall by balancing the correct classification of both interested and uninterested customers.