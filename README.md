# SMS Spam Detection with Naive Bayes

A spam filter can be wrong in two ways: it can let spam through, or it can hide a real message. This project builds a Naive Bayes filter for SMS messages and looks at both mistakes, not just accuracy.

- **Kaggle notebook:** [SMS Spam Collection](https://www.kaggle.com/code/anahitapouladi/sms-spam-collection-naive-bayes)
- **Notebook in this repository:** [`notebooks/SMS_Spam_Naive_Bayes_Final.ipynb`](notebooks/SMS_Spam_Naive_Bayes_Final.ipynb)

## What I did

- Cleaned the CSV export: rejoined messages split across columns, decoded HTML escapes such as `&lt;`, and removed exact duplicates before splitting.
- Kept vectorization inside each pipeline, so validation text never shapes the vocabulary.
- Compared Multinomial, Bernoulli, Complement, and Gaussian Naive Bayes with counts, TF-IDF, word presence, bigrams, and a small set of numeric text features.
- Selected the model by **Average Precision (AP)** using nested, repeated cross-validation.
- Chose the decision threshold on out-of-fold training predictions, then evaluated on a held-out test set.
- Checked uncertainty (bootstrap), error costs, mistakes, and near-duplicate messages.

## Results

| Item | Result |
|---|---:|
| Messages after cleaning | 5,169 (653 spam) |
| Training / test messages | 4,135 / 1,034 |
| Selected model | Bernoulli NB, binary unigrams, `alpha=0.3` |
| Outer cross-validation AP | 0.977 (fold SD 0.007) |
| Runner-up (Multinomial NB, TF-IDF unigrams) | 0.969 |
| Test AP | **0.985** (95% interval 0.969–0.996) |
| Test ROC-AUC | 0.997 |
| Test precision / recall / F1 | 0.984 / 0.931 / **0.957** |
| Test errors | 2 real messages flagged, 9 spam messages missed |
| Without near-duplicate messages | AP 0.973, F1 0.939 |

![Model comparison](images/nested_cv_model_comparison.png)

## What to keep in mind

- **The threshold gain is uncertain.** Moving from 0.50 to 0.128 raises test F1 from 0.948 to 0.957, but the paired bootstrap interval for that difference (−0.007 to 0.027) includes zero.
- **Scores are not calibrated probabilities.** Treat 0.128 as a cut-off for this experiment, not as a real-world spam probability.
- **Some test messages resemble training messages.** 45 of them (4.4%) have a training neighbor with character-level cosine similarity of 0.90 or higher.
- **The data is old and the split is random**, so these numbers don't show how the filter would do on today's messages.

## Run it

1. Install the packages: `pip install -r requirements.txt`
2. Download `spam.csv` from the [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) on Kaggle and put it in `data/`.
3. Open the notebook and run **Restart Kernel and Run All**.

On Kaggle, add the same dataset with **Add Input**; the notebook finds the file by itself.

## Repository layout

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/README.md
├── notebooks/SMS_Spam_Naive_Bayes_Final.ipynb
├── images/                 14 charts from the notebook
└── docs/
    ├── Project_Notes.md
    └── Validation_Report.md
```

## Data source

[UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) by Almeida & Hidalgo (2011), [doi:10.24432/C5CC84](https://doi.org/10.24432/C5CC84), licensed CC BY 4.0. I use the common `spam.csv` export (5,572 rows; UCI lists 5,574). The file is not included in this repository.
