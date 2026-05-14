# PySpark Databricks Data Pipeline



## Overview



This project demonstrates a simple data pipeline built with PySpark in Databricks Free Edition.



The goal is to simulate a real-world data engineering workflow using raw sales data, transforming it into a clean and structured analytical dataset.



The pipeline covers data ingestion, schema validation, data quality checks, feature creation, analytical aggregations, Delta table storage, and SQL queries inside Databricks.



## Business Problem



A retail company needs to transform raw sales transactions into a reliable analytical dataset that can support business analysis.



The main objective is to answer questions such as:



\- Which product category generated the highest revenue?

\- Which payment method generated the highest revenue?

\- Which state had the highest sales revenue?



## Dataset



The dataset is a synthetic sales dataset created for learning purposes.



Main columns:



\- order\_id

\- order\_date

\- customer\_id

\- product\_category

\- product\_name

\- quantity

\- unit\_price

\- payment\_method

\- city

\- state



A new column was created during the pipeline:



\- total\_sales = quantity \* unit\_price



## Technologies Used



\- Databricks Free Edition

\- PySpark

\- Spark DataFrames

\- Delta Lake

\- SQL

\- Python

\- Jupyter Notebook



## Pipeline Steps



1\. Loaded raw CSV data into Databricks

2\. Read the data using PySpark

3\. Validated schema, rows and columns

4\. Created the `total\_sales` column

5\. Generated analytical aggregations by:

&#x20;  - product category

&#x20;  - payment method

&#x20;  - state

6\. Checked null values

7\. Checked duplicated records

8\. Created a final curated DataFrame

9\. Saved the final dataset as a managed Delta table

10\. Queried the processed data using SQL



## Main Results



### Revenue by Product Category



| Product Category | Total Revenue |

|---|---:|

| Electronics | 11640 |

| Home | 3000 |

| Office | 2590 |



### Revenue by Payment Method



| Payment Method | Total Revenue |

|---|---:|

| Credit Card | 12650 |

| Pix | 2310 |

| Boleto | 1820 |

| Debit Card | 450 |



### Revenue by State



| State | Total Revenue |

|---|---:|

| DF | 4960 |

| RJ | 3400 |

| PR | 3080 |

| RS | 1800 |

| SP | 1240 |

| GO | 910 |

| CE | 580 |

| BA | 570 |

| MG | 420 |

| PE | 270 |



## Project Structure



```text

pyspark-databricks-data-pipeline/

│

├── data/

│   ├── raw/

│   │   └── sales\_raw.csv

│   └── processed/

│

├── notebooks/

│   └── 01\_pyspark\_databricks\_pipeline.ipynb

│

├── images/

│

└── README.md

