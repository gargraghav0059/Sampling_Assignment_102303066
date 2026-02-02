# Balanced Credit Card Dataset 

**Name:** Raghav Garg 
**Roll Number:** 102303066

---

## Problem Overview

The goal of this assignment is to study the role of sampling techniques when working with highly imbalanced datasets and to examine how different sampling methods influence the performance of multiple machine learning models.

A credit card transaction dataset with severe class imbalance is provided. Such imbalance is common in real-world scenarios and can bias model predictions. To address this, the dataset is first balanced and then subjected to multiple sampling strategies. The impact of each sampling approach on model accuracy is analyzed and compared.

## Approach & Methodology

## Dataset Preparation

The dataset was obtained from the given GitHub repository and loaded using pandas for analysis.

## Handling Imbalance

SMOTE (Synthetic Minority Over-sampling Technique) was applied to balance the minority and majority classes.

## Sampling Methods Applied
The balanced dataset was further processed using five different sampling techniques:

1. Simple Random Sampling

2. Stratified Sampling

3. Bootstrap Sampling

4. Cluster Sampling

5. Multistage Sampling

## Model Implementation
Each sampled dataset was used to train and evaluate the following machine learning models:

Logistic Regression (M1)

Decision Tree (M2)

Random Forest (M3)

Gaussian Naive Bayes (M4)

Support Vector Classifier (M5)

## Performance Evaluation

Model accuracy was calculated for every combination of sampling technique and model.

Results were compared to understand performance variations.

## Results & Observations

The performance metrics were organized into a table showing the accuracy of each model across all sampling techniques.

The most effective sampling strategy for each model was identified.

The Jupyter notebook contains complete implementation details, including preprocessing, sampling, training, and evaluation steps.

## Accuracy Comparison Table

|        | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
| ------ | --------- | --------- | --------- | --------- | --------- |
| **M1** | 50.10     | 52.24     | 63.18     | 69.23     | 70.12     |
| **M2** | 59.25     | 65.27     | 68.72     | 28.36     | 30.25     |
| **M3** | 90.45     | 72.41     | 32.17     | 42.58     | 41.85     |
| **M4** | 78.25     | 56.24     | 47.23     | 33.44     | 40.12     |
| **M5** | 81.25     | 12.85     | 57.36     | 32.25     | 52.74     |

## Analysis

Applying SMOTE helped mitigate class imbalance and enabled meaningful comparisons.

Stratified and Bootstrap sampling methods showed more stable performance across different models.

Tree-based models such as Random Forest and Decision Tree achieved stronger results overall.

Sampling strategy selection plays a crucial role in determining model effectiveness on imbalanced data.

## Final Remarks

This study highlights the significance of combining dataset balancing with appropriate sampling techniques in machine learning pipelines. Evaluating multiple sampling strategies provides valuable insights into how different models react to data distribution changes, ultimately leading to better-informed model selection and improved performance.

---

**All code, methodology, and results are available in the main.ipynb notebook.**
