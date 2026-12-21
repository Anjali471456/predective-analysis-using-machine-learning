# predective-analysis-using-machine-learning
machine working was handled by software
# Predictive Maintenance Using Machine Learning

### An Intelligent Industrial Machine Failure Prediction and Explainable AI System

## 1. Project Overview

Predictive Maintenance Using Machine Learning is an intelligent software application designed to predict potential industrial machine failures using machine sensor data.

The system analyses machine operating parameters such as air temperature, process temperature, rotational speed, torque and tool wear to estimate the probability of machine failure.

It uses a Random Forest classification model to generate predictions and SHAP (SHapley Additive exPlanations) to explain the factors influencing individual predictions.

The project includes a React-based frontend, FastAPI backend, SQLite database and a Python-based IoT sensor simulator.

The main objective is to help identify potential machine failure risks early and support data-driven maintenance decisions.

## 2. Problem Statement

Unexpected industrial machine failures can cause production interruptions, increased maintenance costs and operational difficulties.

Traditional maintenance approaches often depend on fixed schedules or manual inspections, which may not identify every potential failure in advance.

This project addresses the problem by developing a machine learning-based system that analyses machine sensor readings, estimates failure risk and provides understandable explanations for its predictions.

## 3. Project Objectives

- Analyse industrial machine sensor data.
- Preprocess data and perform feature engineering.
- Train and compare multiple machine learning algorithms.
- Predict machine failure probability.
- Explain predictions using SHAP.
- Develop an interactive web application.
- Store prediction records and provide historical analytics.
- Demonstrate automated sensor-data communication using an IoT simulator.

## 4. Technologies Used

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP |
| Backend Framework | FastAPI |
| Frontend | React.js, Vite |
| Database | SQLite |
| Data Processing | Pandas, NumPy |
| Data Visualisation | Chart.js |
| API Testing | Pytest, FastAPI TestClient |
| IoT Demonstration | Python Sensor Simulator |

## 5. Dataset Description

**Dataset:** AI4I 2020 Predictive Maintenance Dataset

The project uses the AI4I 2020 dataset, which contains industrial machine operating measurements and failure information.

### Dataset statistics

| Parameter | Value |
|---|---:|
| Total records | 10,000 |
| Normal records | 9,661 |
| Failure records | 339 |
| Failure percentage | 3.39% |
| Training records | 8,000 |
| Testing records | 2,000 |
| Missing values after loading | 0 |

### Input parameters

- Machine type
- Air temperature
- Process temperature
- Rotational speed (RPM)
- Torque
- Tool wear

## 6. Data Preprocessing and Feature Engineering

The dataset is inspected and prepared before training.

The project uses stratified sampling to divide the dataset into 80% training data and 20% testing data.

Three additional features are engineered:

**1. Temperature Difference**

Temperature Difference = Process Temperature − Air Temperature

**2. Power Calculation**

Power (W) = Torque × RPM × 2π / 60

**3. Strain Indicator**

Strain Indicator = Tool Wear × Torque

The final model uses nine input features, including the original sensor parameters and engineered features.

## 7. Machine Learning Algorithms

Three machine learning algorithms were evaluated:

### Random Forest Classifier
An ensemble learning algorithm that combines multiple decision trees to perform classification.

### Logistic Regression
A classification algorithm used as a baseline model for comparison.

### XGBoost Classifier
A gradient-boosting algorithm that builds decision trees sequentially to improve predictive performance.

**Selected production model:** Random Forest Classifier.

### Model configuration

- Number of estimators: 300
- Minimum samples per leaf: 2
- Class weighting: balanced_subsample
- Random state: 42
- Cross-validation: 5-fold StratifiedKFold
- Tuned decision threshold: Approximately 0.409

## 8. Model Performance

The selected Random Forest model achieved the following results on the held-out test dataset using the tuned decision threshold.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 99.20% |
| Precision | 93.33% |
| Recall | 82.35% |
| F1-score | 87.50% |
| ROC-AUC | 0.9702 |

### Confusion Matrix

| | Predicted Normal | Predicted Failure |
|---|---:|---:|
| Actual Normal | 1928 | 4 |
| Actual Failure | 12 | 56 |

### Precision-Recall AUC Comparison

| Algorithm | PR-AUC |
|---|---:|
| Random Forest | 0.8709 |
| Logistic Regression | 0.4433 |
| XGBoost | 0.8896 |

Random Forest was selected for the deployed application based on the project's chosen operating-point performance and evaluation criteria.

## 9. Explainable AI Using SHAP

The project integrates SHAP (SHapley Add
