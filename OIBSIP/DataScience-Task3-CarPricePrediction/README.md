# Car Price Prediction Using Machine Learning

## Project Overview

This project builds a machine learning regression model to predict the selling price of used cars based on features such as car age, mileage, fuel type, transmission, engine size, maximum power, number of seats, and car brand.

The project was developed as part of the Oasis Infobyte Data Science Internship.

## Objective

The objective of this project is to develop a regression model capable of predicting the selling price of a used car and to identify the features that have the greatest influence on the predicted price.

## Dataset

The project uses a used-car dataset containing information about vehicles, including:

- Car name
- Manufacturing year
- Selling price
- Kilometers driven
- Fuel type
- Seller type
- Transmission
- Previous owners
- Mileage
- Engine size
- Maximum power
- Number of seats

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Inspection

The dataset was loaded using Pandas and examined to understand its structure, dimensions, data types, and statistical properties.

### 2. Data Cleaning

The following preprocessing steps were performed:

- Checked for missing values
- Handled missing numerical values using median imputation
- Converted the `max_power` column into numerical values
- Removed duplicate records
- Standardized categorical values

### 3. Feature Engineering

Two new features were created:

- `car_age` — calculated from the vehicle's manufacturing year
- `brand` — extracted from the vehicle name

### 4. Exploratory Data Analysis

The dataset was explored using:

- Selling-price distribution
- Selling price vs fuel type box plot
- Selling price vs car age scatter plot
- Correlation heatmap

### 5. Categorical Encoding

Categorical variables were converted into numerical features using One-Hot Encoding.

### 6. Model Training

The data was divided into training and testing sets using an 80:20 split.

Two regression models were trained:

- Linear Regression
- Random Forest Regressor

### 7. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 133099.53 | 262236.19 | 0.6865 |
| Random Forest Regressor | 72265.22 | 126199.16 | 0.9274 |

The Random Forest Regressor performed better than Linear Regression based on the evaluation metrics.

It achieved an R² score of approximately **0.927**, meaning that the model explained about 92.7% of the variation in selling prices in the test data.

## Feature Importance

Feature importance was analyzed using the Random Forest Regressor to identify which features contributed most to the model's predictions.

The most important features were:

| Feature | Importance |
|---|---:|
| max_power | 0.6007 |
| car_age | 0.2284 |
| km_driven | 0.0494 |
| mileage(km/ltr/kg) | 0.0385 |
| engine | 0.0235 |
| seats | 0.0074 |

The results show that `max_power` was the most influential feature, accounting for approximately 60% of the Random Forest's total feature importance. `car_age` was the second most important feature with an importance of approximately 22.8%.

Other features such as kilometers driven, mileage, engine size, seats, fuel type, transmission, and brand contributed smaller amounts to the model's predictions.

Feature importance indicates how much the model relied on each feature when making predictions; it does not necessarily mean that a feature directly causes a higher or lower selling price.

## Conclusion

This project developed an end-to-end machine learning system for predicting the selling price of used cars.

The dataset was first inspected and cleaned by checking missing values, removing duplicate records, standardizing categorical variables, and converting the `max_power` column into a numerical feature. Feature engineering was performed by extracting the car brand from the `name` column and calculating `car_age` from the vehicle's manufacturing year.

Exploratory data analysis showed that selling prices were strongly right-skewed. The analysis also showed a negative relationship between car age and selling price, while features such as engine size and maximum power showed positive relationships with selling price.

Categorical variables were converted into numerical features using One-Hot Encoding. The dataset was divided into training and testing sets using an 80:20 split.

Two regression models were trained and evaluated:

- Linear Regression
- Random Forest Regressor

The Random Forest Regressor performed substantially better than Linear Regression, achieving an R² score of approximately 0.927 compared with 0.686 for Linear Regression. Its MAE was approximately ₹72,265, compared with approximately ₹133,099 for Linear Regression.

Therefore, the Random Forest Regressor was selected as the best-performing model.

Feature importance analysis showed that `max_power` was the most influential feature in the Random Forest model, followed by `car_age`. This suggests that vehicle performance characteristics and vehicle age played an important role in the model's prediction of used-car selling prices.

Overall, the project demonstrates a complete machine learning workflow, including data cleaning, feature engineering, exploratory data analysis, categorical encoding, model training, model evaluation, and model interpretation.
## Files

- `CarPricePrediction.ipynb` — Complete analysis and machine learning implementation
- `cardekho.csv` — Dataset used for the project
- `README.md` — Project documentation