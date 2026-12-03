# Scalable Spark-Based Analytics for Battery Energy Storage Systems

### Short-Term Rack-Level Voltage Spread Forecasting Using Deep Learning

## Project Overview

This project develops a data-driven time-series forecasting workflow for analysing operational data from a Battery Energy Storage System (BESS). Using Apache Spark for large-scale data preprocessing, feature engineering and data preparation, the framework predicts future voltage spread across nine individual battery racks.

The forecasting task uses the most recent 60 observations (30 minutes of historical data) to predict rack-level voltage spread five minutes into the future.

The project focuses specifically on voltage spread forecasting as an indicator of cell-voltage dispersion within a battery rack. It does not directly predict battery failure, State of Health (SOH), or Remaining Useful Life (RUL).

## Dataset

**Dataset:** [A Multi-Agent AI Framework for Explainable Battery System Maintenance](https://zenodo.org/records/20094787)

The dataset contains operational battery system measurements stored in MATLAB `.mat` files.

The processed forecasting dataset contains rack-level voltage spread observations and corresponding future forecasting targets.

## Technology Stack

- Python
- Apache Spark / PySpark
- Jupyter Notebook
- Pandas and NumPy
- PyTorch
- Scikit-learn
- Matplotlib and Seaborn

## Forecasting Models

The project implements and compares six deep learning architectures:

1. Temporal Convolutional Network (TCN)
2. Neural Basis Expansion Analysis for Time Series (N-BEATS)
3. Patch Time-Series Transformer (PatchTST)
4. CNN-BiGRU-Attention
5. Neural Hierarchical Interpolation for Time Series (N-HiTS)
6. CNN-BiLSTM-Attention

A Random Forest model is also used as a baseline for comparison.

## Methodology

The overall workflow consists of:

1. MATLAB dataset extraction and preprocessing.
2. Timestamp processing and rack-level voltage spread calculation.
3. Resampling into regular 30-second observations.
4. Construction of historical input windows and five-minute-ahead forecasting targets.
5. Chronological training, validation and testing.
6. Spark-based data processing, partitioning and caching.
7. Independent model training for all nine battery racks.
8. Model evaluation using regression metrics and visual analysis.

## Evaluation Metrics

The forecasting models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- Additional error and residual analysis metrics

## Key Objectives

- Apply Apache Spark to operational battery time-series data.
- Develop a consistent forecasting pipeline for nine battery racks.
- Compare different deep learning architectures for short-term voltage spread prediction.
- Examine Spark execution behaviour, partitioning and caching.
- Analyse model performance through evaluation metrics and visualisations.

## Contributors

Sai Preeti, Dishi, Josheni

## Academic Project

Big Data Analytics (BDA) – Academic Project.
