# House Price Prediction using Linear Regression

## Project Overview
This project focuses on predicting house prices using Machine Learning.
Linear Regression is used to understand the relationship between
housing features and property prices.

## Objective
To build and evaluate a machine learning model that predicts house
prices based on various property features.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset Loading
2. Exploratory Data Analysis
3. Data Cleaning and Preprocessing
4. Handling Missing Values
5. Categorical Feature Encoding
6. Correlation Analysis
7. Feature Selection
8. Train-Test Split
9. Linear Regression Model Training
10. Model Evaluation
11. Ridge Regression Comparison

## Evaluation Metrics
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Visualizations
- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted Prices
- Residual Plot
- Feature Coefficient Analysis
- Model Performance Comparison

## Project Structure
- data/ – Dataset
- notebooks/ – Jupyter Notebook
- outputs/ – Graphs, predictions, and model files

## Conclusion
The project demonstrates an end-to-end machine learning workflow
for house price prediction using Linear Regression and Ridge Regression.

## Model Results

| Metric | Linear Regression |
|---|---:|
| MSE | Calculated during execution |
| RMSE | Calculated during execution |
| R² Score | 0.6529 |

## Model Comparison

| Model | R² Score |
|---|---:|
| Linear Regression | 0.6529 |
| Ridge Regression | 0.6528 |

Linear Regression performed slightly better than Ridge Regression.

## Model Evaluation Results

### Linear Regression

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1754318687330.66 |
| Root Mean Squared Error (RMSE) | 1324506.96 |
| R² Score | 0.6529 |

### Ridge Regression

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1754839327446.81 |
| Root Mean Squared Error (RMSE) | 1324703.49 |
| R² Score | 0.6528 |

### Model Comparison

Linear Regression performed slightly better than Ridge Regression on the test dataset, achieving a higher R² score and lower error values.

The Linear Regression model explains approximately 65.29% of the variation in house prices.