# ML Laboratory Examination 2026
Roll number: ROLL_NUMBER (rename the folder and edit this line)

| Notebook | Task | Dataset (Kaggle) | File to place in `data/` |
|---|---|---|---|
| easy.ipynb | DS06: Gaussian Naive Bayes | https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset | heart.csv |
| moderate.ipynb | DS10: PCA + linear SVM | https://www.kaggle.com/datasets/uciml/glass | glass.csv |
| hard.ipynb | DS02: batch gradient descent | https://www.kaggle.com/datasets/spscientist/students-performance-in-exams | StudentsPerformance.csv |

## Run
1. `pip install -r requirements.txt`
2. Download the three CSV files into a `data/` folder next to the notebooks (datasets are not uploaded).
3. Run `jupyter notebook`, open each notebook and choose Restart & Run All.

## Note on saved outputs
The saved outputs were produced from public GitHub copies of these datasets:
- https://github.com/kb22/Heart-Disease-Prediction (303 rows)
- https://github.com/jbrownlee/Datasets (glass.csv)
- https://github.com/rashida048/Datasets (StudentsPerformance.csv)

Re-run with the Kaggle files and check that the written interpretations still match, then update this section.

## Decisions
- random_state=42, 80:20 split; stratified for classification.
- Duplicates removed before splitting.
- Imputation, scaling and PCA fitted on training folds only.
- Model selection uses cross-validation, never the test set.
