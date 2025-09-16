# E-commerce Sales Data Analysis (2024)

This project analyzes 2024 e-commerce sales data to extract insights on products, customers, and 
sales trends using Python, pandas, and matplotlib.

## Dataset
- 300 rows, 9 columns
- Columns: OrderID, CustomerName, Category, Product, UnitPrice, Quantity, TotalSales, Profit, OrderDate, 
PaymentMethod, Month.

## Key Insights
- Clothing Product Category generated the highest Total Sales.
- Credit Card was used most frequently by customers.
- Shoes, Mixer, Football, Jeans and Camera are the top 5 highest margin products.
- March month recorded the highest total sales.
- Customer_71 placed the highest value order.
- 22822.83 is the average unit price of products in the "Electronics" category.
- "Clothing" Category has the highest total sales.
- "OrderID 1041" had the lowest profit because of Unit Price (268) and Quantity (1).
- Correlation is around 0.5 → means it is a positive correlation.  
  So we can say that if Quantity increases then Profit will also increase.

## Visualizations

### 1. Category-wise Total Sales
![Category-wise Total Sales](Images/category_wise_total_sales.png)

### 2. Month-wise Total Sales
![Month-wise Total Sales](Images/month_wise_total_sales.png)

### 3. Top 5 Products with the Highest Profit Margins
![Top 5 Products with Highest Profit Margins](Images/top5_products_highest_profit.png)

### 4. Total Sales Contribution of Each Payment Method
![Total Sales Contribution of Each Payment Method](Images/upayment_method_sales.png)
