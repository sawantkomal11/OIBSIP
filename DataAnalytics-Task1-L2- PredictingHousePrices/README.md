# Predicting House Prices with Linear Regression

## Project Overview
This project focuses on predicting house prices using Machine Learning techniques. Linear Regression is used to understand the relationship between various housing features and property prices. Ridge Regression is also implemented to compare model performance.

## Dataset
The project uses the **Housing Dataset**, containing information about residential properties and their features.

Dataset file: `Housing.csv`

## Technologies Used
- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Project Structure
```text
DataAnalytics-Task1-L2- PredictingHousePrices/
├── data/
│   └── Housing.csv
├── notebooks/
│   └── KomalKishorSawant_Task1.ipynb
├── outputs/
│   ├── actual_vs_predicted.png
│   ├── correlation_heatmap.png
│   ├── feature_coefficients.csv
│   ├── feature_coefficients.png
│   ├── house_price_distribution.png
│   ├── house_price_model.pkl
│   ├── house_price_predictions.csv
│   ├── model_comparison.csv
│   ├── model_comparison.png
│   ├── price_comparison.png
│   └── residual_plot.png
├── demo/
│   └── Task1_Live_Demo.mp4
└── README.md
```

## Analysis Performed
1. Dataset loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Missing value and duplicate checking
5. Numerical and categorical feature identification
6. Correlation analysis
7. Feature selection
8. Categorical feature encoding using One-Hot Encoding
9. Train-test splitting (80:20)
10. Linear Regression model training
11. Model evaluation using MSE, RMSE, and R² Score
12. Actual vs Predicted price analysis
13. Residual analysis
14. Feature coefficient analysis
15. Ridge Regression implementation and model comparison

## Key Findings
- The dataset contains 545 records and 13 columns.
- No missing values or duplicate records were found.
- Categorical features were converted into numerical format using One-Hot Encoding.
- The dataset was divided into 80% training data and 20% testing data.
- Linear Regression achieved an R² score of 0.6529.
- Ridge Regression achieved an R² score of 0.6528.
- Linear Regression performed slightly better than Ridge Regression on the test dataset.

## Model Evaluation Results

| Evaluation Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| Mean Squared Error (MSE) | 1754318687330.66 | 1754839327446.81 |
| Root Mean Squared Error (RMSE) | 1324506.96 | 1324703.49 |
| R² Score | 0.6529 | 0.6528 |

## Visualizations
- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted Prices
- Residual Plot
- Feature Coefficient Analysis
- Price Comparison
- Model Performance Comparison

## Conclusion
This project provided practical experience in data preprocessing, exploratory data analysis, feature selection, and machine learning model development using Python. Linear Regression successfully explained approximately 65.29% of the variation in house prices. The comparison with Ridge Regression helped evaluate the performance of two regression techniques.

## Live Demo

https://github.com/user-attachments/assets/7f87fc98-f6af-46aa-9d91-8490b5934bef


## Author
**Komal Kishor Sawant**

Oasis Infobyte – Data Analytics Internship  
Level 2 – Task 1: Predicting House Prices with Linear Regression
