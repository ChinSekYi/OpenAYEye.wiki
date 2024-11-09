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

