# steel-plates-fault-classification

An Industrial Machine Learning Project for Multiclass Classification of Steel Plate Surface Defects

1. Project Overview

Quality inspection is an essential part of steel manufacturing. Detecting and classifying surface defects can help improve product quality and support automated inspection systems.

This project applies machine learning techniques to classify steel plate surface defects based on numerical features extracted from the inspection process.

The objective is to compare different classification algorithms and evaluate their ability to distinguish between seven types of surface defects.

Problem Type: Multiclass Classification

2. Dataset

The project uses the Steel Plates Faults dataset from the UCI Machine Learning Repository.

- Source: "UCI – Steel Plates Faults Dataset" (https://archive.ics.uci.edu/dataset/198/steel+plates+faults)
- Number of Samples: 1,941
- Number of Input Features: 27
- Number of Target Classes: 7
- Missing Values: None
- Duplicate Records: None

Defect Categories

The target variable consists of seven mutually exclusive classes:

1. Pastry
2. Z_Scratch
3. K_Scratch
4. Stains
5. Dirtiness
6. Bumps
7. Other_Faults

Each observation belongs to exactly one defect category.

3. Methodology

The project workflow includes the following stages:

3.1 Data Inspection

- Dataset structure and feature analysis
- Missing-value and duplicate checks
- Target class distribution analysis

3.2 Exploratory Data Analysis

- Statistical summaries
- Feature distribution analysis
- Investigation of class imbalance
- Feature correlation analysis

3.3 Data Preprocessing

- Stratified train-test splitting
- Percentile-based outlier clipping
- Feature scaling where appropriate

Outlier thresholds are calculated using training data and subsequently applied to both training and test sets to reduce preprocessing leakage.

3.4 Feature Engineering

Additional features are constructed to investigate whether engineered information can improve classification performance.

3.5 Model Development

Three tree-based classification algorithms are implemented and compared:

- Random Forest
- XGBoost
- LightGBM

4. Model Evaluation

Model performance is evaluated using multiple classification metrics:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Confusion Matrix

Macro F1-score is particularly important because the dataset contains imbalanced defect classes.

Preliminary Results

Model| Accuracy| Macro F1-score
Random Forest| 81%| 0.81
XGBoost| 81%| 0.83
LightGBM| 78%| 0.81

Current best-performing model: XGBoost, based on Macro F1-score.

The outlier-handling procedure was revised and the models were retrained. The reported evaluation metrics remained unchanged after this modification.

Note: These are preliminary results. Further validation of the cross-validation and neural network evaluation procedures is required before reporting the final performance.

5. Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

6. Repository Structure

steel-plates-fault-classification/
│
├── steel_plates_fault_classification.ipynb
├── README.md
└── .gitignore

7. Limitations

- The dataset contains 1,941 observations, which limits the amount of available training data.
- The target classes are imbalanced.
- The dataset consists of numerical features rather than raw steel surface images.
- The results represent performance on this dataset and do not necessarily reflect real-world industrial deployment performance.

8. AI-Assisted Development

AI tools were used as development and learning assistants during this project.

The implementation, code logic, analytical workflow, and model evaluation procedures were reviewed during development. AI assistance was used to support coding and troubleshooting, while methodological decisions and interpretation of results were examined as part of the project workflow.

9. Project Objective

Beyond achieving a high classification score, this project aims to develop a rep


roducible machine learning workflow for an industrial quality-control problem, with emphasis on data preprocessing, model comparison, and reliable evaluation.

---

Domain: Materials Engineering | Steel Manufacturing | Industrial Data Analytics | Machine Learning
