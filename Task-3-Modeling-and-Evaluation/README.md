# SWYNEX-Data-Science-Internship: Task 3 - Modeling and Evaluation

## Overview
This folder contains the code, evaluation metrics, and findings for **Task 3: Modeling and Evaluation** as part of the SWYNEX Data Science Internship. Building on the sanitized dataset (`cleaned_clinical_tcga_luad.csv`) from Task 1 and exploratory insights from Task 2, a baseline **Logistic Regression** classifier was built and evaluated to predict patient vital status (`Alive` vs. `Dead`).

## Dataset & Preprocessing
- **Dataset:** `cleaned_clinical_tcga_luad.csv` (TCGA-LUAD Clinical Dataset)
- **Patient-Level Deduplication:** Deduplicated records by `cases.case_id` (`n = 522` unique patients with recorded vital status) to prevent data leakage across multiple treatment entries.
- **Feature Engineering & Preprocessing:**
  - **Numerical Feature (`age_at_index`):** Median imputation followed by `StandardScaler`.
  - **Categorical Features (`sex_at_birth`, `race`, `ajcc_pathologic_stage`, `ajcc_pathologic_t`, `ajcc_pathologic_n`, `prior_malignancy`):** Constant imputation (`'Missing'`) followed by `OneHotEncoder`.
- **Train-Test Split:** Stratified 80/20 split (`417` training patients, `105` testing patients, `random_state=42`).

## Model & Evaluation Results
- **Baseline Algorithm:** Logistic Regression (`max_iter=1000`)
- **Test Accuracy:** `65.71%`
- **ROC-AUC Score:** `0.73`
- **Classification Report:**
  - **Alive (0):** Precision = `0.71`, Recall = `0.78`, F1-Score = `0.74`
  - **Dead (1):** Precision = `0.53`, Recall = `0.45`, F1-Score = `0.49`

## Key Limitations
1. **Absence of Molecular & Genomic Data:** Clinical staging and demographic metadata alone do not capture somatic mutations (*EGFR*, *KRAS*, *ALK*) or gene expression profiles that strongly drive lung adenocarcinoma survival.
2. **Class Imbalance:** Because `Alive` cases outnumber `Dead` cases (~64% vs. 36%), the unweighted baseline model favors the majority class, resulting in lower recall (`0.45`) on the `Dead` class.
3. **Missing Staging Fields:** Roughly 22–24% of patients had missing clinical staging values, which were grouped into a `'Missing'` category to preserve sample size.
4. **Linear & Static Assumptions:** Logistic Regression assumes a linear decision boundary and models `vital_status` as a static binary label rather than accounting for follow-up duration (`days_to_death` / `days_to_last_follow_up`).

## Files Included
- `TCGA-LUAD_Modeling_and_Evaluation.ipynb`: Complete Google Colab / Jupyter Notebook with preprocessing pipeline, model training, evaluation metrics, Confusion Matrix, ROC Curve, and limitations discussion.
- `README.md`: Documentation summarizing the modeling methodology, metrics, and limitations.

## Author
- **Name:** Harshitha Ghantasala
- **Student ID:** 251FA14022
- **Intern ID:** SWX-2026-003368
