# NYC Yellow Taxi Trip Analysis with Apache Spark

## Overview
This project analyzes New York City Yellow Taxi trip records using **Apache Spark (PySpark)**.  
The objective is to perform multiple analytical studies on large-scale trip data, evaluate execution performance, and assess scalability when increasing the number of CPU cores.

The project was developed as part of a Big Data / Distributed Computing assignment and demonstrates the use of **RDDs, DataFrames, and Spark SQL** within a single analytical workflow.

---

## Dataset
The analysis is based on **NYC Yellow Taxi Trip Records**, provided by the NYC Taxi and Limousine Commission (TLC).

- File used: `yellow_tripdata_2025-01.parquet`
- Size: ~59 MB
- Format: Parquet

The dataset includes detailed information on taxi trips, such as:
- Pickup and drop-off timestamps
- Pickup and drop-off taxi zones
- Trip distance
- Passenger count
- Fare components and total amount
- Payment type and tips

A detailed description of all variables can be found in the official **Data Dictionary – Yellow Taxi Trip Records** provided by the NYC TLC.  [oai_citation:1‡data_dictionary_trip_records_yellow.pdf](sediment://file_00000000576071f79b0ed4e8216c5bcb)

More information about the dataset is available at:  
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

---

## Studies Performed
At least three analytical studies are carried out on the dataset:

### 1. Average Taxi Speed by Hour
- Computation of trip duration using pickup and drop-off timestamps
- Estimation of average taxi speed (miles per hour)
- Aggregation by pickup hour to analyze traffic patterns throughout the day

### 2. Most Common Taxi Trips (Full Spark API)
This study explicitly uses **all components of Spark’s API**:
- **RDDs** for low-level transformations
- **DataFrames** for structured aggregations
- **Spark SQL** for declarative querying

The goal is to identify the most frequent pickup–dropoff zone pairs and compare results obtained with each API.

### 3. Financial Analysis
- Analysis of fare-related variables such as total amount, tip amount, and payment type
- Study of passenger behavior and revenue patterns
- Aggregations by time and payment method

---

## Performance and Scalability Analysis
The project includes a performance evaluation focused on:

- Execution time of Spark jobs
- Amount of data processed
- Speedup obtained by increasing the number of CPU cores

The same workload is executed with different Spark configurations (varying the number of local cores), and execution times are compared to assess scalability and parallel efficiency.

---

## Technologies Used
- **Apache Spark**
- **PySpark**
- Spark SQL
- Python
- Parquet data format


## How to Run
1. Ensure Apache Spark and PySpark are correctly installed.
2. Place the parquet file in the project directory.
3. Launch the notebook:
   ```bash
   jupyter notebook Assignment_final.ipynb
