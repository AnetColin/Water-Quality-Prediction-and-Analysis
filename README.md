# Water Quality Prediction and Analysis

## Project Overview

Water Quality Prediction and Analysis is a Machine Learning classification project developed as part of the VOIS AICTE Batch 2 (2026–2027) internship programme.

The project uses water quality measurements to predict whether a water sample is classified as potable (1) or non-potable (0).

## Problem Statement

Water quality depends on several chemical and physical properties. This project explores how machine learning algorithms can analyze these measurements and classify water samples based on their recorded potability labels.

## Dataset

The dataset contains 3,276 water samples and 10 columns, including nine input features and one target variable.

### Features

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

**Target:** Potability (0 = Non-Potable, 1 = Potable)

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Data Visualization
5. Machine Learning Model Training
6. Model Evaluation
7. Hyperparameter Tuning
8. Feature Importance Analysis
9. Sample Water Quality Prediction

## Machine Learning Algorithms

- Logistic Regression
- Decision Tree
- Random Forest

## Model Performance

The Tuned Random Forest achieved the following results on the test dataset:

| Metric | Score |
|---|---:|
| Accuracy | 67.84% |
| Precision | 63.64% |
| Recall | 41.02% |
| F1-score | 49.88% |

The Tuned Random Forest achieved the highest test F1-score among the five evaluated models.

## Results

The project compares different classification algorithms and investigates the importance of individual water quality measurements in predicting potability.

## Limitations

- The dataset contains missing values.
- The target classes are imbalanced.
- Model predictions are not perfectly accurate.
- The dataset may not represent all real-world water sources and contaminants.

**Disclaimer:** This project is intended for educational purposes and preliminary data analysis. Machine learning predictions cannot certify drinking-water safety or replace official laboratory testing.

## Repository Structure

- `dataset/` – Dataset used in the project
- `notebooks/` – Jupyter Notebook containing the complete implementation
- `models/` – Saved machine learning models
- `results/` – Model comparison and feature importance results
- `requirements.txt` – Project dependencies

## Internship Programme

VOIS AICTE Batch 2 (2026–2027)

## Author

Anet Colin Rockey