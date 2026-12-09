# DSCC240_Final_Project
## Data Preprocessing (Lynne) — `01_Data_Preprocessing.ipynb`
Needs `arxiv-metadata-oai-snapshot.json` (Kaggle) in this folder.

**Abstracts**
1. Read all 3.2M papers; field = primary category (8 fields, all physics archives → `physics`); date = v1.
2. Keep two windows: pre = Jan 2020–Nov 2022, post = Jul 2023–Sep 2025.
3. Drop pre papers revised after ChatGPT (the stored abstract is the latest version).
4. Clean text: LaTeX math → `[MATH]` (kept in `math`), citations removed, URLs → `[URL]`, LaTeX commands/accents fixed, line breaks joined.
5. Drop withdrawn, < 30 words, non-English, and duplicate abstracts.
6. Save `abstracts_clean.csv.gz` (on Drive, too big for GitHub). Use `abstract` for features; numbers written in LaTeX are in `math`.
