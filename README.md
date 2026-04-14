# AI-Powered Predictive Maintenance System for IoT Devices

A beginner-friendly, industry-style machine learning project that simulates IoT sensor monitoring and predicts whether an industrial device is likely to fail.

## Overview
This project demonstrates how predictive maintenance works using simulated IoT device data. It follows a realistic workflow:
- collect sensor readings
- clean and preprocess data
- engineer predictive features
- train machine learning models
- predict failure risk
- generate alert-ready outputs
- visualize the results

## Why this project matters
Companies use predictive maintenance to detect early signs of equipment failure and reduce unplanned downtime. This project mirrors that workflow in a student-friendly way using a synthetic dataset.

## Tech Stack
- Python
- Pandas
- NumPy
- scikit-learn
- Matplotlib
- Joblib

## Features
- Synthetic industrial IoT sensor data generation
- Data cleaning and feature engineering
- Baseline Logistic Regression model
- Main Random Forest classifier
- Failure / no-failure prediction
- Saved visual outputs and reports
- GitHub-ready folder structure

## Folder Structure
```text
AI-Predictive-Maintenance-IoT/
│
├── data/
├── notebooks/
├── src/
├── models/
├── outputs/
├── images/
├── docs/
├── README.md
├── requirements.txt
├── .gitignore
└── main.py
```

## Installation
### Windows
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### Mac/Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

## How it works
1. Generate or load synthetic IoT sensor data
2. Clean missing values and duplicates
3. Create engineered condition-based features
4. Train machine learning models
5. Evaluate performance
6. Save model, metrics, plots, and sample prediction

## Outputs
The script saves:
- `outputs/dataset_preview.csv`
- `outputs/metrics.json`
- `outputs/classification_report.txt`
- `outputs/sample_prediction.json`
- `outputs/failure_distribution.png`
- `outputs/sensor_trends.png`
- `outputs/confusion_matrix.png`
- `outputs/feature_importance.png`

## Suggested Repository Names
- AI-Predictive-Maintenance-IoT
- predictive-maintenance-iot-ml
- iot-failure-prediction-system

## Suggested Resume / Interview Line
Built an AI-powered predictive maintenance system that simulates industrial IoT sensor data, engineers condition-based features, trains machine learning models for failure prediction, and generates alert-ready analytics.

## Notes
This repository uses synthetic data so it can run fully offline and still demonstrate a realistic predictive maintenance workflow for student portfolios.
