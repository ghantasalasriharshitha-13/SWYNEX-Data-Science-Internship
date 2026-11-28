# Task 2: Exploratory Data Analysis (EDA) — TCGA-LUAD Clinical Dataset

## Overview
This module presents the Exploratory Data Analysis (EDA) for **Task 2** of the **SWYNEX Data Science Internship**, building upon the cleaned Lung Adenocarcinoma (**TCGA-LUAD**) clinical dataset (`cleaned_clinical_tcga_luad.csv`) prepared in Task 1. The objective is to examine statistical distributions, identify data quality and outlier patterns, visualize clinical relationships, and extract actionable insights that inform downstream modeling and decision-making.

## Folder Contents
- `README.md` — Documentation of methodology, visualizations, and modeling insights
- `TCGA-LUAD_EDA.ipynb` — Google Colab / Jupyter Notebook containing statistical summaries and visualizations
- `cleaned_clinical_tcga_luad.csv` — Cleaned clinical dataset carried over from Task 1
- Exported chart images (`.png`) generated during EDA (missingness, vital status, numeric distributions, categorical comparisons, boxplots, and correlation/contingency heatmaps)

## Methodology
1. **Data Audit & Type Standardization:** Verified dataset dimensions, remaining missing-value proportions, data types, and numeric conversions (`pd.to_numeric`).
2. **Statistical Analysis:** Computed measures of central tendency, spread, skewness, and value counts across numerical and categorical clinical variables.
3. **Visual Exploration:** Generated distribution plots, categorical comparisons, boxplots for outlier and spread inspection, and correlation/contingency heatmaps.
4. **Modeling & Decision Synthesis:** Translated empirical findings into preprocessing, feature engineering, and model selection strategies for Task 3.

## Key Insights & Impact on Modeling / Decisions

1. **Class Imbalance in Target Outcome (`vital_status`)**
   - **Finding:** Patient survival status shows an uneven distribution between classes, with one outcome representing the majority group.
   - **Modeling Impact:** Standard classifiers trained without adjustment can bias predictions toward the majority class. Downstream classification models should use **stratified train-test splits**, **class weighting (`class_weight="balanced"`)** or **SMOTE**, and evaluation metrics such as **F1-score and ROC-AUC** alongside accuracy.

2. **Skewness and Extreme Outliers in Duration / Continuous Clinical Features**
   - **Finding:** Numerical variables related to time/duration and clinical measurements exhibit positive skewness and wide-ranging extreme values beyond the upper quartile.
   - **Modeling Impact:** Skewed features and extreme outliers can distort linear models and distance-based algorithms. Applying transformations such as `np.log1p` where appropriate or favoring **tree-based ensemble models (Random Forest, XGBoost)** helps handle non-linearities and extreme values more robustly.

3. **Residual Missingness Across Clinical Attributes**
   - **Finding:** Even after standardizing placeholder markers in Task 1, several clinical columns retain noticeable proportions of missing values while core demographic and clinical fields remain much better populated.
   - **Modeling Impact:** Dropping entire patient rows with missing secondary attributes would shrink the cohort unnecessarily, while keeping heavily sparse columns can add noise. High-missingness columns should be evaluated for removal, while moderately missing variables should use **median/mode imputation** (and missingness indicators where informative).

4. **Category Imbalance and Granularity in Staging / Categorical Features**
   - **Finding:** Multi-level categorical variables (such as tumor stage classifications) contain uneven frequencies across sub-categories, with some sub-groups having small sample sizes.
   - **Modeling Impact:** One-hot encoding low-count sub-categories directly can create sparse features and increase overfitting risk. Grouping rare sub-categories into broader clinical tiers or using **ordinal encoding** where order is meaningful improves generalization.

5. **Subgroup Differences & Feature Relationships**
   - **Finding:** Grouped comparisons and correlation/contingency visualizations highlight differences in clinical outcomes and feature behavior across patient subgroups.
   - **Modeling Impact:** Features showing clear separation or relationship patterns across subgroups are strong candidates for **priority feature selection** and **interaction features** during Task 3 modeling.

## Intern & Submission Details
- **Intern Name:** Harshitha Ghantasala
- **Intern ID:** SWX-2026-003368
- **Program:** SWYNEX Data Science Internship
- **Organization:** SWYNEX Technologies
