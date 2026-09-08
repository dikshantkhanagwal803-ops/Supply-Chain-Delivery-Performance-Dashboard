# Supply-Chain-Delivery-Performance-Dashboard
Analyzing 180,000+ orders across sales, shipping, and delivery data to uncover operational bottlenecks and delivery delays, using Excel and an interactive Power BI dashboard.

Objective

Identify where and why delivery delays happen across regions, categories, and shipping modes — the kind of analysis a logistics or operations team would use to prioritize fixes in the specific areas causing the most delay.

Tools Used

SQL · Power BI · Excel

Dataset

DataCo Smart Supply Chain for Big Data Analysis (Kaggle) — 180,519 orders across global markets

Dashboard Highlights
KPI cards: Total Orders, Total Sales, Total Profit, Average Shipping Days, Late Delivery %, Average Order Value
Late Deliveries by Shipping Mode
Late Deliveries by Product Category
Sales & Profit by Region
Monthly Sales Trend
Monthly Late Deliveries Trend

Overall performance:

180,519 total orders generating $36.78M in sales and $3.97M in profit (~10.8% margin)
57.3% of all orders (103,400) were delivered late — a strikingly high rate that's the core problem this dashboard investigates
Average order takes 3.5 days to ship, at an average order value of $203.77

Shipping mode is the single biggest driver of delay:

First Class shipping had a 100% late delivery rate — every single First Class order arrived late, a red flag suggesting a systemic scheduling issue (likely an unrealistic promised delivery window) rather than random delays
Second Class followed at 79.7% late, while Standard Class — counterintuitively the "slowest" named option — had the best on-time performance at 39.8% late
This is the standout, actionable finding: premium/faster shipping tiers are actually the least reliable, which would be a critical insight for an operations team to investigate immediately

Regional patterns:

Western Europe and Central America are the top two regions by sales ($5.89M and $5.67M)
Central Africa has the highest late-delivery rate (60.7%), though Western Europe is close behind (58.5%) despite being the top sales region — meaning delay isn't just a low-volume-region problem
Canada has the best on-time performance of any region (51.9% late — still high in absolute terms, but the best of a bad set)

Category & segment patterns:

Fishing is the top category by sales ($6.93M), while Cleats has the highest number of late deliveries (14,076 orders)
The Consumer segment drives more than half of total sales ($19.1M of $36.78M)

Seasonality:

Sales peak in January ($3.46M) and dip lowest in December ($2.60M)
