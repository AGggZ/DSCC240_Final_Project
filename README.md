# arXiv Papers Before and After ChatGPT
CSC 240 Final Project · Team Cheese Cakies

Do arXiv abstracts become less specific after ChatGPT? We compare papers from Jan 2020–Nov 2022 (pre) and Jul 2023–Sep 2025 (post).

## Files
Run the notebooks in order; each uses the previous one's output.

| File | What it does |
|---|---|
| `arxiv-metadata-oai-snapshot.json` | arXiv metadata from [Kaggle](https://www.kaggle.com/datasets/Cornell-University/arxiv). Too big for GitHub: download it into this folder |
| `01_Data_Preprocessing.ipynb` | Picks the papers in both windows, cleans the abstracts → `abstracts_clean.csv.gz` |
| `02_Feature_Engineering.ipynb` | Counts numbers/units, hedging words, and promotional words per abstract → `features_abstracts.csv.gz` |
| `03_Clustering.ipynb` | K-means clusters of abstracts, pre vs. post |
| `04_Linear_Regression.ipynb` | Regression: did specificity change in each field? Also a pre/post classifier |
| `05_Logistic_Regression_Classification.ipynb` | Logistic regression classifying papers as pre or post |
