# Breast Cancer Classification

A machine learning classification project using a cleaned tabular dataset and scikit-learn. The notebook explores data inspection, a stratified train/test split, cross-validation, Logistic Regression, Random Forest, and classification evaluation.

## Project files

- `advanced_breast_cancer_classification.ipynb` — Jupyter Notebook containing the analysis and model experiments.
- `breast_cancer_clean.csv` — dataset used by the notebook.

## Dataset

The CSV contains 520 rows and 6 columns: five numeric input features (`mean_radius`, `mean_texture`, `mean_perimeter`, `mean_area`, and `mean_smoothness`) and the binary target column `Outcome`. The inspected file has no missing values.

## Methods

- Data loading and exploratory inspection with pandas
- Stratified 80/20 train/test split
- 5-fold StratifiedKFold cross-validation for Logistic Regression
- Logistic Regression and Random Forest classifiers
- Confusion matrix, classification report, accuracy, and ROC-AUC
- Example prediction for a new input row

## Recorded results

Results below are copied from the notebook's saved outputs; they reflect this particular dataset split and run.

| Model | Test accuracy | Test ROC-AUC |
|---|---:|---:|
| Logistic Regression | 68.27% | 0.766 |
| Random Forest | 65.38% | 0.699 |

Logistic Regression 5-fold cross-validation on the training split recorded mean accuracy of 65.40% (± 5.90%) and mean ROC-AUC of 0.708 (± 0.039).

## Important notes

- The current notebook run records a `ConvergenceWarning` for Logistic Regression. Feature scaling and a higher iteration limit may improve convergence, but this repository preserves the submitted experiment and its recorded results.
- The target column is named `Outcome`; confirm the dataset's original label definition before interpreting class 0 or class 1 clinically.
- This is an educational machine learning exercise, not a medical diagnostic tool. It must not be used for clinical decisions or patient care.

## Requirements

Install the main Python dependencies:

```bash
python -m pip install numpy pandas scikit-learn jupyter
```

## Run the notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/amirabbastorkashvand/machine-learning-projects.git
   cd machine-learning-projects
   ```
2. Install the dependencies listed above.
3. Keep `advanced_breast_cancer_classification.ipynb` and `breast_cancer_clean.csv` in the same directory.
4. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook
   ```

## Repository structure

```text
machine-learning-projects/
├── README.md
├── advanced_breast_cancer_classification.ipynb
└── breast_cancer_clean.csv
```
