📊 Zomato Restaurant Data Analysis Project

This repository contains an end-to-end data analysis project performed on the Zomato Restaurant dataset using Excel, SQL, and Power BI. The project focuses on deriving meaningful insights about restaurant distribution, pricing, ratings, dining trends, and service availability across various countries and cities.

🔍 Project Overview

The analysis begins with building essential data model tables, including:

Country Map Table – mapping country codes to country names.

Calendar Table – generated from the datekey column and enriched with fields such as year, month number, month name, quarter, year-month (YYYY-MMM), weekday, financial month (April–March), and financial quarter.

These foundational tables enable time-based and location-based insights throughout the project.

📈 Key Analyses Performed

Number of restaurants by city and country

Restaurant opening trends by year, quarter, and month

Distribution of restaurants by average ratings

Creation of price range buckets to analyze pricing patterns

Percentage of restaurants offering table booking and online delivery

Cuisine-based, city-based, and rating-based segmentation

🧮 Excel Techniques Used

Advanced Excel functions and tools were used to clean, merge, and analyze the data, including SUMIFS, COUNTIFS, VLOOKUP, INDEX-MATCH, PivotTables, PivotCharts, conditional formatting, and report connections for dynamic filtering. These tools enabled flexible slicing of data and extraction of key insights.

🗄 SQL Querying

SQL was used to retrieve and transform data efficiently. Queries involved:
SELECT, WHERE, GROUP BY, HAVING, ORDER BY, and window functions such as ROW_NUMBER, RANK, and DENSE_RANK. Date functions including DATEADD, DATEDIFF, and DATEPART were utilized to support temporal analysis.

📌 Power BI Dashboard

The cleaned dataset and calculated fields were imported into Power BI to build an interactive dashboard featuring maps, charts, slicers, drill-through options, and DAX-based measures. These visuals clearly communicate trends related to restaurant locations, openings, ratings, cuisines, and price ranges.
