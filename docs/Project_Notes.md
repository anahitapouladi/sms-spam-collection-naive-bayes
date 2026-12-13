# Project Notes — SMS Spam Detection with Naive Bayes

These notes explain the choices behind the notebook.

## 1. The question

This isn't a race for the highest accuracy. A model that calls every message ham is already 87% accurate and catches no spam. The two mistakes that matter are:

- **False positive:** a real message is flagged as spam.
- **False negative:** spam reaches the inbox.

To compare models I use **Average Precision (AP)**, which judges how well spam is ranked above ham across all thresholds. F1 at the default 0.50 threshold is shown for context only.

## 2. Data preparation

The message is in `v2`, but some rows spill into the `Unnamed` columns, so I rejoin them. I also decode HTML escapes. Without that step, "lt" and "gt" look like strong ham words. Then I check for conflicting labels and remove exact duplicates before splitting.

| Check | Count |
|---|---:|
| Raw rows | 5,572 |
| Rows with split text | 50 |
| Rows with HTML escapes decoded | 309 |
| Exact duplicates removed | 403 |
| Messages kept (ham / spam) | 5,169 (4,516 / 653) |

## 3. Which Naive Bayes fits which data?

- **Multinomial:** word counts. I also try TF-IDF weights as a practical experiment, although they are not real counts.
- **Bernoulli:** whether a word is present or absent. A missing word is evidence too.
- **Complement:** learns from the other class; often suggested for imbalanced text.
- **Gaussian:** continuous features, here message length, word count, and character shares.
- **Categorical:** real categories such as sender type. This dataset has none, so it is explained but not tested.

## 4. Why Bernoulli NB

Each model's smoothing value is tuned on inner folds and scored on outer folds (3 folds × 2 repeats, same splits for all). Bernoulli NB with binary unigrams has the highest mean AP: 0.977, against 0.969 for Multinomial NB with TF-IDF unigrams. Adding bigrams did not help.

The gap is small. The folds overlap, so I treat it as a description of this comparison, not as a significance test.

## 5. Smoothing and threshold

- `alpha` is searched over 0.01, 0.03, 0.1, 0.3, 1.0, and 3.0. Gaussian NB has its own `var_smoothing` grid.
- A final five-fold search on the training set picks `alpha=0.3`. Values from 0.1 to 1.0 perform almost the same.
- The threshold maximizes spam F1 on out-of-fold log-odds: **−1.92**, about **0.128** on the probability scale.

At equal error costs the threshold stays at 0.128. If a false positive costs 5 or 10 times more than a miss, it rises to 0.906. These ratios are examples, not measured costs.

## 6. Did the threshold help?

| Threshold | F1 | False positives | False negatives |
|---|---:|---:|---:|
| 0.50 | 0.948 | 1 | 12 |
| 0.128 | 0.957 | 2 | 9 |

It catches three more spam messages and flags one more real message. The 95% bootstrap interval for the F1 difference is −0.007 to 0.027. It includes zero, so I don't claim a reliable improvement.

## 7. Near-duplicates

For each test message I find the most similar training message using character 3–5-gram TF-IDF. 45 test messages (4.4%) score 0.90 or higher. Without them, AP drops from 0.985 to 0.973 and F1 from 0.957 to 0.939. The cut-off is a rule of thumb, and this check changes nothing in training or model selection.

## 8. Reading the charts

- In class charts, **green is ham and blue is spam**.
- In the model comparison, **green is the selected model**, blue the others, and gray the dummy baseline.
- In the threshold chart, colors and line styles name metrics (precision, recall, F1), not classes.
- In the confusion matrices, green shading is the share within each true class, and dashed blue boxes mark the errors.
