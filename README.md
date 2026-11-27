# ML Lab — Six Offline Programs

Six independent Jupyter notebooks for Part B of the ML lab exam. Run each notebook top to bottom with **Shift+Enter**. The programs do not fetch data or install packages during execution.

| Question | Notebook | Local files required inside `data/` |
| --- | --- | --- |
| 1 Wine quality | `01_wine_quality.ipynb` | `winequality-red.csv`, `winequality-white.csv` |
| 2 Heart disease | `02_heart_disease.ipynb` | `processed.cleveland.data` |
| 3 Parkinson's | `03_parkinsons_knn.ipynb` | `parkinsons.data` |
| 4 Breast cancer | `04_breast_cancer_pca_svm.ipynb` | `wdbc.data` |
| 5 Human activity | `05_human_activity_rf_extra_trees.ipynb` | `UCI HAR Dataset/train/X_train.txt`, `train/y_train.txt`, `test/X_test.txt`, `test/y_test.txt` |
| 6 Spambase | `06_spambase_naive_bayes.ipynb` | `spambase.data` |

## Offline setup

1. Before the exam, download and **extract** all six UCI datasets. Place the files in a `data` folder beside these notebooks, preserving the activity dataset's `UCI HAR Dataset/train` and `test` folders.
2. Copy the notebooks and `data` folder to a USB drive. On the lab computer, use a Python environment with pandas, numpy, matplotlib, seaborn and scikit-learn already installed. You cannot install missing packages without internet unless you bring offline installers.
3. Open one notebook in Jupyter, check that the first setup cell prints the correct `data` folder path, then use **Kernel → Restart & Run All**.

Dataset files are not committed here. Each notebook is standalone and uses only local paths. The first two follow the supplied classmate programs with fixes for numeric wine type, missing values and probability-based ROC-AUC.
