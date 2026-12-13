# Validation Report — SMS Spam Detection with Naive Bayes

## What was checked

- Notebook: 65 cells (25 code, 40 Markdown) with 14 figures and no saved errors.
- The numbers and tables from all 25 code cells matched in every run listed below. Some printed wording and chart titles were edited later, without changing any calculation.

| Run | Environment |
|---|---|
| Kaggle | Python 3.13.18 |
| Local Jupyter | Python 3.10.9 |
| Fresh kernel, recent packages | Python 3.13.18, NumPy 2.5.3, pandas 3.0.5, scikit-learn 1.9.1, SciPy 1.18.1, Matplotlib 3.11.2, seaborn 0.13.2 |
| Fresh kernel, minimum packages | Python 3.11, NumPy 1.24.4, pandas 2.0.3, scikit-learn 1.2.2, SciPy 1.10.1, Matplotlib 3.7.5, seaborn 0.12.2 |

Charts were reviewed by eye, not compared pixel by pixel. Other package versions and datasets were not tested.

## Data integrity

| Check | Result |
|---|---:|
| Raw CSV rows | 5,572 |
| Rows with split text | 50 |
| Rows with HTML escapes decoded | 309 |
| Conflicting duplicate texts | 0 |
| Exact duplicates removed | 403 |
| Messages kept (ham / spam) | 5,169 (4,516 / 653) |
| Training / test | 4,135 / 1,034 |

## Model selection

- Metric: Average Precision.
- Outer loop: repeated stratified 3-fold, 2 repeats. Inner loop: stratified 3-fold.
- Vectorizers are fitted inside each pipeline and fold.
- Selected: Bernoulli NB, binary unigrams. Mean outer AP 0.9772 (fold SD 0.0073).
- Runner-up: Multinomial NB, TF-IDF unigrams, 0.9686.
- Final `alpha=0.3` (tuning score, not an independent estimate).

## Held-out test results

Selected threshold: log-odds −1.9171 (probability 0.1282).

| Metric | Threshold 0.50 | Selected threshold |
|---|---:|---:|
| Accuracy | 0.9874 | 0.9894 |
| Precision | 0.9917 | 0.9839 |
| Recall | 0.9084 | 0.9313 |
| F1 | 0.9482 | 0.9569 |
| TN / FP | 902 / 1 | 901 / 2 |
| FN / TP | 12 / 119 | 9 / 122 |

- AP 0.9847 (95% bootstrap interval 0.9687–0.9959); ROC-AUC 0.9970.
- F1 at the selected threshold: 95% interval 0.928–0.979.
- F1 difference against 0.50: +0.0087, paired interval −0.0072 to 0.0267 (includes zero).

## Near-duplicate audit

| Cosine similarity | Test messages | Share |
|---|---:|---:|
| ≥ 0.80 | 61 | 5.9% |
| ≥ 0.90 | 45 | 4.4% |
| ≥ 0.95 | 28 | 2.7% |

Without the messages at 0.90 or higher (989 left, 94 spam): AP 0.973, precision 0.977, recall 0.904, F1 0.939.

## Limitations

- Old SMS data with a random split, not a time-based one.
- The model family was chosen on the full training set before the threshold folds, so the threshold step is not a fully nested estimate of the whole workflow.
- Bootstrap intervals cover sampling of this test set only, not retraining, model selection, or changes in spam over time.
- Scores are not calibrated probabilities.
- Cost ratios are hypothetical.
