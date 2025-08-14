## Basic Sales Summary from SQLite Database using Python

## Tools Used

- Python (SQLite3, Pandas, Matplotlib)
- SQLite (built into Python — no additional setup required)
- Google Colab (for coding and visualization)

## Process Overview

## Step 1 — Create the Database

A SQLite database file named sales_data.db was created with a table called sales containing:

- Order date
- Product name
- Quantity sold
- Price per unit

## Step 2 — Query the Data

A SQL query was executed to:

- Calculate Total Quantity Sold for each product.
- Calculate Total Revenue for each product by multiplying quantity and price.
- The query results were displayed in a table format using Pandas.

## Step 3 — Create a Bar Chart

The results from the SQL query were visualized as a bar chart showing revenue by product. This helped in quickly identifying which products generated the highest sales revenue.

## Step 4 — Save the Chart

The generated bar chart was saved as an image file (sales_chart.png) for reference and reporting purposes.

## Results

- Successfully created and populated a sales database.
- Retrieved and summarized key sales metrics.
- Visualized revenue distribution by product using a bar chart.
- Exported the chart for use in reports or presentations.
