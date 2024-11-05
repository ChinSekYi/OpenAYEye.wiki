# Customers Table
## Purpose: To showcase demographic and static details about each customer.

## Columns
### customer_id = Unique id that defines the customer
### person = Name of the customer
### current_age = Age of the customer
### retirement_age = Retirement age of customer
### birth_year_month = Birth date of customer in YYYY-MM
### gender = Gender of the customer
### address = Address of the customer
### apartment = ???
### city = City of customer residence
### state = State of customer residence
### zipcode = Zipcode of customer residence
### latitude = Latitude of customer residence 
### longitude = Longitude of customer residence
### per_capita_income = Average income earned per person in a specific area
### yearly_income = Customer's annual income
### total_debt = Customer's total debt
### fico_score = Three digit number credit score, ranging from 300 to 850, that reflects the customer's creditworthiness. 
### num_credit_cards = Number of credit cards owned by the customer

>
***


# Table Name: Transactions Table
## Purpose: To showcase all transactions made by customers, which can inform behavioral segmentation and preference prediction.
## Columns
### identifier = Column(Integer, primary_key=True, autoincrement=True)
### customer_id = Column(String(10), ForeignKey("users.customer_id", ondelete="CASCADE"), nullable=False)
### card_number = Column(String(16), nullable=False)
### date = Column(DateTime)
### amount = Column(Double)
### use_chip = Column(String(32))
### merchant_name = Column(String(32))
### merchant_city = Column(String(32))
### merchant_state = Column(String(32))
### zip = Column(String(16))
### mcc = Column(Integer)
### errors = Column(LONGTEXT)
### is_fraud = Column(String(3))


# Table Name: Campaigns Table
# Table Name: Campaign_Engagement Table
# Table Name: Preferences Table
# Table Name: External_Factors Table

## Relationships



