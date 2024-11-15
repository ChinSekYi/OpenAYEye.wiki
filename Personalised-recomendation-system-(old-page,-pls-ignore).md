# Marketing Campaigns Overview

We are running four targeted marketing campaigns focused on distinct financial products:

1. **Loans**
2. **Fixed Deposits**
3. **Credit/Debit Cards**
4. **Accounts**

Each campaign uses a logistic regression model applied to the same set of variables from the Santander dataset. This model calculates a probability score, which represents the likelihood that a customer with similar characteristics would be interested in a specific product. This score helps identify potential interest in each financial product. 

**Why Logistic Regression?**  
We chose logistic regression because it generates a probability output, allowing us to rank products for each customer. This ranking helps prioritize recommendations, starting with products they’re most likely to find relevant.

## Product Recommendation Process

After calculating each probability, products are ranked in descending order for each customer, starting with the highest likelihood of interest. If a customer already owns a product, it’s skipped, and the next highest-ranking product is recommended. This way, each customer receives personalized recommendations for products they are most likely to find relevant.

## Success Metric: Confusion Matrix and Accuracy

To measure the effectiveness of the recommendation algorithm, we use a confusion matrix:

|                          | Predicted Positive | Predicted Negative |
|--------------------------|--------------------|--------------------|
| **Actual Positive**      | True Positive (TP) | False Negative (FN)|
| **Actual Negative**      | False Positive (FP)| True Negative (TN) |

### Key Objectives:
- **True Positive (TP):** Maximize to identify the most likely buyers.
- **True Negative (TN):** Maximize to avoid wasting resources on unlikely buyers.
- **False Negative (FN):** Minimize to avoid missing potential buyers.
- **False Positive (FP):** Minimize to reduce resources spent on uninterested customers.

Since balancing all four values is essential for optimal performance, we use **Accuracy** as our primary metric:

Accuracy = (⁠TP + TN)/(P + N)

