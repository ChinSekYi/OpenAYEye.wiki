# Table Name: Customers Table
## Purpose: To showcase demographic and static details about each customer.

## Columns
### customer_id 
### name 
### age 
### gender 
  ### marital_status 
  ### income 
  ### employment_status 
  ### account_type 
  ### tenure 



# Table Name: Transactions Table
## Purpose: To showcase all transactions made by customers, which can inform behavioral segmentation and preference prediction.
## Columns
### transaction_id: An id to define the unique transaction 
  ### customer_id: An id to define the unique customers 
  ### transaction_date = Column(DateTime)
  ### transaction_type = Column(String(32))
  ### amount = Column(Double)
  ### merchant_category = Column(String(32))
  ### channel = Column(String(32))


# Table Name: Campaigns Table
# Table Name: Campaign_Engagement Table
# Table Name: Preferences Table
# Table Name: External_Factors Table

## Relationships



