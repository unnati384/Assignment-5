# Assignment-5
# Employee Attrition Prediction using Decision Tree and Random Forest

## Objective

The objective of this project is to predict employee attrition using Machine Learning classification algorithms. This project compares the performance of Decision Tree and Random Forest classifiers to determine which model provides better prediction accuracy for employee attrition.

---

## Dataset

**IBM HR Analytics Employee Attrition & Performance Dataset**

Kaggle Link:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

> **Note:** The dataset is not included in this repository. Please download it from the Kaggle link above.

---

## Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Methodology

### 1. Data Understanding
- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified numerical and categorical features.
- Identified the target variable (Attrition).
- Displayed dataset information and summary statistics.

### 2. Data Preprocessing
- Checked for missing values.
- Removed unnecessary columns:
  - EmployeeCount
  - EmployeeNumber
  - Over18
  - StandardHours
- Encoded categorical variables using LabelEncoder.
- Split the dataset into 80% training and 20% testing sets.

### 3. Model Development

Two machine learning models were developed:

- Decision Tree Classifier
- Random Forest Classifier (100 Estimators)

Both models were trained using the same training dataset.

### 4. Model Evaluation

The following evaluation metrics were used:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Feature Importance was also generated for the Random Forest model.

---

## Results

The Random Forest classifier generally performed better than the Decision Tree classifier.

Random Forest achieved:

- Higher Accuracy
- Better Precision
- Better Recall
- Better F1-Score
- More stable predictions

Decision Tree was simpler but more prone to overfitting.

---

## Model Comparison

| Model | Advantages | Limitations |
|--------|------------|-------------|
| Decision Tree | Easy to understand and visualize | Can easily overfit the training data |
| Random Forest | Higher accuracy and better generalization | More computationally expensive and less interpretable |

---

## Conclusion

This project compared Decision Tree and Random Forest classifiers for predicting employee attrition using the IBM HR Analytics dataset. After preprocessing the data, both models were trained and evaluated using Accuracy, Precision, Recall, and F1-Score. The Random Forest model generally performed better because it combines multiple decision trees, reducing overfitting and improving prediction accuracy. Decision Trees are simple and easy to interpret but may not generalize well on unseen data. Although Random Forest requires more computational resources and is less interpretable, it provides more reliable and robust predictions. Therefore, Random Forest is the preferred model for employee attrition prediction.

---

## Repository Structure

```
Assignment-5/
│
├── Assignment-5.ipynb
├── README.md
└── requirements.txt
```

---

## Requirements

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## Author

Submitted as **AI-ML Assignment 5**

Topic:
**Employee Attrition Prediction using Decision Tree and Random Forest Classification**
