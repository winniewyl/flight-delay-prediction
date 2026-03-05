# Flight Delay Prediction

Predicting US domestic flight delays (≥15 minutes) using Apache Spark MLlib on Databricks.

## Dataset

Source: [Kaggle - Flight Delay Dataset 2018–2022](https://www.kaggle.com/datasets/robikscube/flight-delay-dataset-20182022)

The notebook downloads the dataset directly via the Kaggle API. Before running, add your Kaggle credentials to Databricks:

1. Go to kaggle.com → Account → Create New Token → download `kaggle.json`
2. In Databricks, run:
```python
import os
os.environ["KAGGLE_USERNAME"] = "your_kaggle_username"
os.environ["KAGGLE_KEY"] = "your_kaggle_api_key"
```

## Requirements

- Databricks workspace with serverless compute
- Unity Catalog enabled
- Create the following volume before running:
```
CREATE VOLUME flight_project.flight_delay.raw_data;
```

## How to Run

1. Import `MGMT59000_Flight_Delay_Prediction.ipynb` into your Databricks workspace via File → Import
2. Attach to a cluster running Spark 3.x
3. Run all cells from top to bottom

## Project Structure

The notebook covers 6 phases: data ingestion, preprocessing, EDA, modeling (Logistic Regression, Random Forest, GBT), MLOps with MLflow, and business insights.
