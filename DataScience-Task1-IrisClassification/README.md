# Iris Flower Classification Using Machine Learning

## Project Overview

This project develops a machine learning classification system to identify the species of an Iris flower based on its physical measurements.

The three species included in the dataset are:

- Setosa
- Versicolor
- Virginica

This project was completed as part of the Oasis Infobyte Data Science Internship.

## Objective

The objective is to train and evaluate classification models that can predict the species of an Iris flower from its sepal and petal measurements.

## Dataset

The Iris dataset is built into the Scikit-learn library, so no external dataset download is required.

The dataset contains 150 samples and four numerical features:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

There are three target classes:

- Setosa
- Versicolor
- Virginica

Each species contains 50 samples.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading

The Iris dataset was loaded directly using `sklearn.datasets.load_iris()` and converted into a Pandas DataFrame.

### 2. Exploratory Data Analysis

The dataset was examined using:

- Dataset shape
- Data types
- Missing-value check
- Descriptive statistics
- Class distribution

### 3. Data Visualization

The following visualizations were created:

- Pairplot showing relationships between the four measurements
- Box plots showing feature distributions by species

### 4. Feature Selection Discussion

The visualizations showed that petal length and petal width were the most discriminative features for distinguishing the three Iris species.

Setosa was particularly well separated using the petal measurements, while Versicolor and Virginica showed some overlap.

The sepal measurements showed greater overlap between the species.

### 5. Train-Test Split

The dataset was divided into:

- 80% training data
- 20% testing data

`stratify=y` was used to maintain the class distribution across the training and testing sets.

### 6. Machine Learning Models

Two classification models were trained:

- Logistic Regression
- K-Nearest Neighbours (KNN)

### 7. Model Evaluation

The models were evaluated using:

- Accuracy
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-score

## Model Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.67% |
| K-Nearest Neighbours | 100.00% |

### Logistic Regression

Logistic Regression achieved an accuracy of **96.67%** on the test set.

It correctly classified 29 out of 30 test samples. One Versicolor sample was incorrectly classified as Virginica.

### K-Nearest Neighbours

KNN achieved an accuracy of **100%** on the test set.

It correctly classified all 30 test samples:

- 10 Setosa
- 10 Versicolor
- 10 Virginica

## Best-Performing Model

Based on the test-set results, **K-Nearest Neighbours (KNN)** was the best-performing model.

KNN achieved 100% accuracy on the test set, compared with 96.67% for Logistic Regression. Its confusion matrix also showed that all 30 test samples were classified correctly.

However, this result represents performance on the particular 20% test split used in this experiment and does not guarantee 100% accuracy on all future Iris samples.

## Conclusion

This project demonstrates an end-to-end machine learning classification workflow, including data loading, exploratory data analysis, visualization, feature analysis, train-test splitting, model training, and evaluation.

The analysis showed that petal length and petal width were particularly useful for distinguishing the Iris species.

Among the two models tested, K-Nearest Neighbours achieved the highest test accuracy of 100% and was selected as the best-performing model for this experiment.

## Files

- `IrisClassification.ipynb` — Complete Jupyter Notebook containing the analysis, visualizations, model training, and evaluation.
- `README.md` — Project documentation.