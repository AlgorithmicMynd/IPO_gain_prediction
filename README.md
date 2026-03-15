# IPO Listing Gain Prediction (Machine Learning)

## Overview

This project explores how machine learning techniques can be applied to analyze Initial Public Offerings (IPOs) and estimate whether an IPO is likely to generate positive listing gains. The objective is to build a classification model that predicts the probability of an IPO producing profit on the listing day.

\----------------------------------------------------

## Dataset

The analysis uses a dataset named **`IPO\_2024.csv`**, which contains several attributes related to IPOs such as issue size, subscription levels, and listing gain percentages. These features are used to study patterns that may influence IPO performance.

\----------------------------------------------------

## Approach

### 1\. Data Preparation

* Load the dataset using **pandas**.
* Address missing values through removal or imputation where necessary.
* Convert the **Date** column into a datetime format.
* Generate a binary target variable called **`Listing Gain Profit`**, which indicates whether the IPO resulted in positive listing gains.

\----------------------------------------------------

### 2\. Exploratory Data Analysis (EDA)

* Examine the distributions of variables such as issue size, subscription data, and listing gain percentages.
* Visualize relationships between different features and the target variable using graphical plots.
* Compute a **correlation matrix** to understand dependencies between variables.

\----------------------------------------------------

### 3\. Feature Engineering

* Derive additional features where useful (for example, aggregated subscription metrics).
* Normalize or scale numerical variables using **StandardScaler** to improve model training.

\----------------------------------------------------

### 4\. Machine Learning Models

The dataset is divided into **training and testing subsets**, after which two classification models are trained:

**Logistic Regression**

* Used as a baseline classification model.

**Gradient Boosting Classifier**

* A stronger ensemble-based approach used to improve prediction performance.

Hyperparameter tuning is carried out using **GridSearchCV** to optimize the Gradient Boosting model.

Model performance is evaluated using metrics including:

* Accuracy
* Precision
* Recall
* ROC-AUC score
* F1-score

Feature importance plots are also generated to identify the most influential predictors.

\----------------------------------------------------

## Results

Two models were trained and compared to predict IPO listing performance.

### Logistic Regression

* Accuracy: **0.732**
* Precision: **0.873**
* Recall: **0.716**
* ROC-AUC: **0.742**
* F1 Score: **0.787**

### Gradient Boosting

* Accuracy: **0.804**
* Precision: **0.833**
* Recall: **0.896**
* ROC-AUC: **0.748**
* F1 Score: **0.863**

The Gradient Boosting model demonstrated stronger predictive performance compared to Logistic Regression.

\----------------------------------------------------

## Key Insight

Both models suggest that **Subscription\_QIB** plays an important role in predicting IPO success, indicating that strong participation from Qualified Institutional Buyers may signal higher chances of positive listing gains.

\----------------------------------------------------

## Confusion Matrix Interpretation

The confusion matrices for both models help visualize prediction outcomes. The Gradient Boosting model shows better classification performance, correctly identifying more cases of both profitable and non-profitable IPO listings.

\----------------------------------------------------

## Summary

This project demonstrates how machine learning methods can be used to analyze IPO characteristics and estimate the likelihood of listing gains. While the Gradient Boosting model produced the best results among the tested models, predictions should be interpreted cautiously and not treated as financial advice.

\----------------------------------------------------

## Disclaimer

This work is intended solely for educational and analytical purposes. It should not be considered financial guidance. Investment decisions should always involve careful research and consultation with qualified financial professionals.

