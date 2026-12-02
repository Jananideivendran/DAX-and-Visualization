# E-Commerce Sales Analysis DAX-and-Visualization – Power BI
Project Overview
This project uses Power BI and DAX to analyze an e-commerce business dataset. It focuses on sales performance, profitability, order trends, target achievement, and geographic sales distribution through interactive visualizations.

# Dataset Description
The project contains three datasets/tables:
Dataset	Attributes
 List of Orders-	Order ID, Order Date, Customer Name, City, State, Category, Amount, Profit
 
Order Details-	Order ID, Category, Sub-Category, Quantity, Amount, Profit

 Sales Target-	Category, Month of Order Date, Target

The data transformation and data-modeling steps, including table relationships, are completed in the previous assignment.

# DAX Calculations

1. Calculated Columns
    Combined Category and Sub-Category column to create calculated column named Category Type  in Order Details table

    Created a calculated column named Revenue per Order in  Order Details table using Amount and Quantity columns.

   Classified each row  as "Above average", "Below Average" by comparing its Amount with the overall average Amount in Order Details table

3. Measures

Order Count= Counts unique Order IDs, so an order with multiple detail rows is counted once.

Average Profit in Delhi

YTD Sales Used  a dedicated Calendar table with a continuous date column, mark it as the date table, and create an active relationship to the order date.

Data Visualizations

1	Sales Target Achievement by Category – Clustered Column Chart	Axis: Category; Values: Total Sales and Total Sales Target

2	Max Profit Margin by Sub-Category – Donut Chart	Legend: Sub-Category; Values: Max Profit Margin

3	Monthly Sales Trend – Line Chart	X-axis: Calendar Month/Year; Y-axis: Total Sales

4	Profit and Quantity by Sub-Category – Scatter Chart	Details: Sub-Category; X-axis: Quantity; Y-axis: Profit

5	Total Sales Amount and Target – Cards	Card 1: Total Sales; Card 2: Total Sales 

6	Minimum Target by Segment – Multi-row Card	Category/Segment and Minimum Target

7	Sales Performance Matrix	Rows: Category; Columns: Month/Year; Values: Total Sales and Total Sales Target

8	Geographic Sales Analysis – Map	Location: City; Size or color: Total Sales

9	Sales Distribution by Sub-Category – Treemap	Group: Sub-Category; Values: Total Sales

10	Order Count Analysis by State – Funnel Chart	Category/Group: State; Values: Order Count

# Dash board
<img width="1317" height="738" alt="Screenshot 2026-12-02 163140" src="https://github.com/user-attachments/assets/91d71cae-7e4b-4818-b86d-d4ddf3617832" />





Conclusion
This project applies DAX calculated columns and measures to an e-commerce sales dataset and presents the results through interactive Power BI visualizations. The report supports analysis of sales trends, profitability, order counts, target achievement, product performance, and geographic distribution. The goal is to turn the dataset into clear, accurate, and actionable business insights.

