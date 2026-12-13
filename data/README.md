# Data

The dataset is not included in this repository.

## How to get it

1. Download `spam.csv` from the [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) on Kaggle.
2. Place it in this `data/` folder.

This five-column export has 5,572 rows. The [UCI listing](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) reports 5,574, so the two should not be assumed identical.

## What the notebook does with it

It rejoins messages split across extra columns, decodes HTML escapes such as `&lt;`, removes exact duplicates, and then makes a stratified train/test split.

## Attribution

SMS Spam Collection by Almeida & Hidalgo (2011), [doi:10.24432/C5CC84](https://doi.org/10.24432/C5CC84), licensed CC BY 4.0.

The CSV is excluded from Git by `.gitignore`.
