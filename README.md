# Machine-Learning-Classification
A supervised machine learning project to predict online learner course dropout using data preprocessing, exploratory data analysis, multiple classification algorithms, and hyperparameter tuning.
# Predicting Course Dropout Using Machine Learning Classification

## Project Overview

This project focuses on predicting whether an online learner is likely to drop out of a course using Machine Learning classification techniques.

The project is based on a hypothetical EdTech organization, **Lumina Online Academy**, which aims to identify learners at risk of dropping out and provide timely support to improve student retention.

The model uses learner profile information, assignment submission patterns, and platform activity data to predict course dropout.

## Problem Statement

The objective is to develop a supervised machine learning classification model that predicts whether a learner will drop out of an online course.

The target variable is `dropped_out`, which contains two classes:
- Yes – The learner drops out.
- No – The learner does not drop out.

## Dataset Description

The project uses the following datasets:

| Dataset | Description |
|---|---|
| learner_profile.csv | Learner demographic and academic information |
| assignment_submissions.csv | Assignment submission details and scores |
| platform_activity.csv | Learner platform activity information |
| dropped_out_labeled.csv | Historical learner data with dropout labels |
| dropped_out_to_predict.csv | Unlabeled learner records for prediction |

The datasets are connected using the common identifier `learner_id`.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Handling missing values and duplicate records
4. Exploratory Data Analysis (EDA) and visualization
5. Feature engineering and dataset merging
6. Encoding categorical variables
7. Feature scaling
8. Training and comparison of multiple classification algorithms
9. Hyperparameter tuning using GridSearchCV
10. Model evaluation and performance comparison
11. Generating dropout predictions for unlabeled learners

## Machine Learning Algorithms

Eight classification algorithms were explored and compared during model development.

The AdaBoost Classifier was selected for further optimization based on its dropout-class F1-score.

## Model Optimization and Evaluation

Hyperparameter tuning was performed using GridSearchCV to improve the performance of the selected AdaBoost model.

The tuned model used:
- Number of estimators: 50
- Learning rate: 0.01

**Final model evaluation results:**

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 72.2% |
| Precision (Dropout class) | 0.585 |
| Recall (Dropout class) | 0.673 |
| F1-score (Dropout class) | 0.626 |

The tuned model achieved a cross-validation F1-score of approximately 0.643.

## Final Prediction

The trained model was used to generate dropout predictions for 390 unlabeled learners.

The prediction results were saved as `dropout_predictions.csv`.

## Project Files

- `classification_project.ipynb` – Complete project implementation.
- `README.md` – Project documentation.
- Dataset CSV files – Input datasets, subject to sharing permission.
- `dropout_predictions.csv` – Generated prediction results, if included.

## Conclusion

This project demonstrates how supervised machine learning classification techniques can be applied to identify learners who are at risk of dropping out of online courses.

The results can help educational institutions identify at-risk learners and take appropriate steps to improve learner engagement and course completion.

---

**Project Category:** Machine Learning | Classification | EdTech
