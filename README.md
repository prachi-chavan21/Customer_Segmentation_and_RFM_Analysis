# Retail Customer Segmentation & Retention Campaign Analysis

## Project Overview
This project focuses on analyzing retail transaction data to understand customer purchasing behaviour, identify valuable customers, and segment customers based on their shopping activity.

I used Python for data cleaning and analysis, applied the RFM (Recency, Frequency, Monetary) model for customer segmentation, and developed an interactive Power BI dashboard to visualize customer and revenue insights.

## Business Objective
- Identify high-value customers.
- Understand customer purchasing behaviour.
- Segment customers based on Recency, Frequency, and Monetary value.
- Identify customers who may require retention campaigns.
- Support data-driven marketing decisions.

## Dataset
**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository

The dataset contains retail transaction records, including:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- Power BI
- Jupyter Notebook
- Excel

## Project Workflow

### 1. Data Cleaning
Performed data cleaning using Python and Pandas.

- Checked missing values.
- Removed duplicate records.
- Removed cancelled transactions.
- Filtered invalid Quantity and Price values.
- Removed records with missing Customer IDs.
- Created a Sales column using Quantity × Price.

### 2. Exploratory Data Analysis (EDA)
Analyzed the cleaned dataset to understand:

- Customer purchasing patterns.
- Revenue distribution.
- Transaction behaviour.
- Product sales.
- Customer activity.

### 3. RFM Analysis
Calculated three customer metrics:

Recency - Days since the customer's last purchase 
Frequency - Number of purchases made 
Monetary - Total amount spent 

Assigned RFM scores and categorized customers into six segments.

### 4. Customer Segmentation

Identified the following customer segments:

- Champions
- Loyal Customers
- Potential Loyalists
- New Customers
- At Risk
- Lost Customers

### 5. Power BI Dashboard
Created an interactive dashboard to monitor:

- Total Customers
- Total Revenue
- Average Revenue per Customer
- Customer Distribution by Segment
- Revenue by Customer Segment
- Customer Segment Performance

## Project Results

| Metric | Result |
|---|---:|
| Cleaned Transactions | 400,916 |
| Total Customers | 4,312 |
| Customer Segments | 6 |
| Total Revenue | 8.79 Million |
| Average Revenue per Customer | 2,040.41 |

### Key Business Insights

- Champions generated the highest revenue among all customer segments.
- Champions had the highest average revenue per customer.
- Lost Customers showed the highest average recency of approximately 212 days.
- Loyal Customers contributed approximately 1.23 million in revenue.
- At Risk customers represented an important opportunity for retention campaigns.
- RFM segmentation helped identify customer groups with different marketing priorities.


## Conclusion
This project helped me apply data analytics techniques to a real-world retail dataset. Through data cleaning, exploratory analysis, RFM modelling, and Power BI visualization, I identified meaningful customer segments and generated insights that can help businesses improve customer retention and marketing strategies.

## Author
Aspiring Data Analyst

**Skills:** Python | SQL | Excel | Power BI | Data Cleaning | EDA | RFM Analysis | Data Visualization

