# Big Mart Sales Prediction

## Problem Statement
Big Mart wants to predict the sales of products across its outlets to plan 
inventory efficiently and make data-driven business decisions.

## Dataset
- Training samples: 8523
- Features: 11 (Item weight, fat content, visibility, MRP, outlet type, etc.)
- Target Variable: Item_Outlet_Sales

## What Was Done
- Handled missing values using mean and mode imputation
- Feature Engineering: Created Outlet_Age and Item_Category columns
- Fixed inconsistent labels in Item_Fat_Content
- Fixed zero visibility values using group mean
- Compared 5 ML models: Linear Regression, Ridge, Random Forest, 
  Gradient Boosting, XGBoost
- Hyperparameter tuning using GridSearchCV with 5-fold cross validation
- Feature importance analysis to identify key sales drivers

## Models Compared
| Model | R² Score |
|-------|----------|
| Linear Regression | baseline |
| Ridge Regression | - |
| Random Forest | - |
| Gradient Boosting | - |
| XGBoost (Tuned) | best |

## Tech Stack
Python | Pandas | NumPy | Scikit-learn | XGBoost | Matplotlib | Seaborn | Google Colab

## How to Run
1. Open `Big_mart_sales_Model.ipynb` in Google Colab
2. Upload `Train.csv` and `Test.csv` to Colab session
3. Run all cells from top to bottom

## Author
Gouri Rewanwar 
