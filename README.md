# Customer-Financial-Analytics-and-Insights-Dashboard
This analysis aims at giving insights into customer transactions, behavior and a lot more. This analysis is done in python and power Bi. This is a synthetic data generated in Mockaroo for the purpose of sharing my Data cleaning, exploratory and analytical skills. I used markdown to make the work readable and easy for non technical persons. Thanks
All this questions are covered in this analysis......
1. Data Quality and Preparation
•	Check for missing or duplicate Customer IDs or Transaction IDs.
•	Standardise date formats and check for future transaction dates.
•	Validate that balances never go negative after withdrawals.
•	Merge customer and transaction data using Customer_ID.
________________________________________
📈 2. Customer Analysis
•	Calculate average customer age, average balance, and median income.
•	Group by Account_Type → find average balance and income by account type.
•	Determine top 10 cities by number of customers.
•	Segment customers by age group (e.g., 18–30, 31–45, 46–60, 60+).
•	Identify high-risk customers (Risk_Flag = TRUE or Credit_Score < 500).
________________________________________
💳 3. Transaction Analysis
•	Calculate total transaction amount per customer, per month.
•	Find most frequent transaction types and merchant categories.
•	Determine average transaction amount by Payment_Method.
•	Detect anomalies (e.g., very high transaction amounts vs income).
•	Analyse spending trends across months or years.
________________________________________
📊 4. Financial Insights
•	Calculate total deposits vs withdrawals by month.
•	Identify customers with negative cash flow (withdrawals > deposits).
•	Determine customer profitability: (Deposits – Withdrawals) / Income.
•	Compute average credit score by income level.
•	Forecast balance growth using previous months’ averages (in Excel or Python).
________________________________________
👥 5. Segmentation & Behavioural Analysis
•	Cluster customers based on income, balance, and credit score (e.g., Low/Medium/High-value).
•	Correlate Customer Satisfaction Score with Transaction Frequency and Balance.
•	Identify customers likely to churn (no transactions in the last 3 months).
•	Compare spending habits between Employed vs Self-Employed groups.
•	Build a RFM (Recency, Frequency, Monetary) model for customer value ranking.
________________________________________
🧠 6. Predictive or Experimental Tasks (Advanced)
•	Use regression to predict Balance or Satisfaction_Score from other variables.
•	Build a model to classify customers as High-Risk vs Low-Risk using credit, income, and transaction data.
•	Simulate the effect of an interest rate change on balances.
•	Predict who might default or reduce activity.
________________________________________
🪄 7. Visualisations for Reports or Portfolio
•	Power BI dashboard showing:
o	Total transaction volume by type and month
o	Customer satisfaction vs risk score
o	Geographic heatmap of balances by city
o	Trend of deposits vs withdrawals
•	Add slicers for account type, gender, or employment status.
