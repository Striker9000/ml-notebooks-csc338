# ML Notebooks (CSC338)

Jupyter notebooks covering the core data science and machine learning workflow: NumPy and pandas basics, descriptive statistics, linearity and correlation, regression, classification, hyperparameter tuning with cross-validation, a content-based recommender, and a final matchmaking project.

Coursework for CSC338, University of Advancing Technology, Summer 2025.

## What's inside

| Notebook | Topic | Data |
|---|---|---|
| `01_python_data_basics.ipynb` | NumPy arrays, pandas DataFrames, filtering, matplotlib and seaborn plots | Titanic via `seaborn.load_dataset` |
| `02_descriptive_statistics.ipynb` | Mean, median, mode, skewness, variance, IQR, box and violin plots | Small inline samples |
| `03_ecommerce_linearity_analysis.ipynb` | Scatter plots, best-fit line, Pearson correlation | [E-Commerce Sales Analysis](https://www.kaggle.com/datasets/fahmidachowdhury/e-commerce-sales-analysis) (Kaggle) |
| `04_regression_world_education.ipynb` | Linear Regression, Decision Tree and Random Forest regressors, feature importance | `world-education-data.csv`, provided in course materials |
| `05_classification_bank_marketing.ipynb` | KNN (choosing K), Logistic Regression with one-hot encoding, Decision Tree, ROC/AUC comparison | `bank.csv` from the UCI Bank Marketing dataset |
| `06_hyperparameter_tuning_iris.ipynb` | K-NN accuracy vs K, Random Forest `n_estimators` x `max_depth` heatmap, 5-fold CV | Iris (scikit-learn built-in) |
| `07_book_recommender.ipynb` | Content-based recommender with `CountVectorizer` and cosine similarity | Inline list of books |
| `08_final_matchmaking_models.ipynb` | Final project: dating-profile EDA, household income t-test, Random Forest classifier (wants kids) and regressor (Sexual Market Value score), cosine-similarity matching against a reference profile | Custom profile dataset built for the project (not included; names in outputs are fictional) |

## How to run

```
pip install -r requirements.txt
jupyter notebook
```

Datasets are not included. Notebooks that read a CSV expect it in a `data/` folder next to the notebooks (for example `data/bank.csv`). Notebooks 01, 02, 06, and 07 run without a manual download (01 pulls a seaborn sample dataset, so it needs internet). Saved outputs are kept, so you can read the results without running anything.

## Results

From the saved notebook outputs:

- **Regression (04):** Linear Regression predicting tertiary enrollment, test R-squared 0.817. Decision Tree (max_depth 4) predicting adult literacy, train R-squared 0.935, test R-squared 0.867. Primary pupil-teacher ratio carried about 78% of the tree's feature importance.
- **Classification (05):** On a 30% test split, accuracy was 0.888 (Logistic Regression), 0.871 (KNN), and 0.887 (Decision Tree), with AUC of 0.59, 0.56, and 0.59. The classes are imbalanced (about 89% "no"), so accuracy is close to the majority baseline and the AUC numbers tell the real story.
- **Final project (08):** On a 50-row dataset neither model generalized: the wants-kids classifier reached 0.27 accuracy on a 15-row test split, and the SMV regressor had test R-squared -0.03 (MAE 1.03). The cosine-similarity matching is the working piece; the top match scored 0.57.

## Author

Tyshaun Moore

## License

MIT. See `LICENSE`.
