# 1. Problem Statement
Banks struggle to quantify the effectiveness of their marketing efforts, often resulting in suboptimal resource allocation and low returns on investment (ROI). The lack of a robust ROI measurement model makes it difficult to assess the financial impact of marketing campaigns and identify which strategies drive meaningful engagement and conversions. Without a reliable model to measure the financial impact of campaigns, it becomes difficult to evaluate which strategies drive meaningful engagement and conversions.
This project aims to develop a machine learning-based ROI model that accurately measures the financial return of personalised marketing campaigns. By leveraging customer data and analysing factors such as campaign costs, engagement metrics, and conversion rates, the ROI model will provide a data-driven output by predicting the key performance indicators (KPIs) to maximise marketing efficiency. This model will help banks optimise resource allocation, prioritise high-impact campaigns, and ultimately improve the profitability of their marketing strategies.

The core question is: **How can we build a reliable model to measure and maximise the ROI of personalised marketing efforts in the banking sector?**

# 2. Key Concepts and Terminology

To understand the ROI model we have created, here are some recurring concepts and terms used throughout the project:

1. **Return on Investment (ROI)**  
   ROI measures the financial gain or loss relative to marketing expenditures, providing insight into the profitability of marketing efforts.

2. **Marketing Campaign**  
   A marketing campaign is a series of coordinated activities and strategies designed to promote a product, service, or brand to a targeted audience. Campaigns are typically launched to achieve specific business goals, such as raising brand awareness, increasing customer engagement, or driving sales. Each campaign uses a mix of marketing channels, like social media, email, and search engine advertising, with tailored messaging that resonates with the intended audience.

3. **Key Performance Indicators (KPIs)**  
   KPIs are measurable values that help assess the success and effectiveness of marketing campaigns. They provide insight into how well campaigns are performing relative to specific goals, such as cost efficiency, customer engagement, and conversion rates.

4. **Conversion Rate**  
   The percentage of engaged customers who transition to leads or complete actions (e.g., making purchases). High conversion rates indicate effective campaigns.

5. **Cost**  
   Cost refers to the total amount spent on a marketing campaign. This includes expenses for creating, distributing, and promoting content across various channels. Cost is a crucial KPI as it impacts the overall ROI.

6. **Leads**  
   Leads are potential customers who have shown interest in the bank’s products or services. A lead is often generated when a user interacts with the campaign by providing contact information, signing up for a newsletter, or requesting more information. Leads are critical for sales funnel progression, as they represent the initial stage of converting prospects into paying customers.

7. **Orders**  
   Orders represent completed sales or successful conversions where a lead becomes a paying customer. In a banking context, an "order" might be defined as the successful sale of a financial product (e.g., a loan, credit card, or investment service).

8. **Category**  
   Category indicates the type or channel of the marketing campaign, such as social media, search engine ads, influencer partnerships, or media placements. Each category represents a different approach to reaching customers, and understanding performance by category can reveal which channels are most effective for specific audiences.

9. **Clicks**  
   Clicks measure the number of times users click on the campaign content (e.g., a digital ad, email link, or social media post). This metric is a direct indicator of customer interest, as each click reflects an instance of engagement with the campaign message.

# 3. Data Source

Our group selected two Kaggle datasets to analyze and understand the impact of marketing campaigns on customer engagement and spending efficiency:

- **[Analyze the Marketing Spending](https://www.kaggle.com/datasets/sinderpreet/analyze-the-marketing-spending)**:  
  This dataset provides insights into resource allocation across various marketing campaigns. It allows us to examine how spending is distributed among different channels and measure its effectiveness in reaching and engaging customers.

- **[Online Advertising Digital Marketing Data](https://www.kaggle.com/datasets/naniruddhan/online-advertising-digital-marketing-data)**:  
  This dataset contains detailed information on digital advertising efforts, such as customer clicks, leads, and conversions. It helps us understand the specific outcomes of advertising campaigns across digital platforms, highlighting customer interactions and responses.

Both datasets were selected because they collectively provide a comprehensive view of marketing performance, focusing on key performance indicators (KPIs) that are crucial for business-level campaign analysis.

- **Dataset 1** offers a smaller number of campaigns but includes detailed KPIs like **leads**, which is critical for tracking customer engagement and conversion at a granular level. This data is invaluable for understanding how different stages in the customer journey (from clicks to leads to orders) contribute to campaign effectiveness.

- **Dataset 2** provides a larger volume of campaigns, giving us a broader scope of data to analyze, even though it lacks the 'leads' column. This dataset captures other essential engagement metrics, expanding our understanding of campaign reach and initial engagement (e.g., impressions, clicks).

Together, these datasets enrich the model by covering both detailed conversion KPIs and a wide array of campaign instances. Unlike other available datasets that focus on individual-level data, these datasets are uniquely suited to business-focused marketing analytics. They directly align with the objectives of our ROI model, enabling it to predict KPIs across various campaigns and marketing channels, supporting banks in making data-driven, campaign-specific decisions.

# 4. Data Preprocessing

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

## 5\. EDA

The EDA provides insights into how various marketing metrics interact and contribute to campaign performance, enabling us to understand the patterns and distributions of key variables in the dataset. This helps identify relationships, outliers, and trends that are valuable for further modelling.

### 5.1 Campaign Spending vs Revenue

We begin by visualising the relationship between marketing spend (`cost`) and revenue generated (`revenue`). This helps us understand how spending across different campaign categories impacts revenue.