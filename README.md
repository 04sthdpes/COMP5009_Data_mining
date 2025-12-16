# Vegetation Condition Monitoring on Wadjuk Noongar Country

## Overview

This project focuses on automated vegetation condition classification using machine learning. The goal is to support large scale environmental monitoring by classifying vegetation into three categories: **Healthy**, **Degraded**, and **At Risk**. The work was completed as part of **COMP 5009 Data Mining** and is based on ecological and geographic data from Wadjuk Noongar Country.

The project compares multiple classification models and addresses common challenges in environmental data such as class imbalance, missing values, and correlated features.

## Project Objectives

* Build an automated system for vegetation condition classification
* Handle real world data issues including imbalance and noise
* Compare multiple machine learning classifiers
* Identify the most reliable and interpretable model for environmental decision making

## Dataset

* **Observations:** 5,000 land parcels
* **Initial Features:** 32 environmental variables
* **Final Features:** 25 after preprocessing
* **Target Classes:** Healthy, Degraded, At Risk

The dataset includes soil properties, topography, hydrology, vegetation metrics, and human disturbance indicators.

## Methodology

The workflow follows a structured pipeline:

### 1. Data Preprocessing

* Removal of irrelevant and highly correlated features
* Handling missing values using threshold based exclusion
* Encoding categorical variables using one hot and ordinal encoding
* Feature scaling with StandardScaler

### 2. Class Imbalance Handling

* Applied **SMOTE-Tomek** on the training set only
* Balanced all classes to improve minority class detection

### 3. Models Evaluated

* k Nearest Neighbors (KNN)
* Naive Bayes
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

### 4. Hyperparameter Tuning

* GridSearchCV with 5 fold stratified cross validation
* Optimized parameters for each model

### 5. Evaluation Metrics

* Accuracy
* Weighted F1 Score
* Class specific F1 scores
* Cross validation mean and standard deviation

## Results Summary

| Model         | Accuracy | Weighted F1 | At Risk F1 |
| ------------- | -------- | ----------- | ---------- |
| Random Forest | 88.79%   | 0.8822      | 0.5647     |
| SVM           | 86.57%   | 0.8636      | 0.5340     |
| Decision Tree | 79.29%   | 0.7980      | 0.4561     |
| KNN           | 77.37%   | 0.7844      | 0.3695     |
| Naive Bayes   | 68.99%   | 0.7069      | 0.2426     |

**Random Forest** was selected as the primary model due to the highest overall accuracy and better detection of the minority class. **SVM** was identified as a strong alternative with higher cross validation stability.

## Key Findings

* Healthy and Degraded vegetation classes are classified with high reliability
* At Risk vegetation remains challenging due to subtle feature differences
* SMOTE-Tomek significantly improved minority class performance but did not fully resolve it
* Ensemble and kernel based methods outperform simpler classifiers

## Limitations

* Limited real world samples for transitional At Risk vegetation
* No temporal or spatial autocorrelation modeling
* Single train test split limits generalization testing

## Future Work

* Incorporate time series data for temporal monitoring
* Explore spatial modeling and GIS integration
* Apply explainable AI methods such as SHAP or LIME
* Experiment with advanced imbalance handling techniques
* Validate models across different regions and ecosystems

## Tools and Libraries

* Python
* scikit learn
* imbalanced learn
* pandas, numpy, matplotlib

## Author

**Dipesh Shrestha**
Student ID: 21108697
COMP 5009 Data Mining

## Acknowledgements

This project acknowledges the Wadjuk Noongar Country and respects its cultural and environmental significance.
