## 1. Introduction
AllLife Bank is a US bank that has a growing customer base. The majority of these customers are liability customers (depositors) with varying sizes of deposits. The number of customers who are also borrowers (asset customers) is quite small, and the bank is interested in expanding this base rapidly to bring in more loan business and in the process, earn more through the interest on loans. In particular, the management wants to explore ways of converting its liability customers to personal loan customers (while retaining them as depositors).AllLife bank wants to build a model that will help the marketing department to identify the potential customers who have a higher probability of purchasing the loan.

In this notebook, I am using both logistic and decision tree models to predict whether a customer will buy a loan or not. The dataset contains various independent variables such as Age, Income, Experience, Family etc. that are being analyzed. The data was trained by these two models and evaluated with different improvement strategies for accuracy

## Objective:
The dataset aims to answer the following key questions:

* Identify different factors that influence the customer to buy loan.
* Build a prediction model that help the bank in targeting right segment of customers to expand the loan business
## Data Dictionary:
* ID: Customer ID
* Age: Customer’s age in completed years
* Experience: #years of professional experience
* Income: Annual income of the customer (in thousand dollars)
* ZIP Code: Home Address ZIP code.
* Family: the Family size of the customer
* CCAvg: Average spending on credit cards per month (in thousand dollars)
* Education: Education Level. 1: Undergrad; 2: Graduate;3: Advanced/Professional
* Mortgage: Value of house mortgage if any. (in thousand dollars)
* Personal_Loan: Did this customer accept the personal loan offered in the last campaign?
* Securities_Account: Does the customer have securities account with the bank?
* CD_Account: Does the customer have a certificate of deposit (CD) account with the bank?
* Online: Do customers use internet banking facilities?
* CreditCard: Does the customer use a credit card issued by any other Bank (excluding All life Bank)?