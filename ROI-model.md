## Table of Contents

1. [Purpose](#1-purpose)
2. [Data Understanding](#3-data-understanding)
3. [Data Preparation](#4-data-preparation)
   - [4.1 Data Cleaning for Dataset 1](#41-data-cleaning-for-dataset-1)
   - [4.3 Join Dataset 1 & Dataset 2](#43-join-dataset-1--dataset-2)
   - [4.4 EDA](#44-eda)
     - [4.4.1 Campaign Spending vs Revenue](#441-campaign-spending-vs-revenue)
     - [4.4.2 Campaign Performance: Clicks, Leads, Orders](#442-campaign-performance-clicks-leads-orders)
     - [4.4.3 Revenue by Category](#443-revenue-by-category)
     - [4.4.4 Revenue vs Leads](#444-revenue-vs-leads)
4. [Modelling](#5-modelling)
   - [5.1 Model Overview](#51-model-overview)
   - [5.2 Justification for Model Structure and Benefits to Businesses](#52-justification-for-model-structure-and-benefits-to-businesses)
     - [5.2.1 Multi-Output Prediction for Comprehensive KPI Estimation](#521-multi-output-prediction-for-comprehensive-kpi-estimation)
     - [5.2.2 Data-Driven Budget Optimization](#522-data-driven-budget-optimization)
     - [5.2.3 Channel-Specific Insights Leveraging Group A’s Customer Segmentation](#523-channel-specific-insights-leveraging-group-a’s-customer-segmentation)
   - [5.3 Business Benefits and Ease for Stakeholders](#53-business-benefits-and-ease-for-stakeholders)
   - [5.4 Rationale for Using Random Forest Regressor for ROI Model](#54-rationale-for-using-random-forest-regressor-for-roi-model)
     - [5.4.1 Handling Both Categorical and Numerical Inputs](#541-handling-both-categorical-and-numerical-inputs)
     - [5.4.2 Ability to Handle Non-Linear Relationships](#542-ability-to-handle-non-linear-relationships)
     - [5.4.3 Multi-Output Regression Capability](#543-multi-output-regression-capability)
     - [5.4.4 Robustness and Interpretability](#544-robustness-and-interpretability)
   - [5.5 Evaluation Metrics](#55-evaluation-metrics)
   - [5.6 Model with Improved Relational Data](#56-model-with-improved-relational-data)
     - [5.6.1 Introducing Regressor Chain](#561-introducing-regressor-chain)
     - [5.6.2 Advantages of Using Regressor Chain](#562-advantages-of-using-regressor-chain)
     - [5.6.3 Implementation of the Regressor Chain](#563-implementation-of-the-regressor-chain)
     - [5.6.4 Evaluation Metrics](#564-evaluation-metrics)
5. [Evaluation](#6-evaluation)
   - [6.1 Results Summary](#61-results-summary)
   - [6.2 Observations](#62-observations)
   - [6.3 Key Takeaways](#63-key-takeaways)
   - [6.4 Conclusion](#64-conclusion)
   - [6.5 Profit Calculation Based on Predicted Orders](#65-profit-calculation-based-on-predicted-orders)

<br>

# 1. Purpose
Banks struggle to quantify the effectiveness of their marketing efforts, often resulting in suboptimal resource allocation and low returns on investment (ROI). The lack of a robust ROI measurement model makes it difficult to assess the financial impact of marketing campaigns and identify which strategies drive meaningful engagement and conversions. Without a reliable model to measure the financial impact of campaigns, it becomes difficult to evaluate which strategies drive meaningful engagement and conversions.
This project aims to develop a machine learning-based ROI model that accurately measures the financial return of personalised marketing campaigns. By leveraging customer data and analysing factors such as campaign costs, engagement metrics, and conversion rates, the ROI model will provide a data-driven output by predicting the key performance indicators (KPIs) to maximise marketing efficiency. This model will help banks optimise resource allocation, prioritise high-impact campaigns, and ultimately improve the profitability of their marketing strategies.

The core question is: **How can we build a reliable model to measure and maximise the ROI of personalised marketing efforts in the banking sector?**

<br>

# 2. Key Concepts and Terminology

To understand the ROI model we have created, here are some recurring concepts and terms used throughout the project:

| **Term**                        | **Definition**                                                                                                                                       |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Return on Investment (ROI)**   | Measures the financial gain or loss relative to marketing expenditures, providing insight into the profitability of marketing efforts.           |
| **Marketing Campaign**           | A series of coordinated activities and strategies designed to promote a product, service, or brand to a targeted audience. Campaigns are typically launched to achieve specific business goals, such as raising brand awareness, increasing customer engagement, or driving sales. Each campaign uses a mix of marketing channels, like social media, email, and search engine advertising, with tailored messaging that resonates with the intended audience. |
| **Key Performance Indicators (KPIs)** | Measurable values that help assess the success and effectiveness of marketing campaigns. They provide insight into how well campaigns are performing relative to specific goals, such as cost efficiency, customer engagement, and conversion rates. |
| **Conversion Rate**              | The percentage of engaged customers who transition to leads or complete actions (e.g., making purchases). High conversion rates indicate effective campaigns. |
| **Cost**                         | Refers to the total amount spent on a marketing campaign. This includes expenses for creating, distributing, and promoting content across various channels. Cost is a crucial KPI as it impacts the overall ROI. |
| **Leads**                        | Potential customers who have shown interest in the bank’s products or services. A lead is often generated when a user interacts with the campaign by providing contact information, signing up for a newsletter, or requesting more information. Leads are critical for sales funnel progression, as they represent the initial stage of converting prospects into paying customers. |
| **Orders**                       | Represent completed sales or successful conversions where a lead becomes a paying customer. In a banking context, an "order" might be defined as the successful sale of a financial product (e.g., a loan, credit card, or investment service).       |
| **Category**                     | The type or channel of the marketing campaign, such as social media, search engine ads, influencer partnerships, or media placements. Each category represents a different approach to reaching customers, and understanding performance by category can reveal which channels are most effective for specific audiences. |
| **Clicks**                       | Measure the number of times users click on the campaign content (e.g., a digital ad, email link, or social media post). This metric is a direct indicator of customer interest, as each click reflects an instance of engagement with the campaign message.         |

<br>

# 3. Data Understanding

Our group selected two Kaggle datasets to analyze and understand the impact of marketing campaigns on customer engagement and spending efficiency:

- **[Analyze the Marketing Spending](https://www.kaggle.com/datasets/sinderpreet/analyze-the-marketing-spending)**:  
  This dataset provides insights into resource allocation across various marketing campaigns. It allows us to examine how spending is distributed among different channels and measure its effectiveness in reaching and engaging customers.

- **[Online Advertising Digital Marketing Data](https://www.kaggle.com/datasets/naniruddhan/online-advertising-digital-marketing-data)**:  
  This dataset contains detailed information on digital advertising efforts, such as customer clicks, leads, and conversions. It helps us understand the specific outcomes of advertising campaigns across digital platforms, highlighting customer interactions and responses.

Both datasets were selected because they collectively provide a comprehensive view of marketing performance, focusing on key performance indicators (KPIs) that are crucial for business-level campaign analysis.

- **Dataset 1** offers a smaller number of campaigns but includes detailed KPIs like **leads**, which is critical for tracking customer engagement and conversion at a granular level. This data is invaluable for understanding how different stages in the customer journey (from clicks to leads to orders) contribute to campaign effectiveness.

- **Dataset 2** provides a larger volume of campaigns, giving us a broader scope of data to analyze, even though it lacks the 'leads' column. This dataset captures other essential engagement metrics, expanding our understanding of campaign reach and initial engagement (e.g., impressions, clicks).

Together, these datasets enrich the model by covering both detailed conversion KPIs and a wide array of campaign instances. Unlike other available datasets that focus on individual-level data, these datasets are uniquely suited to business-focused marketing analytics. They directly align with the objectives of our ROI model, enabling it to predict KPIs across various campaigns and marketing channels, supporting banks in making data-driven, campaign-specific decisions.

<br>

# 4. Data Preparation

## 4.1 Data Cleaning for Dataset 1

### Checking for Missing Values and Data Types:
We start by examining the dataset's structure and data types using `df1.info()`. This provides a preliminary overview of any columns with missing values or incorrect data types that might require adjustments.

### Removing Duplicates:
Duplicate rows can lead to biased analysis, so we remove them using `df1.drop_duplicates(inplace=True)` to ensure data quality and accuracy in subsequent calculations.

### Handling Missing Values:
After identifying columns with missing values via `df1.isnull().sum()`, we remove rows with missing data using `df1.dropna()` to maintain a complete dataset for reliable analysis. This step ensures that any blank fields won’t introduce inaccuracies in the model.

### Calculating Click-to-Revenue Conversion Rate:
We calculate a new metric, `click_to_revenue_ratio`, by dividing revenue by clicks. This metric provides insight into the efficiency of ad clicks in generating revenue, helping us assess campaign performance.

### Removing Irrelevant Columns:
To focus on relevant features, we drop columns that are not useful for modeling, such as `id`, `c_date`, `campaign_name`, and `campaign_id`, storing the cleaned dataset in `df1_cleaned`.

### Renaming Columns:
For clarity and consistency, we rename the `mark_spent` column to `cost`. This aligns with our project's terminology, as `cost` directly represents the financial input for each campaign.

### Verifying the Cleaned Data:
Finally, we check the first few rows of the cleaned dataset using `df1_cleaned.head()` to confirm the successful execution of each cleaning step and ensure the dataset is ready for further analysis. This cleaning process prepares the data for accurate modeling and analysis by eliminating redundancies and focusing on key features.

---

## 4.2 Data Cleaning for Dataset 2

### Identifying Missing Values:
To address potential data quality issues, we start by identifying columns with missing values using `df2.isnull().sum()`. This helps us pinpoint which features may need handling or removal.

### Removing Empty Columns:
Columns containing only NaN values do not contribute to analysis, so we drop them with `df2.dropna(axis=1, how='all')`. This action, stored in `df2_cleaned`, ensures that our dataset remains compact and relevant.

### Setting Up Synthetic Leads Data:
Since we may lack a specific leads column, we create a synthetic one. We define a base conversion rate of 2.5% (`base_conversion_rate = 0.025`) as a starting point for how many clicks lead to actual conversions. Adding random noise (`conversion_adjustment = np.random.uniform(0.9, 1.1, len(df2))`) simulates real-world campaign performance variance. Multiplying clicks by this conversion rate and noise yields an estimated leads value. Leads are estimated at 2.5% of clicks in the second dataset, based on industry rates of 1-4% ([source: Vici Media](https://vicimediainc.com/how-many-leads-will-i-get-from-my-digital-ad-campaign/)). This midpoint selection aims to keep the data realistic and unbiased.

### Dropping Unnecessary Columns:
Columns that are not essential for analysis, such as `month`, `day`, `campaign_number`, `user_engagement`, and `banner`, are removed to keep our dataset streamlined and focused.

### Renaming Columns for Consistency:
To align our dataset with project terminology, we rename:
- `placement` to `category`
- `displays` to `impressions`
- `post_click_conversions` to `orders`
- `post_click_sales_amount` to `revenue`

### Reformatting Category Values for Cohesion:
To standardize values within the category column, we make the following replacements:

Next, we map specific codes to match our categories:
- `'mno'` to `'social'`
- `'def'` to `'search'`
- `'ghi'` to `'influencer'`
- `'jkl'` to `'media'`

To ensure consistency and interpretability, we standardized the category column by mapping Dataset 2’s anonymized codes to realistic marketing categories commonly used in the industry and aligning them with Dataset 1. Dataset 2's original codes ('abc,' 'mno,' 'def,' 'ghi,' and 'jkl') were anonymized for privacy, so we replaced them with standard categories—`social`, `search`, `influencer`, and `media`.

The mapping was informed by revenue patterns as well. For example, campaigns associated with higher revenue were mapped to influencer (code `'ghi'`), as influencer campaigns generally generate higher revenue. This approach enhances the dataset’s relevance and comparability, enabling cohesive analysis across standardized channels and supporting a unified ROI model.

### Creating Click-to-Revenue Ratio Metric:
A `click_to_revenue_ratio` metric is introduced by dividing revenue by clicks for each row. This metric, calculated using `apply` with a lambda function, provides insight into revenue generation per click, aiding in ROI analysis. We handle potential division by zero by returning 0 where clicks equals 0.

### Final Verification of Data Transformation:
We display the first few rows and key columns (e.g., revenue, clicks, and `click_to_revenue_ratio`) to confirm the transformations' success and check for any irregularities in the processed dataset.

This structured preparation stage ensures our dataset is clean, relevant, and aligned with our project objectives, setting a solid foundation for further analysis and modelling.

## 4.3 Join Dataset 1 & Dataset 2

To create a robust and diverse dataset for modelling, we combine Dataset 1 and Dataset 2. Each dataset offers unique and complementary features that enhance our understanding of marketing performance and ROI. By merging these datasets, we create a more comprehensive data foundation that covers a wider range of marketing attributes and customer interactions.

### Purpose of Combining Datasets:
- **Dataset 1** focuses on marketing spending and conversions, providing insights into how different spending levels affect conversion metrics like clicks and revenue.
- **Dataset 2** includes various digital marketing metrics, such as impressions, clicks, orders, and specific ad placements or category types (e.g., social, influencer, etc.). This dataset also introduces additional details on user engagement with digital ads.

By combining these datasets, we aim to create a more versatile model that can capture both the financial aspects of marketing spend and the direct customer engagement metrics, such as clicks-to-leads and leads-to-orders.

### Matching Keys for Merging:
To join the datasets, we identify common columns or attributes that can serve as joining keys. In this case, shared identifiers such as `category` (which denotes marketing channels or ad placement types) allow for a logical join that enriches the context around each data point. Matching these on a common timeframe (e.g., `month`, if available) or `campaign` can further enhance relevance.

### Final Verification of Combined Dataset:
After merging, we review the combined dataset to ensure that data alignment is accurate. A quick check for duplicates and missing values confirms that the data is ready for modelling. By merging datasets, we can leverage a richer array of features, providing a broader, data-driven foundation for predictive modelling of customer engagement and ROI in marketing campaigns.

This merged dataset gives our model more predictive power and diversity by including both spending and engagement perspectives, enhancing our ability to analyse and forecast marketing effectiveness across multiple metrics.

## 4.4 EDA

The EDA provides insights into how various marketing metrics interact and contribute to campaign performance, enabling us to understand the patterns and distributions of key variables in the dataset. This helps identify relationships, outliers, and trends that are valuable for further modelling.

### 4.4.1 Campaign Spending vs Revenue

We begin by visualising the relationship between marketing spend (`cost`) and revenue generated (`revenue`). This helps us understand how spending across different campaign categories impacts revenue.

<img width="628" alt="Screenshot 2024-11-09 at 2 27 00 PM" src="https://github.com/user-attachments/assets/8fc839a5-0766-460d-9136-82012680d4a9">

The data reveals a clear upward trend in `Marketing Spend` relative to `Revenue`. This indicates a linear relationship between `Marketing Spend` and the `Revenue` generated by each marketing campaign.

A linear relationship suggests that businesses could potentially scale their marketing efforts to achieve proportional increases in revenue. This scalability provides a framework for growth strategies, allowing organisations to predict revenue increases based on planned marketing expenditures.

### 4.4.2 Campaign Performance: Clicks, Leads, Orders

Analyzing the relationships between clicks, leads, and orders provides insights into the progression of customer engagement through the marketing funnel.

<img width="608" alt="Screenshot 2024-11-09 at 2 28 30 PM" src="https://github.com/user-attachments/assets/75dab999-38b2-4e45-b7bf-3c5a15218dfb">

Relationship between `clicks`, `leads` and `orders`:

**Clicks and Leads**: There is a clear positive correlation between clicks and leads. As the number of clicks increases, the number of leads tends to increase as well. This trend suggests that higher user engagement (in the form of clicks) may result in more leads.

**Clicks and Orders**: There is also a positive correlation between clicks and orders, though the relationship appears less linear than between clicks and leads. Most orders seem to cluster at lower click counts, with some higher click counts resulting in a small number of orders. This suggests that while clicks can drive orders, the relationship is not as strong or direct, possibly indicating other factors (like lead quality) play a role.

**Leads and Orders**: There is a positive relationship between leads and orders, indicating that more leads tend to yield more orders. However, like with clicks and orders, there is some scatter, suggesting variability in lead conversion rates across campaigns.

**Skewed Distributions**: Each variable (clicks, leads, orders) seems to be right-skewed, with most campaigns generating relatively low counts and a few campaigns resulting in high values. This could indicate that a small number of campaigns drive most of the engagement and conversions.

### 4.4.3 Revenue by Category

Next, we examine the distribution of revenue across each campaign category. This helps to understand which types of campaigns are generating higher revenue on average.

<img width="621" alt="Screenshot 2024-11-09 at 2 30 03 PM" src="https://github.com/user-attachments/assets/ae5786cc-2c88-497e-b664-3ee552a797ea">

This box plot visualizes the distribution of revenue across four different types of campaign categories: `social`, `search`, `influencer`, and `media`. The plot provides insights into the variability and outliers in revenue generated by each category.

**Key Observations**

1. **Consistent Low Revenue Across Categories**:  
   * For all categories, most of the campaigns generate relatively low revenue. This is indicated by the dense clustering of data points near the bottom of each box plot.  
   * The boxes themselves are relatively small, which suggests that a large proportion of campaigns within each category generate similar, low levels of revenue.  
2. **Presence of Outliers**:  
   * Each campaign category has significant outliers, representing campaigns that generated unusually high revenue compared to the majority.  
   * Notably, **influencer** campaigns have a particularly high outlier, exceeding 2 million in revenue, which is much higher than outliers in other categories.  
3. **Influencer Campaigns Have the Highest Outlier**:  
   * While all categories have some high-revenue campaigns, the **influencer** category stands out with the highest revenue outlier. This suggests that influencer campaigns, although not consistently generating high revenue, have the potential to produce exceptionally successful outcomes.  
4. **Revenue Range Similarity Across Categories**:  
   * Despite the presence of high outliers, the core revenue range (where most campaigns fall) appears to be quite similar across all categories, with limited differences in the interquartile ranges (IQR). This implies that on average, the revenue potential for each category may not be drastically different, although specific campaigns (outliers) can achieve outstanding results.

**Implications**

* The distribution indicates that while most campaigns produce modest revenue, specific high-performing campaigns, particularly in the influencer category, can drive significant revenue.  
* This could suggest that while influencer campaigns are more variable and may involve higher risk, they also offer a greater chance of high returns.

This revenue distribution analysis provides insights into the relative performance and variability of revenue across different campaign categories. **Influencer campaigns** show the highest potential for exceptional revenue, though this comes with variability. Overall, the findings could help guide decisions on where to focus marketing efforts to maximize revenue potential.

### 4.4.4 Revenue vs Leads

Next, we explore the relationship between `Leads` generated and the resulting `Revenue` by their respective `Category`. This analysis helps us understand how effectively leads are converting into revenue across different categories of marketing campaigns.

<img width="614" alt="Screenshot 2024-11-09 at 2 31 04 PM" src="https://github.com/user-attachments/assets/b77d4eae-3ddb-4ccd-b98c-9c766c3168fa">

This scatter plot visualizes the relationship between `Leads` and `Revenue` for different `Campaign Categories`, including `social`, `search`, `influencer`, and `media`.

1. **Positive Correlation Between Leads and Revenue**

There is a general positive trend, with higher lead counts associated with higher revenue across all campaign categories. This suggests that as campaigns generate more leads, they tend to produce more revenue, reflecting effective lead-to-revenue conversion.

2. **Influencer Campaigns Tend to Generate Higher Revenue**

Campaigns categorized under `influencer` (shown in light orange) appear to have some of the highest revenue values among all categories. Notably, a few `influencer` campaigns reach revenue levels close to 1.5 million, with one even exceeding 2.5 million. This indicates that influencer campaigns may be particularly successful in generating substantial revenue, possibly due to wider reach or better alignment with the target audience.

3. **Variability in Campaign Effectiveness**

There is notable variability in revenue for a similar number of leads across different categories:

* For example, `social` campaigns (in blue) with around 500 leads show a spread in revenue, ranging from low to moderate amounts.  
* Similarly, `media` campaigns (in red) show a moderate range of revenue, but with relatively fewer high-revenue outliers compared to *media* campaigns.  
4. Search Campaigns Underperforming in Revenue

`Search` campaigns (in light blue) appear to cluster toward lower revenue amounts, even when lead counts are higher. This might imply that search campaigns are less efficient in converting leads into revenue compared to other types, potentially due to lower engagement or targeting issues.

In summary, this plot highlights the generally positive relationship between leads and revenue, with **Influencer** campaigns standing out as high-performers.

<br>

# 5\. Modelling

The ROI model applies machine learning to predict the impact of campaign spending on customer engagement and revenue. Using customer data, the model learns from past campaign results to estimate future returns, providing predictive insights into how specific campaigns and spending levels are likely to perform.

## 5.1 Model Overview

The **ROI Model** uses a **Random Forest Regressor** to predict key performance metrics for marketing campaigns. Specifically, the model takes as inputs:

* **Cost** (budget for each campaign): Reflecting the financial resources allocated to the campaign.  
* **Category** (marketing channel): Identifying the specific type of marketing used (e.g., social media, influencer, search).

The model’s outputs are:

* **Clicks**: The number of user interactions with the campaign content, indicating initial customer interest.  
* **Leads**: Potential customers generated from the campaign who have shown interest, representing a deeper level of engagement.  
* **Orders**: Completed transactions or conversions, reflecting the ultimate goal of the campaign in generating sales or service sign-ups.

## 5.2 Justification for Model Structure and Benefits to Businesses

### 5.2.1 Multi-Output Prediction for Comprehensive KPI Estimation

* The Random Forest Regressor’s multi-output capability allows it to predict all three KPIs—clicks, leads, and orders—simultaneously. This is particularly beneficial in an ROI model, as it mirrors the real-world marketing funnel: starting with engagement (clicks), progressing to interest (leads), and resulting in conversions (orders).  
* This sequential insight gives businesses a full view of their campaigns' effectiveness, enabling a breakdown of each stage's impact on ROI. Predicting all three metrics from the same model streamlines the analysis and ensures that interdependencies between these metrics are captured.

### 5.2.2 Data-Driven Budget Optimization

* The model provides businesses with data-backed estimates of the returns (in terms of clicks, leads, and orders) they can expect from a given budget and chosen channel. This enables marketing teams to strategically allocate resources, focusing budgets on campaigns and channels likely to yield higher engagement and conversions.  
* Stakeholders can use these predictions to assess potential returns from campaign investments, allowing for more precise budget planning and reducing the risk of underperforming campaigns.

### 5.2.3 Channel-Specific Insights Leveraging Group A’s Customer Segmentation

Our ROI model not only predicts campaign outcomes but also incorporates **channel-specific recommendations** based on customer segmentation insights from Group A’s analysis. For instance, Group A found that customers interested in **credit card subscriptions** respond more favourably to SMS marketing, as indicated by their preferences and behaviours.

By integrating **category** (marketing channel) as an input and leveraging these segmentation results, the ROI model can recommend the most effective marketing channel for each campaign. In the case of credit card subscriptions, the model would prioritise **SMS** as the preferred channel based on Group A’s findings, ensuring that marketing efforts align with customer preferences and increase the likelihood of engagement and conversion.

**Benefits for Businesses and Stakeholders**

* **Optimised Channel Allocation**: This insight allows businesses to allocate resources strategically, focusing on channels that have demonstrated high ROI within specific customer segments.  
* **Data-Driven Strategy**: For stakeholders, these channel-specific insights provide a clearer view of where marketing spend is most effective, supporting targeted strategies and maximising the impact of campaigns.

## 5.3 Business Benefits and Ease for Stakeholders

* **Enhanced ROI Measurement**: The model provides actionable insights by predicting key outcomes for marketing efforts, making it easier for businesses to measure and track ROI in a way that aligns with their financial goals.  
* **Data-Driven Decision-Making**: Stakeholders can base marketing decisions, which will be derived from the **recommendation system**, on objective predictions rather than intuition, helping align campaign budgets with business objectives and expected returns.  
* **Efficient Resource Allocation**: By understanding the likely performance outcomes based on cost and channel, businesses can allocate resources more effectively, focusing on high-performing campaigns and maximising their marketing impact.

## 5.4 Rationale for using Random Forest Regressor for ROI Model

In this ROI model, we aim to predict *clicks*, *leads*, and *orders* based on the *category of campaign* and the *cost* (or budget) allocated to each campaign. Here’s why the **Random Forest Regressor** was chosen and how it supports the model requirements:

### 5.4.1 Handling Both Categorical and Numerical Inputs

The model’s input features include:

* **Category**: a categorical variable representing the type of campaign (e.g., *social*, *search*, *influencer*, *media*).  
* **Cost**: a numerical variable indicating the campaign budget.

The use of one-hot encoding allows us to convert the categorical *category* variable into a format compatible with Random Forest. By encoding *category* and keeping *cost* as is, we ensure the model can process both types of data effectively.

### 5.4.2 Ability to Handle Non-Linear Relationships

Random Forest models are well-suited for capturing non-linear relationships, which are often present in marketing data:

* The relationship between *cost* and the output metrics (*clicks*, *leads*, *orders*) is not always linear. For instance, increasing the budget doesn’t necessarily lead to proportional increases in leads or orders due to factors like diminishing returns.  
* Campaign category effects are likely non-linear as well, with some categories potentially yielding higher conversion rates for specific budget ranges.

Random Forest’s ability to model these complex interactions is advantageous for predicting ROI accurately.

### 5.4.3 Multi-Output Regression Capability

In this model, the targets are three separate outputs: *clicks*, *leads*, and *orders*. Using a multi-output Random Forest Regressor allows the model to predict these three interrelated metrics simultaneously. This approach leverages the fact that certain relationships among *clicks*, *leads*, and *orders* may improve prediction accuracy. For instance, campaigns generating high clicks may also see a proportional increase in leads, which is useful for the model to capture.

### 5.4.4 Robustness and Interpretability

Random Forest models provide stability by averaging predictions across multiple decision trees (in this case, 100 trees). This ensemble approach:

* **Reduces Overfitting**: By averaging the predictions of multiple trees, Random Forest mitigates overfitting, which is important for generalizing predictions across varying campaign data.  
* **Enhances Model Interpretability**: Feature importance metrics from Random Forest can help in understanding which features (e.g., certain campaign categories or cost ranges) are more influential in driving the outputs.

## 5.5 Evaluation Metrics

For this model, we use **Mean Squared Error (MSE)** and **R² score** to evaluate prediction accuracy for each target variable:

* **MSE** provides insight into the average squared error, allowing us to gauge how well the model fits on average for each target.  
* **R² score** measures the proportion of variance explained by the model, indicating how well each target variable (clicks, leads, and orders) is predicted relative to its variability.

## 5.6 Model with Improved Relational Data

### 5.6.1 Introducing Regressor Chain

In this updated model, we chose to implement a **Regressor Chain** on top of a **Random Forest Regressor**. This approach allows us to leverage the relationships between the three output variables: *clicks*, *leads*, and *orders*.

Our method is to use the predicted clicks as an input to predict leads, and then use both clicks and leads to predict orders.

### 5.6.2 Advantages of Using Regressor Chain

The output variables—*clicks*, *leads*, and *orders*—are likely interdependent:

* **Clicks** often lead to **leads**, as a higher number of clicks increases the chance of conversions.  
* Similarly, **leads** contribute to **orders** since more qualified leads can generate more sales.

By using a Regressor Chain, we can model this sequential dependency by making predictions in a specified order (in this case, *clicks* → *leads* → *orders*). This chaining approach allows each target prediction to consider the previously predicted target values, enhancing accuracy by factoring in the natural progression from clicks to orders.

**Business Rationale**: By reflecting real-world progression from clicks to orders, this model enhances predictive accuracy across campaign outcomes, aligning closely with banks' need to optimise the customer journey.

### 5.6.3 Implementation of the Regressor Chain

In the code, we defined a **RegressorChain** with the following parameters:

* **Base Model**: `RandomForestRegressor(n_estimators=100, random_state=42)`, which provides stable and accurate predictions at each step.  
* **Order**: `[0, 1, 2]`, specifying that predictions should follow the sequence of *clicks*, then *leads*, and finally *orders*.

The `RegressorChain` model fits in a sequential manner:

* The first model predicts *clicks* based on the input features.  
* The second model predicts *leads* using both the input features and the previously predicted *clicks* values.  
* The third model predicts *orders* using the input features as well as the predicted *clicks* and *leads* values.

This chaining process enables each prediction to consider the preceding target predictions, thus embedding interdependencies among the output variables.

### 5.6.4 Evaluation Metrics

As with the previous model, we evaluate the chained model using **Mean Squared Error (MSE)** and **R² score** for each target variable. These metrics provide a detailed look at the performance of each stage in the chain, allowing us to assess:

* **Accuracy of each target prediction** individually.  
* **Effectiveness of the chaining approach** in reducing error and improving the explanatory power of the model.

In conclusion, adding a Regressor Chain to our model builds on the strengths of the Random Forest Regressor while incorporating interdependencies among outputs. This approach better represents the flow of conversions in a marketing campaign, potentially resulting in more accurate and interpretable ROI predictions.

<br>

# 6\. Evaluation

We conducted a comparison between two approaches to model our ROI data: the **independent Random Forest Regressor** and the **Random Forest Regressor with a Regressor Chain**. Here’s a summary of the results and observations for each output variable—*clicks*, *leads*, and *orders*.

## 6.1 Results Summary

<img width="679" alt="Screenshot 2024-11-09 at 2 36 09 PM" src="https://github.com/user-attachments/assets/4d417201-a7fc-4250-b6bf-f847753785d6">

## 6.2 Observations

1. **Clicks**:  
   * **Mean Squared Error (MSE)**: The chain model shows a slight improvement in MSE for *clicks* (from 1,056,859.77 to 1,050,362.93).  
   * **R² Score**: The R² score also improved slightly from 0.7519 to 0.7534, indicating a small increase in the model’s ability to explain the variance in clicks.  
   * **Interpretation**: The chain model does not substantially improve *clicks*, possibly because clicks are the first target in the chain and thus are less influenced by other target variables.  
2. **Leads**:  
   * **MSE**: For *leads*, the chain model notably reduces the error (from 778.82 to 737.11).  
   * **R² Score**: There’s a noticeable improvement in R² from 0.7512 to 0.7646, suggesting that the chain model better captures the variance in leads.  
   * **Interpretation**: The chained model benefits *leads* predictions as it uses the predicted *clicks* values, aligning with the logical flow that more clicks often lead to more leads. This interdependency is effectively leveraged in the chained approach.  
3. **Orders**:  
   * **MSE**: The MSE for *orders* is slightly higher in the chained model (from 9,636.49 to 10,855.29).  
   * **R² Score**: The R² decreases from 0.7865 to 0.7595, indicating a slight decline in the model’s performance for orders.  
   * **Interpretation**: The chained approach did not improve *orders* predictions, likely because the propagation of errors from *clicks* and *leads* impacted the final target. Since orders depend indirectly on *clicks* and *leads*, this model might introduce additional variability at this final stage.

## 6.3 Key Takeaways

* **Improvement in Leads Prediction**: The Regressor Chain approach improves the predictions for *leads* significantly, which makes sense given the natural conversion path from clicks to leads.  
* **Trade-off for Orders Prediction**: The minor increase in error for *orders* highlights the challenge in chaining multiple stages, as errors can propagate and amplify across the targets.  
* **Overall Balance**: While the Regressor Chain improves intermediate stages (leads), it slightly compromises the final target (orders). Depending on priorities—whether accuracy for each target independently or capturing interdependencies is more important—either model could be preferred.

## 6.4 Conclusion

The Regressor Chain model leverages interdependencies between outputs, improving the prediction of intermediate outcomes like *leads*. However, it comes with a slight trade-off for *orders* accuracy due to error propagation. This trade-off might be acceptable depending on the importance of accurately modelling these interdependencies, especially if capturing the conversion funnel flow is a primary objective.

## 

<br>


## 6.5 Profit Calculation Based on Predicted Orders

Once the model predicts the **number of orders**, we can calculate the estimated profit generated by the campaign. This calculation uses the following formula:

**Profit** \= (Number of Orders Predicted \* Price of Product) \- Cost of Campaign

For example, if the **cost of a credit card subscription** is estimated at **$200** (source: [MoneySmart](https://learn.moneysmart.sg/credit-cards/choosing-a-credit-card/credit-card-charges-and-fees-payable/)), the profit from a predicted number of orders can be calculated as follows:

1. **Assumed values**:  
   * **Product Cost (per order)**: $200 (credit card subscription)  
   * **Campaign Budget**: Varies per campaign (e.g., $2000)

2. **Example calculation**:  
   * If the model predicts **33 orders** for a campaign:  
   * **Profit** \= (33 orders × $200) \- $2000 \= **$6600 \- $2000 \= $4600**

This profit estimation provides stakeholders with a direct measure of financial returns from each campaign, helping assess whether the marketing investment was worthwhile. By integrating predicted orders with product cost and campaign budget, this approach offers a more actionable view of ROI, guiding future budget allocations and strategic decisions.

By including **profit** as an output, the model allows stakeholders to not only predict engagement metrics but also estimate the financial return on each campaign. This comprehensive view supports informed decision-making and helps assess the overall effectiveness of marketing investments.