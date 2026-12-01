# AI-Based Predictive Maintenance

## Project Overview

This project uses Machine Learning algorithms to predict potential machine failures based on industrial sensor and operational data.

The main objective is to identify machine failures in advance and support predictive maintenance, reducing unexpected breakdowns and improving operational efficiency.

## Problem Statement

Unexpected machine failures can lead to production delays, increased maintenance costs, and reduced industrial productivity.

This project aims to build Machine Learning models that classify whether a machine is likely to experience a failure based on its operational parameters.

## Dataset

**Dataset:** AI4I 2020 Predictive Maintenance Dataset

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

The dataset contains synthetic industrial data representing real predictive maintenance scenarios.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## Project Workflow

1. Dataset Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Feature Selection
6. Train-Test Splitting
7. Model Building
8. Model Evaluation
9. Performance Comparison

## Machine Learning Algorithms

Two classification algorithms were implemented:

- Decision Tree Classifier
- Random Forest Classifier

## Model Performance

The following results were obtained during model evaluation:

| Metric | Decision Tree | Random Forest |
|---|---:|---:|
| Accuracy | 99.85% | 99.85% |
| Precision | 98.51% | 100% |
| Recall | 97.06% | 95.59% |
| F1 Score | 97.78% | 97.74% |

## Random Forest Confusion Matrix

| | Predicted No Failure | Predicted Failure |
|---|---:|---:|
| Actual No Failure | 1932 | 0 |
| Actual Failure | 3 | 65 |

## Conclusion

Both Decision Tree and Random Forest classifiers achieved high accuracy in predicting machine failures.

The Random Forest model achieved 100% precision, while the Decision Tree model achieved slightly higher recall and F1-score.

These results demonstrate the potential of Machine Learning techniques in predictive maintenance applications.

## Repository Contents

- `AI_Based_Predictive_Maintenance.ipynb` – Complete project implementation.
- `ai4i2020.csv` – Dataset used for model development.
- `README.md` – Project documentation.

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Load the dataset.
4. Run the notebook cells sequentially.
5. View the analysis, visualizations, and model performance.

## Author

**AIML Undergraduate Student**

Interested in Machine Learning, Artificial Intelligence, Data Analysis, and Technology.
