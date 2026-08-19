# Multiclass Attack Category Classification in Network Traffic

Machine learning project (CSE475, Group 05) that classifies network traffic into
attack categories using the **UNSW-NB15** dataset. A Feedforward Neural Network is
proposed and benchmarked against classical and ensemble classifiers.

## Problem

This dataset file contains **attack traffic only** — there is no `Normal` class in
the `attack` column. Every record belongs to one of **5 attack categories**, so this
is a **5-class multiclass classification** problem, not binary normal-vs-attack
detection.

Classes: `Backdoor`, `DoS`, `Generic`, `Probe`, `Worm`

## Dataset

- **Source:** UNSW-NB15 (`UNSW-NB15_Dataset2.csv`)
- **Raw records:** 340,693 rows × 40 columns
- **After removing 198,253 exact duplicates:** 142,440 rows
- **Selected features** (literature-matched — Sarhan et al. 2021, Kasongo & Sun 2020):
  `sttl`, `ct_state_ttl`, `sload`, `dload`

## Pipeline

1. Load data and basic checks (types, missing values, duplicates)
2. EDA — class balance, correlation heatmap, boxplots, IQR outlier check
3. Cleaning — drop duplicates, median fill, IQR outlier capping
4. Feature importance (correlation + Random Forest) and selection
5. 80/20 stratified train/test split + `StandardScaler`
6. Train models, evaluate, compare
7. Ablation study + single-feature comparison

## Models

- **Classical:** Logistic Regression, Random Forest, SVM (RBF), XGBoost
- **Ensembles:** Bagging, AdaBoost, Gradient Boosting, Voting (soft), Stacking
- **Proposed:** Feedforward Neural Network (softmax, sparse categorical cross-entropy)
  and a deeper variant with Batch Normalization

## Results (test set)

Metrics are macro-averaged. Sorted by accuracy.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Stacking Ensemble | 0.7985 | 0.6717 | 0.6340 | 0.5866 | 0.9392 |
| XGBoost | 0.7972 | 0.6718 | 0.6193 | 0.5688 | 0.9448 |
| Voting Ensemble | 0.7951 | 0.6735 | 0.5991 | 0.5403 | 0.9441 |
| Gradient Boosting | 0.7949 | 0.6322 | 0.6066 | 0.5470 | 0.9414 |
| Bagging (Decision Tree) | 0.7948 | 0.6749 | 0.6057 | 0.5548 | 0.9425 |
| Random Forest | 0.7910 | 0.6812 | 0.5895 | 0.5328 | 0.9413 |
| AdaBoost | 0.7745 | 0.5178 | 0.5656 | 0.4922 | 0.9177 |
| Neural Network (Deep + BatchNorm) | 0.7727 | 0.6058 | 0.5762 | 0.5120 | 0.9294 |
| Neural Network | 0.7558 | 0.5941 | 0.4121 | 0.4111 | 0.9200 |
| SVM | 0.7421 | 0.6896 | 0.5344 | 0.4614 | 0.8991 |
| Logistic Regression | 0.6022 | 0.2402 | 0.3850 | 0.2672 | 0.8148 |

**Best accuracy:** Stacking Ensemble (0.7985). **Best ROC-AUC:** XGBoost (0.9448).

## Files

| File | Description |
|---|---|
| `cse475-project-unsw-nb15-1-036f9980f8 (1).ipynb` | Full notebook — EDA, cleaning, all models, ablation |
| `multiclass_attack_category_classification.pdf` | Project report |

## How to run

The notebook is built for **Kaggle** (dataset attached via Kaggle Input). To run
locally, place `UNSW-NB15_Dataset2.csv` where the loader can find it and adjust the
path cell.

Main dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`,
`xgboost`, `tensorflow`.

## References

- Sarhan et al. (2021) — https://arxiv.org/pdf/2108.12732
- Rigorous Comparative Study (Computers, 2026) — https://doi.org/10.3390/computers15050285
- Kasongo & Sun (2020) — https://link.springer.com/article/10.1186/s40537-020-00379-6
