# Ames House Price Prediction

A machine learning project focused on predicting residential housing prices using the Ames Housing dataset. The project includes data preprocessing, feature handling, model training, and performance evaluation using regression techniques.

## Overview

This project explores regression-based approaches to predict house sale prices based on structured tabular data. The workflow includes:

- Data loading and inspection
- Handling missing values
- Feature preprocessing
- Model training and evaluation
- Performance comparison between different regression models

The objective is to evaluate model performance using Root Mean Squared Error (RMSE).

## Dataset

- Dataset: Ames Housing Dataset
- Contains numerical and categorical features describing residential homes
- Target variable: `SalePrice`

## Data Processing

- Inspected and cleaned missing values
- Encoded categorical variables
- Structured feature matrix for model training
- Separated training and testing datasets

## Models Implemented

- Linear Regression
- Random Forest Regressor
- GridSearch for hyperparameter tuning (Random Forest)

## Evaluation Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Model performance was compared to determine which regression approach achieved better predictive accuracy.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Key Concepts Demonstrated

- Supervised learning (regression)
- Feature preprocessing and encoding
- Model comparison
- Hyperparameter tuning
- Performance evaluation

## Repository Structure

- `model_training.ipynb` – Main notebook containing preprocessing, training, and evaluation
- `train.csv`, `test.csv` – Dataset files
- `data_description.txt` – Feature descriptions

## Notes

This project demonstrates structured machine learning workflow design, including preprocessing, model experimentation, and evaluation.
