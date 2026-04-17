# Breast Cancer Classification using Logistic Regression

## Overview

This project implements a supervised machine learning pipeline to classify breast tumors as **benign (0)** or **malignant (1)** using clinical and morphological features derived from tumor samples.

The workflow includes data cleaning, feature selection, model training, and evaluation, with a focus on balancing predictive performance and interpretability.

---

## Dataset

The dataset contains multiple quantitative features extracted from tumor cell nuclei (e.g., radius, texture, concavity, symmetry).

Each sample is labeled as:
- 0: Benign
- 1: Malignant

> Note: Several features are highly correlated because they are derived from similar measurements (e.g., radius, area, perimeter).

---

## Methodology

### 1. Data preprocessing
- Removal of non-informative variables (e.g., ID, empty columns)
- Encoding of the target variable (`diagnosis`) into binary format
- Identification of redundant features using correlation analysis (heatmap)

### 2. Feature selection
- Highly correlated variables (e.g., radius, area, perimeter) were reduced to avoid redundancy
- Variables with very low correlation with the outcome were removed
- A balanced subset of features was retained to preserve biological variability

> Note: Variance Inflation Factor (VIF) was explored but found to be overly restrictive for this dataset due to structural collinearity.

---

### 3. Train-test split
- Data was split into training (80%) and testing (20%) sets
- Stratification was applied to preserve class distribution

---

### 4. Feature scaling
- Standardization was performed using `StandardScaler`
- Scaling parameters were learned only from the training set to avoid data leakage

---

### 5. Model training
- A logistic regression model was trained using the scaled training data
- This model estimates the probability of malignancy for each sample

---

### 6. Model evaluation
Performance was assessed on the test set using:

- Accuracy
- Confusion matrix
- Precision, recall, and F1-score
- ROC curve and AUC

---

## Results

- **Accuracy:** ~0.96  
- **AUC:** ~0.997  

The model shows excellent discrimination between benign and malignant tumors.

### Confusion Matrix (default threshold = 0.5)

|                | Predicted Benign | Predicted Malignant |
|----------------|------------------|----------------------|
| Actual Benign  | 106              | 1                    |
| Actual Malignant | 5              | 59                   |

---

## Threshold adjustment

The default classification threshold (0.5) was adjusted to **0.3** to improve sensitivity:

|                | Predicted Benign | Predicted Malignant |
|----------------|------------------|----------------------|
| Actual Benign  | 106              | 1                    |
| Actual Malignant | 2              | 62                   |

This reduced false negatives (missed malignant cases) from **5 to 2**, which is clinically desirable.

---

## Key insights

- The dataset contains strong structural collinearity due to derived features.
- Strict multicollinearity filtering (e.g., VIF) can lead to excessive feature elimination.
- A combined approach using correlation analysis and domain reasoning is more appropriate.
- Logistic regression provides strong performance while remaining interpretable.
- Threshold tuning is critical in clinical contexts to balance sensitivity and specificity.

---

## Usage

The trained model can be used to estimate malignancy risk for new patients:

1. Collect the same input features
2. Apply the same scaling transformation
3. Compute the probability of malignancy
4. Classify using a chosen threshold (e.g., 0.3 for higher sensitivity)

---

## Technologies

- Python
- pandas
- numpy
- scikit-learn
- matplotlib / seaborn

---

## Author

Carlos  
Cancer Biology & Bioinformatics  