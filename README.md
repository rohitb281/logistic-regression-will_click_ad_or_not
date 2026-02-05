# 📊 Logistic Regression — Ad Click Prediction

A supervised machine learning project that uses **Logistic Regression** to predict whether a user will click on an online advertisement based on behavioral and demographic features.

This project demonstrates a full binary classification workflow including exploratory analysis, preprocessing, model training, and evaluation.

---

## 📌 Overview

This project analyzes an advertising dataset to predict the likelihood that a user clicks on an ad. A Logistic Regression model is trained using user activity and profile features, then evaluated using classification metrics.

The notebook walks through data exploration, visualization, model fitting, and performance measurement.

---

## 🎯 Objective

Predict whether a user will:

Click Ad ✅

Not Click Ad ❌

Based on features such as:
- Daily time spent on site
- Age
- Area income
- Daily internet usage
- Gender
- Timestamp features

---

## 🧠 Learning Type

**Supervised Learning — Binary Classification**

- Labeled dataset
- Probability-based classifier
- Linear decision boundary model

---

## 🧩 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Dataset

Advertising-style dataset containing user behavior and demographic attributes.

Target variable:

`Clicked on Ad (0 / 1)`

---

## 🔬 Project Workflow

### 1️⃣ Exploratory Data Analysis
- Feature distribution plots
- Pair plots
- Correlation checks
- Class balance analysis

---

### 2️⃣ Preprocessing
- Feature selection
- Train/test split
- Handling categorical variables (if present)

---

### 3️⃣ Model Training

Logistic Regression classifier used:

`sklearn.linear_model.LogisticRegression`

Model trained on training data and used to predict test outcomes.

---

### 4️⃣ Evaluation

Model evaluated using:

- Accuracy
- Confusion Matrix
- Classification Report
- Precision / Recall / F1-score

---

## 📈 Results
```
              precision    recall  f1-score   support

           0       0.96      0.98      0.97       162
           1       0.98      0.96      0.97       168

    accuracy                           0.97       330
   macro avg       0.97      0.97      0.97       330
weighted avg       0.97      0.97      0.97       330
```

---

## ⚙️ Key Concepts Demonstrated

- Logistic Regression
- Binary classification
- Probability-based prediction
- Feature relationship analysis
- Model evaluation metrics
- Linear classifiers

---

## ▶️ How to Run

### Clone repository

```bash
git clone https://github.com/rohitb281/logistic-regression-will_click_ad_or_not.git
cd logistic-regression-will_click_ad_or_not
```

### Install dependencies
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Launch notebook
```
jupyter notebook
```

### Open:
```
Logistic Regression Project.ipynb
```
- Run all cells.

---

## 🚀 Possible Improvements
- Feature scaling comparison
- Regularization tuning
- ROC–AUC analysis
- Cross-validation
- Threshold tuning
- Model comparison vs tree models

---

## ⚠️ Limitations
- Assumes linear decision boundary
- Sensitive to correlated features
- Performance depends on feature engineering

---

## 📄 License

Open for educational and portfolio use.

---

## 👤 Author

Rohit Bollapragada

GitHub: https://github.com/rohitb281
