# TASK -3 :Linear-Regression
# House Price Prediction Using Linear Regression

## Project Overview

This project implements Simple and Multiple Linear Regression to predict house prices using Python and Scikit-learn.

The House Price Prediction dataset is used to understand the relationship between house features and their prices. The project covers data exploration, preprocessing, model training, prediction, evaluation, and visualization.

## Objective

- Understand Simple and Multiple Linear Regression.
- Import and preprocess the dataset.
- Split the dataset into training and testing sets.
- Train a Linear Regression model using Scikit-learn.
- Evaluate model performance using MAE, MSE, and R².
- Visualize the regression line.
- Interpret model coefficients.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset Information

- Dataset: House Price Prediction
- Total Records: 545
- Total Columns: 14
- Target Variable: Price
- Input Features: 13

### Features Used

- Area
- Bedrooms
- Bathrooms
- Stories
- Mainroad
- Guestroom
- Basement
- Hotwaterheating
- Airconditioning
- Parking
- Prefarea
- Furnishing Status

## Project Workflow

### 1. Data Loading and Exploration

Loaded the Housing.csv dataset from a ZIP file using Pandas and explored the dataset using:

- head()
- shape
- info()
- isnull().sum()
- duplicated().sum()

No missing values or duplicate records were found.

### 2. Data Preprocessing

- Separated independent variables (X) and dependent variable (y).
- Used the existing encoded categorical features.
- Used 13 input features to predict house prices.

### 3. Train-Test Split

Divided the dataset into:

- 80% Training Data
- 20% Testing Data

Used train_test_split() from Scikit-learn with random_state=42.

### 4. Model Training

Implemented Multiple Linear Regression using:

LinearRegression()

Trained the model using the training dataset and generated predictions using the testing dataset.

Also implemented Simple Linear Regression using Area as the single input feature to visualize the regression line.

### 5. Model Evaluation

Evaluated the Multiple Linear Regression model using:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 970043.40 |
| Mean Squared Error (MSE) | 1754318687330.66 |
| R² Score | 0.6529 |

### 6. Visualization

Created a regression plot showing:

- Actual house prices
- Predicted regression line
- Relationship between house area and house price

### 7. Coefficient Interpretation

The model coefficients indicate the relationship between individual house features and predicted house prices.

Positive coefficients indicate positive relationships, while negative coefficients indicate negative relationships, keeping other features constant.

Area, bathrooms, air conditioning, and preferred-area location have relatively large positive coefficients.

The furnishing status coefficients are negative compared with the furnished baseline category.

## Results and Conclusion

The Multiple Linear Regression model achieved an R² score of approximately 65.29%.

This indicates that the model explains approximately 65.29% of the variation in house prices in the testing dataset.

Through this project, I gained practical experience in data preprocessing, regression modelling, prediction, model evaluation, data visualization, and coefficient interpretation.

## Learning Outcomes

- Understanding Simple and Multiple Linear Regression.
- Working with Pandas and Scikit-learn.
- Training and testing machine learning models.
- Evaluating regression model performance.
- Visualizing relationships using Matplotlib.
- Interpreting regression coefficients.

## Author

**Nandini Pandigunta**

GitHub: https://github.com/pandiguntanandinireddy12
