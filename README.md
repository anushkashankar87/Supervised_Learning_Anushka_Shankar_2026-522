# Supervised Learning – Diabetes Notebooks

**Anushka Shankar** · Roll No. 2026/522

Practice notebooks for the Supervised Learning course, built on the **Pima Indians Diabetes** dataset.

## Data
| File | Description |
|---|---|
| `diabetes.csv` | The original Pima Indians Diabetes dataset: 768 patients, 8 health measurements and the `Outcome` (1 = diabetes, 0 = no diabetes). Missing measurements are recorded as **0**. |
| `diabetes_null_values.csv` | The same data with the physically impossible zeros in `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin` and `BMI` replaced by blanks, so they show up as missing values. |

**Source:** originally from the US National Institute of Diabetes and Digestive and Kidney Diseases; widely shared publicly via the UCI Machine Learning Repository and Kaggle ("Pima Indians Diabetes Database").

## Notebooks
Each notebook runs on its own, locally or through the **Open in Colab** badge at the top (the data is read straight from this repo).

| # | Notebook | Topics |
|---|---|---|
| 1 | `Supervised_Learning_Part_1_Data_Exploration_Anushka_Shankar_2026_522.ipynb` | Loading data; `head`, `tail`, `shape`, `info`, `describe`; target balance; finding hidden missing values stored as zeros |
| 2 | `Supervised_Learning_Part_2_Missing_Values_Anushka_Shankar_2026_522.ipynb` | Measuring and visualising gaps; dropping vs mean, median, group-wise and KNN imputation; missing indicators; fit-on-train rule; duplicates |
| 3 | `Supervised_Learning_Part_3_Pre_Processing_Pipelines_Anushka_Shankar_2026_522.ipynb` | IQR outliers for every column; features vs target; 75:25 split; `ColumnTransformer` + `Pipeline` with linear regression; cross-validation and `GridSearchCV` |
| 4 | `Supervised_Learning_Part_4_Data_Visualisation_Anushka_Shankar_2026_522.ipynb` | Skewness, outliers, spread, relationships, correlation heatmap; diabetes rates by age, BMI and glucose band; EDA checklist and classroom activity |
| 5 | `Supervised_Learning_Part_5_Linear_Regression_Anushka_Shankar_2026_522.ipynb` | Linear regression in depth: equation by hand, OLS summary, t/F tests, intervals, residual diagnostics, Breusch–Pagan, VIF, Durbin–Watson, influence, Ridge/Lasso |
| 6 | `Supervised_Learning_Part_6_Regression_Algorithms_Anushka_Shankar_2026_522.ipynb` | Simple vs multiple linear regression (BMI) and logistic regression (diabetes): probabilities, confusion matrix, precision/recall, screening threshold |

## Tools
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · statsmodels
