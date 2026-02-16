# Data_Analyst_Task3
data sheet used is: https://www.kaggle.com/datasets/terencicp/e-commerce-dataset-by-olist-as-an-sqlite-database
Project Report of Sales performance of Oslit ecommerce store
Problem Statement
The core business challenge for the Oslit e-commerce store is to diagnose and mitigate performance risks across the entire sales and fulfillment lifecycle to achieve sustainable revenue growth.
1. Revenue and Sales Optimization
The primary objective is to maximize immediate revenue and future predictability by precisely understanding sales drivers. This requires:
•	Performance Benchmarking: Identifying the Top Most Profitable Product Categories 
•	Customer Conversion Strategy: Determining which lead generation channels (origin) and behavioral profiles yield customers with the highest declared_monthly_revenue to allow the sales team to focus efforts on high-value prospects.________________________________________
2. Operational and Customer Experience Enhancement
The secondary objective is to optimize the fulfillment process and improve customer satisfaction to foster loyalty and reduce negative reviews. This involves:
•	Logistics Reliability: Quantifying the rate of delivery failure by determining the percentage of orders where the actual delivery date (order_delivered_customer_date) exceeds the estimated delivery date (order_estimated_delivery_date). This must include a specific analysis of seller adherence to the shipping_limit_date to pinpoint fulfillment bottlenecks.
•	Payment Streamlining: Analyzing the frequency and value of different payment_type methods to ensure the most popular and highest-value methods are prioritized for a seamless customer checkout experience.
________________________________________
3. Geographic and Market Expansion
To support future growth, the problem requires a strategic analysis of market presence:
•	Order Concentration: Identifying the Top 5 Geographical Regions (states) responsible for the highest order volume to inform regional marketing and logistics planning.

Hypothesis
1. Payment and Transaction Behavior
1.	Payment Method Dominance: The Credit Card or Debit Card will be the most frequently used payment_type method, surpassing "pay on delivery" in the order_payments table.
2.	Installment Preference: The majority of transactions will be completed with a single payment_installments of one.
________________________________________
2. Product Content and Sales 🖼️
3.	Photo-Quantity Correlation: There is a positive correlation between the product_photos_quantity and the average sales volume (number of order_item_id entries) for a given product.
4.	Description Length Impact: There is a positive correlation between product_description_lenght and the average review_score the product receives.
________________________________________
3. Logistics and Reputation 🚚
5.	Delivery Reliability: At least 85% of all orders will have an order_delivered_customer_date that is on or before the order_estimated_delivery_date.
________________________________________
4. Geographic and Fulfillment 🗺️
8.	Sellers' Local Focus (Intra-State Orders): At least 90% of all orders will be fulfilled by sellers whose seller_state matches the customer's customer_state.


Insights Discovered
The most frequent order status is 'delivered' (96,478 orders).
The average customer review score is 4.08 out of 5.
The maximum payment value for a single transaction is 13,664.08.
The maximum number of items found in a single order is 21.
The Health_beauty category generates the highest total revenue (R$1,441,248.07).
The Bed_bath_table category has the highest number of total orders (11,115 orders).
Six to seven categories consistently appear in the top 10 lists for both total revenue and total orders, indicating strong overall performance.
There is a very weak positive correlation (0.09) between the number of product photos and the total number of orders, suggesting that a high quantity of photos does not strongly influence sales volume.
A total of 842 leads were successfully converted into customers.
All leads in the leads_closed table were also present in the leads_qualified table.
The business type with the highest number of closed leads is Manufacturer (535 leads), followed by Reseller (304 leads).
There is a moderate positive correlation (0.43) between a seller's declared product catalog size and their declared monthly revenue.
SP (São Paulo) is the dominant state for customers, having the highest number of total orders (41,746 orders) and the highest number of early deliveries (39,127 deliveries before the estimated date).
SP is also the dominant state for sellers:
o	It has the highest total number of sellers (1,849 sellers).
o	Sellers in SP generate the highest total revenue (R$12,506,000.0).
o	Sellers in SP are responsible for the highest number of orders shipped (76,047 orders).
Credit Card is the most preferred payment method, used in 76,795 orders.
Hypothesis Evaluation
The hypothesis regarding Transactions was correct, while regarding correlation between the features was incorrect.
The hypothesis regarding delivery reliability is correct.

 Thank You for reading my Respo
 
