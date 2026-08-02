# Apache Spark Big Data Analytics Assignment

## Course Information

- **Course:** Big Data Analytics (DS-313)
- **Assignment:** Assignment 2 – Apache Spark
- **Platform:** Google Colab
- **Programming Language:** Python
- **Framework:** Apache Spark 4.0.3

---

## Project Title

Analysis of NYC Yellow Taxi Trip Dataset Using Apache Spark

---

## Project Description

This project demonstrates the use of Apache Spark for analyzing a large-scale taxi trip dataset. The assignment includes data loading, exploratory data analysis (EDA), data cleaning, Spark transformations, Spark SQL queries, window functions, performance optimization, and Spark UI analysis. The implementation was carried out using Google Colab with Apache Spark.

---

## Dataset

- **Dataset:** NYC Yellow Taxi Trip Dataset (January 2024)
- **Format:** Parquet
- **Records:** 2,964,624
- **Columns:** 19

---

## Project Structure

```
Assignment2/
│
├── notebook.ipynb
├── report.pdf
├── README.md
├── execution_log.txt
│
├── output/
│   ├── query1.csv
│   ├── query2.csv ......
│   └── query10.csv
│
└── screenshots/
    ├── spark_version.png
    ├── schema.png
    ├── sample_data.png
    ├── transformations.png
    ├── sql_queries.png
    ├── window_functions.png
    ├── performance.png
    ├── jobs.png
    ├── stages.png
    ├── storage.png
    └── executors.png
```

---

## Features Implemented

- Environment Setup
- Dataset Loading
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Spark DataFrame Transformations
- Spark SQL Queries
- Window Functions
- Performance Optimization
- Spark UI Analysis

---

## Spark Transformations Used

- filter()
- select()
- withColumn()
- orderBy()
- drop()
- distinct()
- groupBy()
- alias()
- repartition()
- join()

---

## Spark SQL Queries

The following SQL queries were implemented:

1. Total number of trips
2. Top 10 longest trips
3. Top pickup locations
4. Average fare by payment type
5. Peak pickup hour
6. Trips longer than 20 miles
7. Monthly revenue
8. Average trip distance by vendor
9. Average tip amount
10. Highest fare trips

---

## Window Functions

- row_number()
- rank()
- dense_rank()

---

## Performance Optimization

The following optimization techniques were demonstrated:

- DataFrame Caching
- Repartitioning
- Explain Execution Plan
- Spark UI Monitoring

---

## Output Files

The generated output files are stored in the **output/** directory.

- query1.csv
- query2.csv
- query3.csv
- query4.csv
- query5.csv
- query6.csv
- query7.csv
- query8.csv
- query9.csv
- query10.csv

---

## Execution Log

The execution details are available in:

```
execution_log.txt
```

---

## Software Requirements

- Google Colab
- Python 3.12
- Apache Spark 4.0.3
- Java OpenJDK 17

---

## How to Run

1. Open the notebook in Google Colab.
2. Install and configure Apache Spark.
3. Mount Google Drive (if required).
4. Load the NYC Yellow Taxi dataset.
5. Execute all notebook cells sequentially.
6. Verify the generated CSV output files.
7. Capture Spark UI screenshots.
8. Generate the final report.

---

## Results

The project successfully analyzed approximately **2.96 million taxi trip records** using Apache Spark. Data cleaning, transformations, SQL queries, window functions, and performance optimization techniques were successfully implemented. Spark UI analysis confirmed successful execution of jobs, stages, and shuffle operations.

---

## Author

**Name:** Tuba Jameel

**Registration No.:** 231980002
**Course:** Big Data Analytics (DS-313)
