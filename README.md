# House Price Prediction – Machine Learning Internship Task 2

## Project Overview
This project predicts house prices using machine learning regression algorithms.

## Dataset
- Dataset: House Price Prediction
- Total original records: 4,600
- Records used after removing zero-price entries: 4,551
- Target variable: Price

## Data Preprocessing
- Removed records with zero house prices.
- Extracted sale year and sale month from the date.
- Created house age and renovation indicator features.
- Applied log transformation to price and selected area-related features.
- Used StandardScaler for numerical features.
- Used OneHotEncoder for categorical features.

## Machine Learning Models
Three regression models were trained and compared:
1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

## Model Evaluation

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 173306.99 | 87151.02 | 0.7981 |
| Random Forest | 222061.04 | 109429.62 | 0.6685 |
| Gradient Boosting | 231766.00 | 119588.97 | 0.6389 |

**Best Model:** Linear Regression

## Prediction Example
A sample house was given to the trained model.

**Predicted House Price:** $589,124.96

## Saved Model
The trained model is saved as:

`house_price_model.pkl`

## How to Run
1. Install Python and Jupyter Notebook.
2. Install the required libraries:
   `pip install pandas numpy matplotlib seaborn scikit-learn joblib`
3. Place the dataset ZIP file in the project folder.
4. Open the notebook in Jupyter Notebook.
5. Run all cells in order.
6. The notebook trains the models, compares their performance, and demonstrates a house-price prediction.
7. The saved model can be loaded using `joblib.load("house_price_model.pkl")`.

## Conclusion
Linear Regression achieved the best performance among the three tested models, with an R² score of approximately 79.81%. The project demonstrates data preprocessing, feature engineering, regression model comparison, residual analysis, and house-price prediction.