# ICU Predicting Diabetes Project

## Overview
This project focuses on predicting diabetes in ICU patients using machine learning techniques. The goal is to identify high-risk patients early and support clinical decision-making.

## My Contributions
- Removed non-informative columns (e.g., `encounter_id`, `hospital_id`, `icu_id`, `Unnamed: 0`) to reduce noise and simplify the dataset.
- Applied **SelectKBest with Mutual Information** to select the top 50 most predictive features for better model performance.
- Performed data preprocessing, including handling missing values and feature scaling.
- Implemented **PCA** to reduce dimensionality while preserving 95% of the variance.
- Trained and evaluated **classification models** to predict diabetes outcomes.
- Visualized feature importance, PCA components, and model performance metrics for interpretability.

## Tools & Technologies
- **Programming Language:** Python
- **Libraries:** pandas, scikit-learn, matplotlib, seaborn
- **Techniques:** Data Cleaning, Feature Selection, PCA, Classification, Data Visualization

## Results
- Built predictive models with strong accuracy for ICU diabetes outcomes.
- PCA improved computation efficiency and helped in visualizing feature patterns.
- Generated clear visualizations for model insights and patient risk stratification.

## Repository Structure
