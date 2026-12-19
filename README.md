# Superstore Sales Analysis and Prediction

## Project Overview

This project focuses on analyzing Superstore sales data using Python and Machine Learning to identify business trends, understand profitability, and predict sales.

The project was completed as part of my **Codomax Internship**. It includes Exploratory Data Analysis (EDA), data visualization, regression modelling, model evaluation, and business insights.

## Objectives

- Analyze sales and profit patterns.
- Identify top-performing product categories and regions.
- Understand the relationship between discounts and profitability.
- Build machine learning regression models to predict sales.
- Evaluate and compare different regression algorithms.
- Develop actionable business recommendations.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Excel / Dashboard

## Dataset

**Dataset:** Sample Superstore Dataset

The dataset contains 9,994 records and 21 columns, including:

- Order Date and Ship Date
- Customer Segment
- Region and State
- Product Category and Sub-Category
- Sales
- Quantity
- Discount
- Profit

## Exploratory Data Analysis (EDA)

The following analyses were performed:

1. Dataset inspection and data cleaning.
2. Sales distribution and outlier analysis.
3. Sales by category and sub-category.
4. Regional sales performance.
5. Yearly and monthly sales trends.
6. Profitability analysis.
7. Discount versus profit analysis.
8. Correlation analysis between numerical variables.

## Machine Learning Models

The target variable was **Sales**.

Four model experiments were performed:

1. Linear Regression
2. Random Forest Regression
3. Random Forest with Log Transformation
4. Tuned Random Forest Regression

Categorical variables were encoded using One-Hot Encoding.

### Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 226.36 | 693.34 | 0.1862 |
| Random Forest | 214.90 | 683.72 | 0.2086 |
| Random Forest (Log) | 179.51 | 707.43 | 0.1528 |
| Tuned Random Forest | 201.38 | 684.88 | 0.2059 |

**Final Model:** Original Random Forest Regressor.

It achieved the best overall RMSE and R² among the four experiments, although the log-transformed model achieved the lowest MAE.

## Key Business Findings

- Technology generated the highest sales among the three main categories.
- The West region recorded the highest sales.
- November recorded the highest aggregated monthly sales.
- Furniture generated comparatively low profit despite substantial revenue.
- Tables recorded the largest loss among sub-categories.
- Higher discount levels were generally associated with lower average profit.
- Random Forest performed slightly better than Linear Regression.

## Business Recommendations

- Review pricing and discount strategies to improve profitability.
- Investigate losses in the Tables and Bookcases sub-categories.
- Maintain inventory for high-performing product categories.
- Analyze regional demand to improve sales planning.
- Improve sales prediction by incorporating more detailed product-level information.

## Project Deliverables

- Python notebook containing data analysis and machine learning.
- Sales dashboard.
- Business findings and recommendations.

## Conclusion

This project provided practical experience in data analysis, visualization, machine learning, and business problem-solving.

It demonstrated how data-driven insights can help businesses understand sales performance, identify profitability challenges, and support better decisions.

## Author

**Data Science Internship Project – Codomax**

*Developed as part of my learning journey in Data Science and Machine Learning.*
