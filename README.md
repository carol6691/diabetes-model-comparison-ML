# Diabetes Diagnosis Prediction Using Machine Learning

This project explores the prediction of **diabetes diagnosis** using multiple machine learning algorithms applied to clinical patient data. The objective is to compare different models and evaluate their ability to correctly classify patients as diabetic or non-diabetic.

The project combines analysis in **R (R Markdown)** and **Python (Artificial Neural Networks)**, providing a comprehensive end-to-end machine learning workflow.

---

## Project Overview

The goal of this project is to build predictive models to classify patients into:

* **0 = no diabetes**
* **1 = diabetes**

The analysis includes:

* Exploratory Data Analysis (EDA)
* Data preprocessing and standardization
* Training and evaluation of multiple machine learning models
* Comparison of model performance using multiple metrics

---

## Dataset

The dataset contains clinical variables related to diabetes risk:

* Pregnancies
* Glucose levels
* Blood pressure
* Skin thickness (triceps)
* Insulin levels
* BMI
* Diabetes pedigree function
* Age

Target variable:

* **Diagnosis (binary):**

  * 0 = no diabetes
  * 1 = diabetes

### Class imbalance

* ~65% non-diabetic patients
* ~35% diabetic patients

---

## Methodology

### 1. Exploratory Data Analysis (EDA)

* Statistical summaries
* Distribution plots (histograms, boxplots, barplots)
* Relationship between variables and diagnosis

---

### 2. Data Preprocessing

* Conversion of target variable to categorical
* Standardization of features (for kNN and ANN)
* Train/test split (67% / 33%) with stratification

---

## Machine Learning Models (R)

The following models were implemented in **R**:

### k-Nearest Neighbours (kNN)

* Tested values: k = 1, 3, 5, 7, 11
* Best trade-off: **k = 3**

### Naive Bayes

* Laplace smoothing (0 vs 1)
* No significant difference between models

### Support Vector Machines (SVM)

* Linear kernel
* Radial (RBF) kernel

### Decision Trees (C5.0)

* Without boosting
* With boosting (trials = 10)

### Random Forest

* ntree = 100
* ntree = 200

---

## Artificial Neural Networks (Python)

In addition to the R analysis, three **Artificial Neural Network (ANN)** models were implemented using **TensorFlow/Keras**.

### Data preparation

* Data exported from R (already standardized)
* Loaded into Python using pandas
* Target variable converted to binary (0/1)

### Model architectures

Three ANN architectures were tested:

#### Model 1

* Hidden layers: 12 → 6 neurons

#### Model 2

* Hidden layers: 20 → 10 neurons

#### Model 3

* Hidden layers: 20 → 10 → 5 neurons

All models:

* Activation: ReLU (hidden layers)
* Output: Sigmoid
* Loss: Binary Crossentropy
* Optimizer: Adam
* Epochs: 30

---

## Results

### Best overall model

The best performing model was:

--- **Random Forest (ntree = 200)**

* Accuracy: **0.7882**
* Kappa: **0.5137**
* Sensitivity: **0.6067**
* Specificity: **0.8855**

This model provides the best balance between detecting:

* diabetic patients (sensitivity)
* non-diabetic patients (specificity)

---

### ANN Performance

| Model | Accuracy | Kappa  | Sensitivity | Specificity |
| ----- | -------- | ------ | ----------- | ----------- |
| ANN 1 | 0.7490   | 0.4141 | 0.5169      | 0.8735      |
| ANN 2 | 0.7333   | 0.4038 | 0.5843      | 0.8133      |
| ANN 3 | 0.7529   | 0.4520 | 0.6292      | 0.8193      |

--- **ANN 3** achieved the highest sensitivity and best overall neural network performance.

---

## Key Insights

* Models are better at identifying **non-diabetic patients**
* Class imbalance negatively impacts detection of diabetic patients
* Random Forest provides the best overall balance

---

## Limitations

* Class imbalance (65% vs 35%)
* Single train/test split (no cross-validation)
* Limited feature set (no additional clinical context)

---

## Tech Stack

### R

* caret
* class (kNN)
* e1071 (Naive Bayes)
* C50 (Decision Trees)
* randomForest

### Python

* pandas
* numpy
* tensorflow / keras
* scikit-learn

---

## Author

**Carolina Lliberos**

