#  NFL Player Tracking & Movement Prediction

An end-to-end Data Engineering and Machine Learning project based on the **NFL Big Data Bowl 2026 Prediction** Kaggle competition.

The goal is to build a data lakehouse architecture to process NFL player tracking data, engineer spatial and movement-related features, and train machine learning models to predict target player coordinates.

##  Project Overview

This project explores how Data Engineering and Machine Learning can be applied to professional football analytics.

Using NFL player tracking data, the project implements a Medallion Architecture (Bronze, Silver, Gold) on **Azure Databricks**, preparing structured datasets for descriptive analysis and predictive modeling.

##  Architecture

The project follows a Medallion Lakehouse architecture:

| Layer | Description |
|---|---|
| **Bronze** | Raw CSV data ingestion and organization from Kaggle into Azure Data Lake Storage Gen2. |
| **Silver** | Data cleaning, schema standardization, metric unit conversion, and Delta Lake storage. |
| **Gold** | Feature engineering, aggregation of player movement statistics, and preparation of target variables for machine learning. |

##  Technologies & Tools

- **Cloud:** Microsoft Azure, Azure Data Lake Storage Gen2
- **Data Engineering:** Databricks, Apache Spark, PySpark
- **Storage:** Delta Lake
- **Machine Learning:** Spark MLlib
- **Experiment Tracking:** MLflow
- **Programming Language:** Python
- **Data Visualization:** Matplotlib

##  Project Structure

```text
nfl-player-tracking-ml/
│
├── notebooks/
│   ├── 01_nfl_bronze_silver_eda.dbc
│   └── 02_nfl_gold_ml_models.dbc
│
├── README.md
└── .gitignore
```

## 🔄 Data Pipeline

### 1. Bronze – Data Ingestion

- Download NFL Big Data Bowl 2026 datasets from Kaggle.
- Organize raw CSV files into structured directories.
- Separate input, output, test, and evaluation datasets.
- Standardize dataset schemas for consistent processing.

### 2. Silver – Data Transformation & EDA

- Process tracking data using PySpark.
- Convert spatial coordinates from yards to meters.
- Convert speed and acceleration into metric units.
- Store transformed datasets in Delta Lake format.
- Perform descriptive analysis to explore player movement patterns.

Key metrics analyzed:
- Average and maximum player speed.
- Average acceleration.
- Movement patterns by player position.
- Weekly movement trends.
- Player and game statistics.

### 3. Gold – Feature Engineering & Machine Learning

Create aggregated features from player tracking data, including:

- Average speed (`avg_speed_mps`).
- Speed standard deviation (`std_speed_mps`).
- Average acceleration (`avg_acc_mps2`).
- Acceleration standard deviation (`std_acc_mps2`).
- Number of tracking points (`num_tracking_points`).
- Target spatial coordinates (`target_x_m`, `target_y_m`).

The resulting dataset is stored in Delta Lake and prepared for predictive modeling.

### 4. Predictive Modeling

Two regression approaches are implemented using Spark MLlib:

- **Random Forest Regressor**
- **Gradient Boosted Trees (GBT Regressor)**

The models are trained to estimate target X and Y coordinates independently.

Model evaluation includes:
- RMSE (Root Mean Squared Error).
- R² (Coefficient of Determination).
- Euclidean RMSE for overall spatial error comparison.

### 5. Experiment Tracking – MLflow

MLflow is used to:
- Track machine learning experiments.
- Log model parameters and evaluation metrics.
- Compare model performance.
- Register trained model artifacts.

##  Evaluation

The models are compared using their Euclidean RMSE, expressed in meters, to measure spatial prediction error.

The model with the lowest Euclidean RMSE is selected for further analysis.

##  Dataset

**NFL Big Data Bowl 2026 – Prediction**

[Kaggle Competition Dataset](https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-prediction/overview)

The project currently implements the processing pipeline using the 2023 season data.

##  Project Goals

This project aims to demonstrate practical skills in:

- Building cloud-based data lakehouse architectures.
- Developing scalable ETL pipelines with Apache Spark.
- Applying data transformation and feature engineering techniques.
- Developing predictive models using distributed machine learning.
- Tracking experiments and managing model artifacts with MLflow.

---

**Project developed as part of Data Science coursework, exploring the intersection of Data Engineering, Cloud Computing, and Machine Learning in sports analytics.**
