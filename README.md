# Student Performance Analysis & Prediction

A beginner-friendly data science project that explores student academic performance and applies machine learning to analyze and predict final grades.

## Project Overview

This notebook uses the UCI student alcohol-consumption dataset (student mathematics data) to explore student grades, clean the data, and build machine-learning models.

## What the notebook does

- Loads and explores the dataset
- Checks missing values and duplicate records
- Cleans the data and encodes categorical columns
- Visualizes final-grade distributions
- **Linear Regression:** predicts final marks (`G3`) from first- and second-period grades (`G1`, `G2`)
- **Logistic Regression:** classifies students as passing (`G3 >= 10`) or not passing
- **K-Means Clustering:** groups students using `G1`, `G2`, and `G3`
- Evaluates models using regression metrics and classification metrics
- Saves a cleaned dataset as `cleaned_student_performance.csv`

## Dataset

The notebook downloads the dataset using Kaggle's API from the `uciml/student-alcohol-consumption` dataset. It uses the mathematics dataset file (`student-mat.csv`).

## Requirements

- Python 3
- Jupyter Notebook or Google Colab
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Kaggle API (for downloading the dataset)

## How to run

1. Clone or download this repository.
2. Open `Student_Performance_Analysis_&_Prediction.ipynb` in Jupyter Notebook or Google Colab.
3. If using the Kaggle download cell, configure your Kaggle API credentials (`kaggle.json`) in the environment as the notebook expects.
4. Run the notebook cells from top to bottom.

## Machine-learning methods

| Method | Purpose | Input features |
|---|---|---|
| Linear Regression | Predict final numeric grade (`G3`) | `G1`, `G2` |
| Logistic Regression | Predict pass/fail (`G3 >= 10`) | `G1`, `G2` |
| K-Means | Group students by grade patterns | `G1`, `G2`, `G3` |

## Evaluation

The notebook reports:

- Regression: MAE, MSE, and R² score
- Classification: accuracy, confusion matrix, and classification report
- Visual comparisons and cluster summaries

## Output

The notebook creates `cleaned_student_performance.csv` after data cleaning and analysis.

## Notes

- The notebook is designed for learning and demonstration.
- Model predictions are based on the grade features used in the notebook and should not be interpreted as a complete assessment of a student.

## Author

Student project
