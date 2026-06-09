# Heart Disease Prediction with Machine Learning

A machine learning project that predicts the presence of heart disease in patients based on clinical measurements, using the UCI Cleveland Heart Disease dataset. Built in Python with scikit-learn.

## Project Overview

This project builds and evaluates a logistic regression model to predict whether a patient has heart disease based on 13 clinical features (age, sex, chest pain type, cholesterol, blood pressure, and more).

The workflow covers:
- Exploratory data analysis and visualization
- Feature scaling and train/test splitting
- Training a logistic regression classifier
- Evaluating performance with accuracy, precision, recall, and a confusion matrix

## Dataset

The UCI Cleveland Heart Disease dataset contains records for 297 patients with 13 clinical features and a binary target (1 = heart disease present, 0 = absent). The dataset is well balanced, with roughly 54% of patients having no disease and 46% with disease.

## Key Findings

- The logistic regression model achieved **88% accuracy** on the held-out test set.
- For disease cases specifically, the model achieved **88% recall**, correctly identifying 21 of 24 patients who actually had heart disease.
- The features most strongly correlated with heart disease were thalassemia type (thal), number of major vessels (ca), maximum heart rate (thalach, negatively correlated), exercise-induced angina (exang), and ST depression (oldpeak).

## Visualizations

### Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## Methods & Tools

- **Language:** Python
- **Key libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn
- **Model:** Logistic Regression
- **Techniques:** exploratory data analysis, feature scaling, train/test split, classification metrics

## Repository Contents

- `heart_disease_analysis.ipynb` — full analysis notebook
- `correlation_heatmap.png` — feature correlation heatmap
- `confusion_matrix.png` — model performance confusion matrix
- `README.md` — this file

## Author

Zana Doski — Master's student in Biostatistics

## Note

This analysis is for educational and portfolio purposes, using a publicly available dataset.