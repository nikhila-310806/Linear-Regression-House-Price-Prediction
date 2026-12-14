# Linear-Regression-House-Price-Prediction
Implementation of Simple and Multiple Linear Regression using the California Housing dataset. Includes data exploration, house price prediction, model evaluation using MAE, MSE, and R², and coefficient interpretation using Python and Scikit-learn.
# Linear Regression – House Price Prediction

## Project Overview

This project focuses on implementing Simple Linear Regression and Multiple Linear Regression to predict house prices using the California Housing dataset.

The project was completed as part of Task 3 of my AI & ML Internship. The main objective is to understand how linear regression works, train prediction models, evaluate their performance, and interpret model coefficients.

## Dataset Information

- **Dataset Name:** California Housing Dataset
- **Source:** Kaggle / Scikit-learn California Housing Dataset
- **Number of Records:** 20,640
- **Number of Input Features:** 8
- **Target Variable:** Price

The dataset contains information about different housing districts in California.

### Dataset Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | District population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |
| Price | Median house value (target) |

The target values represent house prices in units of $100,000.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Tasks Performed

### 1. Importing Libraries and Loading the Dataset

- Imported the required Python libraries.
- Loaded the California Housing dataset using Scikit-learn.
- Converted the dataset into a Pandas DataFrame.
- Added the target variable as the Price column.

### 2. Data Exploration

- Checked the dataset dimensions using shape.
- Examined column names and data types.
- Generated descriptive statistics using describe().
- Checked missing values.
- Checked duplicate records.

### 3. Data Visualization

- Created a histogram to understand the distribution of house prices.
- Visualized the target variable using Matplotlib.

### 4. Simple Linear Regression

- Selected MedInc (Median Income) as the independent variable.
- Selected Price as the dependent variable.
- Split the dataset into training and testing sets.
- Trained a Simple Linear Regression model using Scikit-learn.
- Generated predictions using the trained model.
- Plotted the regression line.

### 5. Simple Linear Regression Evaluation

Evaluated the model using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared (R²) Score

### 6. Multiple Linear Regression

- Used all eight input features to predict house prices.
- Split the dataset into training and testing sets.
- Trained a Multiple Linear Regression model.
- Generated predictions using the trained model.

### 7. Multiple Linear Regression Evaluation

Evaluated the model using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared (R²) Score

### 8. Coefficient Interpretation

- Extracted the coefficients of the trained model.
- Created a table showing the relationship between input features and predicted house prices.
- Examined the model intercept.

### 9. Model Comparison

Compared Simple Linear Regression and Multiple Linear Regression using MAE, MSE, and R² scores to understand their predictive performance.

## Project Structure

```text
Linear-Regression-House-Price-Prediction/
│
├── Linear_Regression.ipynb
├── california_housing.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Install the required libraries if they are not already available.
4. Load the California Housing dataset.
5. Run the notebook cells sequentially.
6. Observe the model predictions, evaluation metrics, and visualizations.

## Learning Outcomes

- Understood the fundamentals of Linear Regression.
- Learned the difference between Simple and Multiple Linear Regression.
- Practiced splitting datasets into training and testing sets.
- Learned to train regression models using Scikit-learn.
- Evaluated model performance using MAE, MSE, and R².
- Understood regression lines and coefficient interpretation.
- Compared the performance of two regression models.

## Conclusion

This project provided practical experience in implementing Simple and Multiple Linear Regression using Python and Scikit-learn.

By using the California Housing dataset, I learned how to predict house prices using different input features, evaluate model performance, interpret coefficients, and compare regression models.

---

**Project:** Task 3 – Linear Regression  
**Internship:** AI & ML Internship  
**Programming Language:** Python
