# Water Quality Prediction and Analysis Using Machine Learning

## Project Overview
The Water Quality Prediction and Analysis project uses machine learning techniques to predict whether water is potable (suitable for drinking) or non-potable based on its physical and chemical properties.

The project analyzes water quality parameters, performs data preprocessing and visualization, trains multiple classification models, and compares their performance to identify the best-performing model.

## Problem Statement
Water quality depends on several physical and chemical parameters. Analyzing these parameters manually can be challenging. This project aims to develop a machine learning-based system that predicts water potability using these parameters and supports preliminary water quality assessment.

## Objectives
- Analyze water quality data using exploratory data analysis.
- Handle missing values and prepare the dataset.
- Visualize relationships between water quality parameters.
- Develop machine learning classification models.
- Compare model performance using evaluation metrics.
- Identify important features influencing predictions.
- Demonstrate water potability prediction using a trained model.

## Dataset
**Dataset:** `water_potability.csv`

The dataset contains 3,276 records and 10 columns, including nine input features and one target variable.

### Input Features
- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

### Target Variable
- Potability: 0 – Non-potable, 1 – Potable

## Technologies Used
- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook / Anaconda
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Algorithms:** Logistic Regression, Decision Tree, Random Forest
- **Hyperparameter Tuning:** GridSearchCV
- **Model Saving:** Joblib

## Project Workflow
1. Dataset loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data preprocessing and missing-value handling
4. Data visualization
5. Train-test splitting
6. Machine learning model development
7. Model evaluation and comparison
8. Hyperparameter tuning
9. Feature importance analysis
10. Sample prediction

## Model Performance

The following results were obtained on the held-out test dataset:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 52.44% | 41.46% | 53.12% | 46.58% |
| Decision Tree | 59.45% | 47.97% | 46.09% | 47.01% |
| Random Forest | 67.38% | 69.44% | 29.30% | 41.21% |
| Tuned Decision Tree | 56.25% | 44.36% | 47.66% | 45.95% |
| Tuned Random Forest | **67.84%** | 63.64% | **41.02%** | **49.88%** |

The tuned Random Forest achieved the highest test accuracy and F1-score among the evaluated models.

## End Users
- Water treatment plants
- Environmental monitoring agencies
- Government water supply departments
- Researchers and scientists
- Educational institutions and students
- Water quality testing laboratories

## Future Scope
- Integration with real-time IoT water quality sensors.
- Development of a web or mobile application.
- Collection of larger and more diverse water quality datasets.
- Exploration of advanced machine learning and deep learning techniques.
- Integration of water quality reports and interactive dashboards.
- Development of recommendations for possible water treatment methods.

## Limitations
- The model's performance depends on the quality and size of the dataset.
- Missing values and class imbalance may affect prediction performance.
- Predictions are based on the parameters available in the dataset.
- The model is intended for preliminary analysis and educational purposes, not as a replacement for certified laboratory testing.

## Project Disclaimer
This project is developed for educational and machine learning demonstration purposes. Its predictions should not be used as the sole basis for determining whether water is safe for human consumption. Official water quality testing must be conducted by certified laboratories.

## Author
**Anet Colin Rockey**

## Internship
Developed as part of the **VOIS AICTE Internship Program – Batch 2 (2026–2027)**.
