# Clothing Brand Sales Analysis Dashboard

## Overview
An interactive Excel dashboard that analyzes the sales performance of a clothing brand with 6 stores across Egypt. Built with Power Pivot, DAX, PivotTables, and slicers, it covers sales and revenue, product performance, store performance, and customer behavior across 3,000 orders. The goal is to show what sells, where, and to whom, and to turn those insights into actions that grow sales.

## Business Questions
1. How much does the brand sell, and how do sales change from month to month?
2. Which categories and products drive the most sales and the most units?
3. Which stores and regions perform best, and which ones lag behind?
4. Who are the top customers, and how often do customers buy?
5. Which payment methods and cities contribute the most to sales?
6. What is the average order value, and how many units does a typical order contain?

## Data
- Source: Clothing brand retail sales dataset (fictional company)
- Currency: Egyptian pounds (EGP)
- Scale: 3,000 orders, 150 customers, 50 products, 6 stores, and 12,926 units sold
- Product structure: 5 categories (Women, Men, Kids, Accessories, Shoes) and 5 brands
- Payment methods: Cash, Credit Card, Mobile Wallet
- Data model: a Power Pivot star schema with a sales fact table (Sales_Data_Raw) connected to the dimension tables Customer_List_Raw, Product_List_Raw, Store_List_Raw, and Calendar
- Analytics Engine sheet: 26 PivotTables that feed all dashboard charts and cards, controlled by Month and Brand slicers
- DAX measures: Total Sales, Total Quantity Sold, Total Orders, Total Customers, Total Products, Orders Per Customer, Average Order Value, Average Basket Size per Store, Total Net Profit, and Category Contribution (Men, Women, Kids, Accessories, Shoes)

## Dashboard Pages

### 1. Sales and Revenue
KPI cards for Total Sales, Total Quantity Sold, and Average Order Value, plus sales by month, category, store, and region, with Month and Brand slicers.

![Sales and Revenue](images/Sales_&_Revenue_Page.png)

### 2. Product Performance
Total products, the sales contribution of each category, the top 10 products by sales, and the top 10 products by quantity sold, with a Month slicer.

![Product Performance](images/Product_Performance_Page.png)

### 3. Store Performance
Total sales and quantity sold, top stores by sales, and total orders by store, with Month and Brand slicers.

![Store Performance](images/Store_Performance_Page.png)

### 4. Customer Behavior
Total customers, total orders, orders per customer, sales by payment method, sales by city, top 10 customers by sales, and top 10 customers by quantity bought, with a Month slicer.

![Customer Behavior](images/Customer_Behavior_Page.png)

### 5. Key Insights and Recommendations
A summary sheet in the workbook that pairs each main insight with a recommended action.

## Key Findings

### Overall performance
- The brand generated 622,246 EGP in sales from 3,000 orders and 12,926 units, with an average order value of 207 EGP.
- A typical order contains about 4.3 units at about 48 EGP per unit, which points to a low-priced, high-volume business.
- Monthly sales stay in a narrow band of about 46K to 58K EGP. The strongest months are February, May, and July (about 56K to 58K), while April and December are the weakest (about 46K), roughly 20% below the best months. A December dip is unusual for a retail brand.

### Categories
- Women is the leading category with 156,357 EGP (25.13%), followed by Men with 138,758 EGP (22.30%). Together they bring in 47.4% of sales.
- Accessories (116,641 EGP, 18.75%) and Shoes (109,881 EGP, 17.66%) follow, while Kids is the smallest category at 100,610 EGP (16.17%), about 36% below Women.
- The gap between categories is small, so sales are well balanced across the range.

### Products
- Sales do not depend on one product. The top 10 products each earn roughly 14K to 18K EGP, and the best seller, Sneakers 1, is only about 2.9% of revenue.
- Sneakers 1 and Sneakers 2 lead by value, while Dress 2 leads by units (358), followed by School Uniform 1 (345) and Skirt 1 (343).
- Eight of the top 10 products by sales are also in the top 10 by quantity, including Sneakers, Dress 2, Skirt 1, and School Uniform 1. These are the core products of the brand.
- Blouse 2 and Cardigan 2 rank by sales but not by units, which means higher prices and lower volume. Kids Jeans 1, Kids Jeans 2, and Jeans 2 rank by units but not by sales, which means lower prices and higher volume.
- Dress 2 ranks first by units but only fourth by sales, which shows how much volume depends on price.

### Stores and regions
- Luxor Plaza is the top store with 114,472 EGP in sales, followed by Mansoura Center (110,337 EGP) and Giza Mall (102,036 EGP). Aswan Souq (101,156 EGP) and Alex Corniche (101,079 EGP) are almost identical.
- Downtown Cairo is the weakest store with 93,166 EGP, about 19% below Luxor Plaza, and it also has the fewest orders (470).
- Mansoura Center has the most orders (525) but ranks second in sales, while Luxor Plaza earns more with fewer orders (515). Calculated from the dashboard figures, Luxor Plaza has the highest average order value (about 222 EGP) against about 198 EGP for Downtown Cairo.
- North accounts for 47% of sales, South for 35%, and Delta for 18%. Delta is served by a single store (Mansoura Center), yet it generates almost one fifth of sales.

### Customers
- The brand has 150 customers who place 20 orders each on average, which means repeat buying is the norm. Average spend is about 4.1K EGP per customer.
- Sales are spread across the customer base. The top 10 customers contribute about 17% of sales, and the biggest spender (Khaled Hassan, 12,915 EGP) is about 2% of the total.
- Cash and Credit Card each account for 34% of sales, and Mobile Wallet for 21%.
- Cairo (171,958 EGP, about 28%), Alexandria (151,174 EGP, about 24%), and Giza (112,925 EGP, about 18%) together generate about 70% of sales. Mansoura (68,307 EGP), Tanta (43,306 EGP), and Suez (29,242 EGP) are much smaller.

## Recommendations
1. Prioritize stock and marketing for Women and Men, which bring in 47.4% of sales, and use their strong products to attract traffic. Test promotions and range expansion in Kids, the smallest category, since Kids Jeans and Kids Jacket 2 are already among the best sellers.
2. Protect the core products. Keep Sneakers, Dress 2, Skirt 1, and School Uniform 1 always in stock, and bundle them with slower items. Use high-volume, low-price items (Kids Jeans, Jeans 2) as traffic drivers with add-on offers to raise the basket, and promote high-value items (Sneakers, Blouse 2, Cardigan 2) through upselling.
3. Launch a turnaround plan for Downtown Cairo. It has the lowest sales, orders, and average order value. Review footfall, location, assortment, and staffing, and run local promotions and cross-sell offers to lift the basket.
4. Replicate the Luxor Plaza model. It earns the most sales and the highest order value with fewer orders than Mansoura. Study its assortment, pricing, and sales practices, and apply them to Giza Mall, Alex Corniche, and Aswan Souq.
5. Expand in the Delta region. One store generates 18% of sales and the most orders, which signals unmet demand. Evaluate a second location or a delivery hub covering Mansoura and Tanta, starting with a pilot.
6. Plan seasonal campaigns. Run promotions and loyalty rewards in April and December, when sales drop about 20% below the peak, build a December holiday campaign, and stock up ahead of the strongest months (February, May, and July).
7. Launch a loyalty or VIP program. Customers already buy 20 times on average, so tiered rewards, early access to new collections, and recognition for top spenders can raise spend per customer (about 4.1K EGP) and keep the top 10 customers, who contribute about 17% of sales.
8. Push mobile wallet payments with cashback or small discounts to grow its 21% share, and capture the payment method on every sale so payment analysis covers all transactions.
9. Reduce geographic concentration. Cairo, Alexandria, and Giza account for about 70% of sales, so use targeted campaigns and delivery offers to grow Tanta (43,306 EGP) and Suez (29,242 EGP).
10. Extend reporting to profit and brand performance. The data model already includes net profit and brand fields, so review profit by category, store, and brand monthly to guide pricing and assortment decisions.

## Tools Used
- Microsoft Excel (PivotTables, PivotCharts, slicers, dashboard design)
- Power Pivot (data model and relationships)
- DAX (measures)
- Power Query (data cleaning and transformation)
