AdventureWorks Sales Analytics Dashboard (Power BI)

Interactive Power BI report that lets a sales manager track revenue, profit, orders and returns, compare against targets and last month, and drill into products, customers and regions.

Headline numbers (Exec dashboard): $5.4M revenue · $2.3M profit (about 43% margin) · 6,107 orders · 2.2% return rate

Executive dashboard

Dataset: AdventureWorks (Microsoft sample data, fictional bicycle company).
Key insights
Accessories drive volume, helmets drive revenue and returns. Accessories lead orders (4.9K vs Bikes 3.4K and Clothing 2.0K), but the three Sport-100 Helmets bring the most revenue among the top-10 products ($24.5K, $21.1K, $19.3K) and have the highest return rates (3.43%, 2.87%, 3.14% vs 2.2% overall). → Review helmet quality, sizing and product information to protect the highest-value products.
Returns are growing faster than orders. In the latest month, returns rose to 100 from 81 (+23%), while orders grew 2.9% (1,123 vs 1,091) and revenue grew 12.5% ($1.08M vs $0.96M). → Track return reasons early, before the trend affects margin.
Frequent customers are not the most valuable ones. The top customer by revenue spent $12.4K in just 6 orders, while the most frequent customers placed up to 26 orders for about $1.5K. → Prioritize retention of high-value customers over frequency-based rewards.
Average and low-income customers drive order volume. They placed 11.6K and 10.3K orders vs 2.8K for high-income customers, and Professionals lead by occupation (7.9K). → Aim campaigns at mid-income professionals.
What is inside
Feature	How it is used
Field parameters	Product Metric Selection (Orders, Revenue, Profit, Return, Return %) and Customer Metric Selection switch the metric shown on the Product and Customer pages from one slicer
What-if parameter	Price Adjustment (%) drives Adjusted Profit, showing how a price change would lift profit against the actual trend
Drill-through	From the Exec dashboard to a Product Detail page with gauges against monthly targets and profit and revenue trends
KPI and gauge visuals	Revenue, orders and returns vs previous month; orders, revenue and profit vs target
Custom tooltip	A tooltip page showing orders, revenue, profit, returns and return rate for a category
Bookmarks and navigation	Page buttons, reset-filter bookmarks and a show/hide slicer panel
Built-in documentation	Data Dictionary and Model Information pages inside the report

Pages: Exec dashboard · Map · Product Detail · Customer Detail · Data Dictionary · Model Information

Map Product detail Customer detail

Key DAX measures

All measures sit in a dedicated Measure Table.

Measure	Purpose
Total Revenue, Total Profit, Total Orders	Core KPIs
Return Rate, Total Return	Return analysis by product and category
Previous Month Revenue / Orders / Returns	Month-over-month KPI comparison
Revenue / Orders / Profit Target and Target Gap	Gauges against targets
Adjusted Profit	Profit under the price what-if
Total Customer, Average revenue per customer	Customer analysis
DAX

Data model

Star schema: two fact tables (Sales Data, Returns Data) and lookup dimensions for Product (product → subcategory → category), Customer, Territory and Calendar.

How to run

Open Adventure Works.pbix in the latest Power BI Desktop.

Author: Parth Shrivastava · LinkedIn · GitHub · parthshrivastava1316@gmail.com
