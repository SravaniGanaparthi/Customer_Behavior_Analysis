# Customer_Behavior_Analysis
Customer Shopping Behavior Analysis

**Overview**

This project analyzes customer shopping behavior to identify purchasing patterns, customer preferences, revenue trends, and factors such as subscriptions, discounts, product categories, age groups, and shipping methods.

The project demonstrates an end-to-end data analytics workflow using Python, PostgreSQL, SQL, and Power BI, starting with raw data and ending with an interactive business dashboard and insights.


**** Dataset ****

The dataset contains 3,900 customer purchase records with information such as:

Customer ID and Age

Gender

Item Purchased and Category

Purchase Amount

Location

Size and Color

Season

Review Rating

Subscription Status

Shipping Type

Discount Applied

Previous Purchases

Payment Method

Purchase Frequency

Tools & Technologies

Python — Data loading, cleaning, transformation, and exploratory data analysis

Pandas — Data manipulation and preprocessing

Jupyter Notebook — Python analysis environment

PostgreSQL — Database storage and SQL analysis

pgAdmin 4 — PostgreSQL database management and query execution

SQL — Business analysis and data querying

Power BI — Interactive dashboard development and visualization


**Project Steps**

1. Data Loading & EDA
Loaded the CSV dataset into Python using Pandas and explored the dataset using functions such as head(), info(), describe(), and null-value analysis.

2. Data Cleaning & Transformation
Handled missing review ratings, standardized column names, removed unnecessary fields, and created additional features such as customer age groups and purchase-frequency metrics.

3. PostgreSQL Integration
Created a PostgreSQL database and transferred the cleaned Pandas DataFrame into PostgreSQL using SQLAlchemy and Psycopg2.

4. SQL Analysis
Used SQL to answer business questions including:

Revenue comparison by gender
Customers using discounts while spending above average
Average spending by shipping type
Subscriber vs. non-subscriber spending
Products with the highest discount usage
Customer segmentation into New, Returning, and Loyal customers
Product rankings within categories
Revenue analysis across age groups

5. Power BI Visualization
Connected Power BI directly to the PostgreSQL database and developed an interactive customer behavior dashboard.
**Dashboard**
 
The Power BI dashboard provides an overview of customer purchasing behavior through:

Total Customers
Average Purchase Amount
Average Review Rating
Customer Subscription Status
Revenue by Category
Purchases by Category
Sales/Revenue by Age Group
Interactive filters for Gender, Category, Subscription Status, and Shipping Type

The dashboard allows users to dynamically filter the data and compare customer segments and purchasing patterns.

**Results**

The analysis provides a clearer understanding of customer behavior across product categories, age groups, subscription status, discounts, and shipping preferences.

**Key observations from the dashboard include:**

3,900 customer records were analyzed.
Average purchase amount is approximately $59.76.
Average customer review rating is approximately 3.75.
Approximately 27% of customers are subscribers, while 73% are non-subscribers.
Clothing generates the highest revenue among the product categories shown.
Young Adult customers generate the highest revenue among the defined age groups.
How to Run
Clone or download this repository.
Open the Jupyter Notebook and install the required Python packages.
Load the customer shopping behavior CSV dataset.
Run the notebook to perform data cleaning and EDA.
Create a PostgreSQL database and load the cleaned dataset.
Open the provided .sql file in pgAdmin/PostgreSQL to execute the analysis queries.
Open the .pbix file using Power BI Desktop.
Update the PostgreSQL connection settings if necessary and refresh the dashboard.
