# Heart Disease Prediction from ECG Features

> **Upgraded version (v2).** A refreshed edition of my earlier project, with clearer documentation, a business-focused write-up and tidied files.

**A machine learning classifier that separates healthy and unhealthy patients using features from the PTB Diagnostic ECG Database, with careful handling of a heavily imbalanced dataset.**

![Python](https://img.shields.io/badge/Python-scikit--learn-3776AB) ![Imbalanced](https://img.shields.io/badge/imbalanced--learn-ADASYN-555)

![Dashboard screenshot](https://github.com/NamrataDatta04/Heart-Diseases-Prediction-V2/assets/87001240/616d62c5-945a-4420-8261-62097a629a70)

## The problem
Only **77 of 509 records (15%) are healthy**. A model that always predicts "unhealthy" would score 85% accuracy and be useless. The goal is a model that actually finds the minority class.

## Approach
- Compared four classifiers: **logistic regression, Gaussian Naive Bayes, decision tree and random forest**.
- Balanced the training folds with **ADASYN oversampling inside a pipeline**, so synthetic samples never leak into the test data.
- Evaluated with **10-fold cross-validated ROC AUC**, plus a held-out confusion matrix and per-class precision and recall rather than accuracy alone.

## Result (Gaussian Naive Bayes + ADASYN)
| Metric | Value |
|---|---|
| Mean ROC AUC (10-fold CV) | **0.82** |
| Recall on healthy patients (minority class) | **0.86** |
| Recall on unhealthy patients | 0.84 |
| Hold-out accuracy | 0.84 |

## Files
| File | Contents |
|---|---|
| `Heart Data/heart_data-final.ipynb` | Final modelling notebook |
| `Heart Data/heart_data.ipynb` | Exploration and feature analysis |
| `Heart Data/dataforml.csv` | Model-ready feature table |

**Data:** [PTB Diagnostic ECG Database](https://physionet.org/content/ptbdb/1.0.0/), PhysioNet.

---

**Namrata Datta** · Data Analyst, Auckland · [Portfolio](https://namratadatta04.github.io/) · [LinkedIn](https://www.linkedin.com/in/namrata-datta-9503431b4/) · [All projects](https://github.com/NamrataDatta04)
