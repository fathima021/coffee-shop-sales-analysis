# coffee-shop-sales-analysis

PROJECT OVERVIEW
This Project focuses on Exploratory Data Analysis on coffee shop's transaction data from January to June 2023.

BUSINESS OBJECTIVES
Analyze overall sales performance and revenue trends.
Identify top-performing product categories and products.
Examine daily, monthly, hourly sales patterns
Compare sales performance across store locations.
identify peak business hours and popular products
Evaluate Average transaction value and purchasing quantity.

TOOLS AND LIBRARIES :
google Colab
Python
Pandas
Matplotlib

DATASET INFORMATION
dataset: Coffee Shop Sales
Source: Maven Analytics
Dataset Link: https://mavenanalytics.io/data-playground/coffee-shop-sales?utm_source=chatgpt.com
Time Period: January-June 2023
Total records: 149,116
Total Columns: 11
Store Locations: 3
Product Categories: 9
Product Types: 29
Unique Products: 80

The dataset contains transaction IDs, dates, times, quantities, store locations, product details and unit prices.

NOTE: The dataset does not contain Product costs or operating expenses.Therefore,this analysis focuses on sales revenue rather than actual profit.

DATASET SETUP
1.Visit the Dataset link
2.Sign up or log in to Maven Analytics if required.
3.Dowload the Dataset in Excel format.
4.Upload the downloaded Excel in your Google Drive.
5.Update the file path in the notebook to match the location where you saved the dataset.
6.Run the notebook cells to reproduce the analysis.

NOTE: the notebook cells currently uses a google drive file path specific to my environment.You must update the file path to access your own copy of the dataset.

ANALYSIS PERFORMED
1.Data Understanding and preparations.
Explored dataset structure, dimensions and statistical summaries.
Examined unique values across product and store attributes.
Checked missing values and duplicate records.
Converted date and time columns into appropriate formats.
Created a total_sales column using transaction quantity and unit price.

2.Time Based Sales Analysis
Analysed daily and monthly sales revenue trends.
Identified the highest and lowest revenue-generating months.
Examined hourly sales and transaction patterns.
Compared revenue and transaction activity across weekdays.

3.Product and Category Analysis
Analysed category-wise sales revenue and quantity sold.
Identified the top 10 products by revenue and quantity.
Compared product popularity with revenue contribution.
Examined product performance during peak business hours (8 AM–10 AM).

4.Store Performance Analysis
Compared total revenue and transaction volume across store locations.
Analysed category-wise revenue across the three stores.
Identified leading product categories for each store.

5.Transaction Analysis
Calculated overall Average Transaction Value (ATV).
Compared ATV across stores and months.
Calculated average items per transaction.

6.Data Validation
Verified transaction ID uniqueness.
Checked the accuracy of the sales calculation.
Reconciled monthly revenue with overall revenue.
Checked for zero or negative quantities, prices and sales.
Validated the dataset date range, number of stores and product categories.

KEY BUSINESS INSIGHTS
*Generated $698,812.33 in total sales revenue across 149,116 transactions.
*June recorded the highest monthly revenue at $166,485.88, while February recorded the lowest at $76,145.19.
*Coffee was the leading category, generating $269,952.45, followed by Tea at $196,405.95. Together, they contributed approximately 66.7% of total revenue.
*Sustainably Grown Organic Lg generated the highest product revenue at $21,151.75.
*10 AM recorded the highest hourly revenue at $88,673.39.
*Peppermint Rg was the most purchased product during peak hours, while Latte Rg generated the highest peak-hour revenue.
*Monday recorded the highest daily revenue, whereas Friday had the highest transaction count.
*Hell's Kitchen generated the highest store revenue at $236,511.17.
*Lower Manhattan recorded the highest Average Transaction Value at approximately $4.81.
*Customers purchased approximately 1.44 items per transaction on average.

RECOMMENDATIONS
*Maintain adequate stock of popular products such as Earl Grey Rg and high-revenue products such as Sustainably Grown Organic Lg.
*Promotional Strategies: Explore targeted promotions for lower-revenue product categories to improve their sales contribution.
*Peak-Hour Management: Review staffing levels and product availability during peak hours, particularly between 8 AM and 10 AM.
*Test targeted offers and product combinations during comparatively quieter periods, such as Saturdays.
*Store-Specific Strategies: Consider location-specific promotions and inventory planning based on differences in category performance across stores.

LIMITATIONS
The dataset contains only 6 months, limiting long term trend analysis
Product costs and operating expenses are unavailable, preventing actual profit analysis.
Customer IDs and demographic information are not available.
Inventory and staffing information are unavailable.

FUTURE SCOPE
Incorporate cost and expense data to analyse profitability.
Include customer information for segmentation and repeat-purchase analysis.
Integrate inventory data to identify stock availability and demand patterns.
Use longer historical data for seasonal analysis and sales forecasting.
Incorporate staffing information to evaluate operational efficiency.
