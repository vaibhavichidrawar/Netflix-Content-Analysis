# Netflix Content Analysis Using Excel

## Project Overview
This project focuses on analyzing Netflix Movies and TV Shows data using Microsoft Excel. An interactive dashboard was developed to explore content distribution, country-wise content, genre popularity, rating distribution, and release-year trends.

## Dataset Information
- Dataset: Netflix Movies and TV Shows
- Source: [Kaggle Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Total Records: 8,807
- Total Columns: 12

## Tools & Technologies
- Microsoft Excel
- Power Query
- PivotTables
- PivotCharts
- Excel Slicers

## Data Cleaning & Preparation
- Checked missing values in the dataset.
- Filled missing Director, Cast, and Country values with "Not Specified".
- Replaced missing Rating values with "Not Rated".
- Retained blank values in Date Added and Duration.
- Checked duplicate records; no duplicates were found.
- Split Country and Genre columns using Power Query for detailed analysis.
- Applied Trim and Clean transformations to the Genre data.

## Analysis Performed
1. Movies vs TV Shows Distribution
2. Top 10 Countries by Content
3. Content Release Trend by Year
4. Top 5 Genres
5. Netflix Rating Distribution

## Key Insights
- Total Netflix Titles: 8,807
- Movies: 6,131 (69.62%)
- TV Shows: 2,676 (30.38%)
- Top Country: United States (5,002)
- Top Genre: International Movies (2,624)
- Second Most Represented Genre: Dramas (1,600)

## Interactive Dashboard
The Excel dashboard includes three interactive slicers:
- Country
- Rating
- Type

These slicers allow users to filter and explore the dashboard interactively.

## Dashboard Preview

![Netflix Content Analysis Dashboard](Netflix_Dashboard.png)

## Project Files
- `Netflix_Content_Analysis.xlsx` – Excel analysis and interactive dashboard.
- `Netflix_Dashboard.png` – Dashboard screenshot.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates practical data analysis skills, including data cleaning, data transformation, exploratory analysis, and interactive dashboard development using Microsoft Excel.