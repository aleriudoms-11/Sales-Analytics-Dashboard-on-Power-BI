# Sales-Analytics-Dashboard-on-Power-BI
Sales Analytics Dashboard in Power BI provides interactive visualisations and actionable insights into sales performance. Track revenue, profit, sales trends, regional performance, customer behaviour, and product metrics using dynamic KPIs, DAX calculations, and drill-through reports to support data-driven business decisions.

The dashboard enables users to monitor key business metrics such as total revenue, profit, sales growth, customer segmentation, product performance, and regional sales trends. Interactive filters and drill-through capabilities allow stakeholders to explore data at multiple levels and make data-driven decisions with confidence.

## Key Features
- 📊 Interactive sales performance dashboard
- 💰 Revenue, profit, and margin analysis
- 📈 Monthly and yearly sales trend tracking
- 🌍 Regional and geographical sales insights
- 🛍️ Product category and top-performing product analysis
- 👥 Customer segmentation and purchasing behaviour insights
- 🎯 KPI monitoring with dynamic visualisations
- 🔍 Drill-down reports and advanced filtering options

## Technologies Used
- Microsoft Power BI - Main data visualisation platform used for report creation
- Power Query (ETL & Data Transformation for cleaning, reshaping and preparing data)
- DAX (Data Analysis Expressions - used for calculated measures, dynamic visuals and conditioning logic)
- Excel / CSV Data Sources

## Purpose of the project

This repository demonstrates how Power BI can be leveraged to transform business data into meaningful insights, helping organisations optimise sales strategies, identify growth opportunities, and improve overall performance. I will demonstrate the visually engaging dashboards I designed based on a fictitious chocolate factory's business data. The dashboard focus on highlighting the most common KPI's found in the world of business administration.

**1) This is the link for the raw data used in this project: [https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/ac-sample-data.xlsx](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/ac-sample-data.xlsx)**

**2) We are going to start by doing some Data Modelling and Star Schemma development with PowerBI. We are going to use the 3 sets of data available to us:**

**Tab1 --> Shipment Data:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/2.Shipment%20data%20tab.png)

**Tab2 --> Dimension Data:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/3.Dimension%20tables%20data%20tab.png)

**Tab3 --> Calendar Data:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/4.Calendar%20table%20data%20tab.png)

**This is how the Star Schemma looks like after I organised and connected the tables in PowerBI:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/13.Star%20schemma%20created.png)

**3) Identifying KPIs and and setting up a dedicated (DAX) measure table for Sales Analytics:**

-  Total Sales **Measure1:  ```Total Sales = SUM(shipments[Sales])```**
-  Total Boxes **Measure2: ```Total Boxes = sum(shipments[Boxes])```**
-  Total Shipments **Measure3: ```Total Shipments = COUNTROWS(shipments)```**
-  Total Cost **Measure4: ```Total Costs = SUM(shipments[Costs])```**
-  Total Profit **Measure5: ```Total Profit = [Total Sales] - [Total Costs]```**
-  Profit % **Measure6: ```Profit % = DIVIDE([Total Profit],[Total Sales])```**
-  Low Box Shipments count (Sample boxes < 50) **Measure7: ```Low Box Shipments count = CALCULATE([Total Shipments],shipments[Boxes]<50)```**
-  Low Box Shipments % **Measure8: ```Low Box Shipments % = DIVIDE([Low Box Shipments count], [Total Shipments])```**
-  Month on month changes **Measure9, 10, 11, 12, 13, 14, 15, 16 & 17: ```Coming up in the next few steps```**
-  Year on year changes: **Not possible with this set of data as it only contains only 13 months worth of information**

**Here's a screenshot of a DAX measure:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/26.New%20measure%20Total%20Costs.png)

**4) With all the DAX measures created, now we can start using the Visuals tab in PowerBI to get the first insights:**


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/33.Latest%20insights.png)

-  **Product Peanut Butter Cubes** has a profit margin of 87.1%. It's the most profitable of all products;
-  **Product Baker's Coco Chips** had a profit margin of only 17.4%. It's the least profitable of all products.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/34.low%20box%20shipment%20percentage%20graph.png)

-  **Product Milk Bars** has the highest Low Box Shipments percentage at 16.5%;
-  **Product Raspberry Choco** has the lowest Low Box Shipments percentage at only 5%.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------


**5) Time intelligence calculations in Power BI: Month-on-Month & Year-on-Year changes:**

Before we do these types of calculations, we need to setup certain things in our data model. 

On the Model View, select the Calendar Table, right click on it and use the "Mark as Date Table" option. This tells PowerBI that this is our Date Table and should be used for all the following time intelligence calculations:

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/Mark%20as%20data%20table.png)


Now we are going to use Power Query (Transform Data) to add a few columns to our original Date Table:


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/Adding%20date%20column.png)


Ok, as promised, now we are ready to perform our first Month-on-Month calculations:

**Measure9:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20change%20percent0.png)

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20change%20percent1.png)


Let's add a few more measures so we can get even more interesting insights:

**Measure10:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20Box%20change%20percent0.png)


**Measure11:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20Cost%20change%20percent0.png)


**Measure12:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20Profit%20change%20percent0.png)


**Measure13:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/MoM%20shipment%20change%20percent0.png)


## So now I will introduce a few more measures in order to get all the insights we want on our dashboard. You will understand what I mean shortly!

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/ultimate%20measures.png)


**Measure14: ```Latest Date = LASTDATE('calendar'[Start of Month])```**

**Measure15:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/measure15.png)


**Measure16: ```Total Sales (prev month) = CALCULATE([Total Sales], PREVIOUSMONTH('calendar'[Date]))```**



**Measure17:**

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/measure17.png)


## I have also added a Measure Selector so we can link any graph with multiple different measures:

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/measure%20selector1.png)


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/measure%20selector2.png)


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/measure%20selector3.png)


## This is our Dashboard so far:

![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/dashboard%20so%20far.png)


## Let me throw you a new extra measure: ``` Profit Target Indicator = if([Profit %]>[Profit Target], 2, if([profit %]>0.9*[Profit Target],1,0)): ```
This new measure (along with conditional formatting) will help us determine which sales person achieved either: 1) 60% Sales target, 2) at least 90% of the target or 3) Did not reach the 60% profit target:


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/profit%20target.png)


## Ok so now we can create a Salesperson & Product Performance table to include in our insights dashboard. For that we are going to use Bookmarks so we can flick between these two reports:


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/show%20details.png)


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/product%20detail.png)


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/sales%20details.png)


## This is our final Dashboard:


![Mona](https://github.com/aleriudoms-11/Sales-Analytics-Dashboard-on-Power-BI/blob/main/Images/Final%20dash.png)


