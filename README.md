# Multi-center classification with external validation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sajadamiri19921400/multi-center-classification/blob/main/multicenter_classification.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small, reusable notebook for a common situation in medical-imaging machine learning: you have data from
several centers (hospitals, scanners, public datasets) and want to **train on some centers and test on a
center the model has never seen**.

You choose:

- which centers are used for **training** and which are kept for **external validation only**,
- the **label ratio** (how many class-1 cases to keep for every class-0 case),
- how many features each feature-selection method keeps.

## What it does

1. Reads one Excel file per center and tags every row with its center.
2. Balances the label ratio inside the training centers and inside the external centers (`CLASS1_PER_CLASS0`).
3. Oversamples the training data with SMOTE.
4. Compares **8 pipelines** with 5-fold cross-validation (F1 for class 1):
   4 feature selectors (ANOVA F-test, mutual information, Extra-Trees importance, recursive feature
   elimination) × 2 classifiers (logistic regression, XGBoost).
5. Refits the best pipeline and reports accuracy, F1 and recall with confusion matrices on the training
   data and on the external centers.

## Input format

One Excel file per center, all with the same columns:

| Column | Meaning |
|---|---|
| `Patient ID` | case identifier (not used as a feature) |
| `Contrast Label` | binary label 0/1 (rename via `TARGET_COLUMN`) |
| every other column | numeric features, e.g. radiomics features |

Put the files in a `data/` folder (ignored by git so patient data is never committed) and list them in `DATA_FILES`.

## How to run

```bash
git clone https://github.com/sajadamiri19921400/multi-center-classification.git
cd multi-center-classification
pip install -r requirements.txt
jupyter notebook multicenter_classification.ipynb
```

Edit the **SETTINGS** cell (centers, label ratio, `N_FEATURES`, folds), then *Run all*.

## Outputs

| File | Content |
|---|---|
| `model_results.csv` | cross-validated F1 of every pipeline |
| `best_model.pkl` | the best pipeline (scaler + selector + classifier), loadable with `joblib.load` |
| `confusion_matrix_training.png`, `confusion_matrix_external.png` | confusion matrices |

## Notes

- Training-set metrics are *apparent* performance (the model has seen those cases); use the
  cross-validated F1 and the external-validation metrics to judge the model.
- SMOTE is applied before cross-validation, so cross-validated scores can be slightly optimistic;
  the external centers are never oversampled.

## Changes from the first upload

- Fixed a crash: `cross_val_score` was used but not imported.
- The two near-identical notebooks (`final code v1.ipynb` with 7 features and
  `corrected code for the situation external validation exist.ipynb` with 9 features) are merged into one
  notebook with a `N_FEATURES` setting.
- Class balancing no longer fails when a center has fewer class-1 cases than the requested ratio.
- File paths and all options moved to one settings cell.

## Related

- [contrast-enhancement-prediction](https://github.com/sajadamiri19921400/contrast-enhancement-prediction) — the full
  27-pipeline benchmark used for predicting glioma contrast enhancement from non-contrast MRI
  ([arXiv:2509.10767](https://arxiv.org/abs/2509.10767)).

## License

[MIT](LICENSE) © Sajad Amiri
