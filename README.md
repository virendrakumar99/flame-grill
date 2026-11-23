# FlameGrill: Sales Data Analytics Pipeline 📊

An end-to-end data engineering and analytics pipeline built to process, store, and visualize restaurant sales data. 

## Project Overview
This project takes raw restaurant sales data from an Excel format, cleans and transforms it using Pandas, and securely loads it into a local MySQL database via SQLAlchemy. Finally, SQL queries are executed directly within a Jupyter Notebook to generate minimalist, business-ready visualizations of daily revenue trends and high-value orders.

## Tech Stack
* **Language:** Python
* **Database:** MySQL
* **Libraries:** Pandas, SQLAlchemy, MySQL-Connector-Python, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook, Anaconda

## Pipeline Architecture
1. **Data Ingestion & Cleaning:** Reads raw `.xlsx` files, standardizes column naming conventions, handles missing customer ratings via median imputation, and validates calculated totals.
2. **Database Integration:** Connects to a MySQL instance on port 3306 and writes the cleaned DataFrame to a relational `restaurant_sales` table.
3. **Exploratory Data Analysis (EDA):** Uses SQLAlchemy's `text()` wrapper to execute native SQL queries against the database for aggregations and trend analysis.
4. **Data Visualization:** Generates clean, minimalistic line and bar charts to present actionable business intelligence.

## How to Run
1. Clone the repository.
2. Ensure MySQL is running locally on port 3306 with a database named `firstdb`.
3. Install dependencies: `pip install pandas sqlalchemy mysql-connector-python matplotlib seaborn`
4. Run all cells in `flamegrill.ipynb` and enter your MySQL password when prompted.