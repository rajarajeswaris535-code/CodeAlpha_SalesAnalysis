# CodeAlpha_SalesAnalysis

Exploratory Data Analysis and Visualization of Superstore Sales Data

## Project Overview
This project performs Exploratory Data Analysis (EDA) and Data Visualization on a Superstore sales dataset of 9,800 orders. It was completed as part of the CodeAlpha Data Analytics Internship (Task 2: Exploratory Data Analysis and Task 3: Data Visualization).

## Objective
To understand sales patterns by category, sub-category, region and customer segment, and to find insights that support business decisions.

## Questions Answered
1. Which categories and sub-categories have the highest sales?
2. Which sub-categories sell the least?
3. Do Consumer and Corporate customers spend differently?
4. Which region performs best?
5. How do sales change month by month and year by year?

## Dataset
Superstore Sales Dataset from Kaggle: 9,800 rows and 18 columns (the CSV file is included in this repository).

## Tools Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Google Colab

## Steps Performed
1. Loaded and inspected the dataset (shape, data types, summary statistics)
2. Cleaned the data (checked duplicates and missing values, converted date columns, created Year and Month columns)
3. Explored sales by category, sub-category, region, segment and ship mode
4. Performed a hypothesis test (t-test) comparing average sales of Consumer and Corporate customers
5. Created visualizations: bar charts, monthly trend line, yearly sales chart, pie chart, box plot, histogram and a region-category heatmap

## Key Findings
- Total sales were about 2.26 million, with an average order value of 230.77
- Technology is the top category (about 36.6% of sales), followed by Furniture and Office Supplies
- Phones and Chairs are the best-selling sub-categories; Fasteners sell the least
- The West region has the highest sales, while the South region has the lowest
- Sales peak in November, and 2018 was the year with the highest sales
- Consumers contribute about 50.8% of sales, followed by Corporate (30.4%) and Home Office (18.8%)
- The t-test found no significant difference in average order value between Consumer and Corporate customers (p = 0.557)
- Most orders are small, with a few very large orders

## Files
- `CodeAlpha_SalesAnalysis.ipynb`: main analysis notebook
- Superstore dataset (CSV file)

## Conclusion
The analysis shows which categories and regions drive the most sales and when sales peak. These insights can help with inventory planning, and with focusing marketing on strong categories and weaker regions.

## Author
Rajarajeswari.S

## Internship
CodeAlpha Data Analytics Internship
