# Fraud Detection Using XGBoost

This project aims to build a machine learning model to detect fraudulent financial transactions using real-world-like simulation data.

---

## 📊 Dataset Summary

- **Total Rows**: ~6.3 million
- **Features**: 10
- **Target Variable**: `isFraud` (1 = fraud, 0 = not fraud)
- **Transaction Types**: `PAYMENT`, `TRANSFER`, `CASH_OUT`, `DEBIT`, `CASH_IN`

> Note: Due to size and confidentiality, the dataset is **not included** in this repository.

---

## 🔍 Project Objectives

1. Clean the dataset — handle missing values, duplicates, outliers, multicollinearity.
2. Build a predictive model for fraudulent transactions.
3. Evaluate model performance with proper metrics.
4. Identify key features influencing fraud.
5. Recommend fraud prevention strategies.

---

## 🧹 Data Cleaning Steps

- Removed duplicate rows.
- Dropped non-numeric ID columns (`nameOrig`, `nameDest`).
- Addressed multicollinearity by removing:
  - `newbalanceOrig` (correlated with `oldbalanceOrg`)
  - `newbalanceDest` (correlated with `oldbalanceDest`)
- Categorical feature (`type`) was one-hot encoded.

---

## 🧠 Model Used

Used **XGBoost**, a powerful gradient boosting algorithm, ideal for imbalanced classification problems like fraud detection.

**Key Techniques**:
- `scale_pos_weight` used to address class imbalance
- Trained using 80/20 split
- Evaluated using confusion matrix, classification report, and ROC AUC

---

## 📈 Model Performance

- **ROC AUC Score**: 0.999
- **Recall (Fraud Class)**: 0.99
- **Precision (Fraud Class)**: 0.23
- **Confusion Matrix**:
```
[[1265238 5539]
[ 19 1620]]
```


> ⚠️ The model favors **recall** over precision — ideal for catching fraud at the cost of more false positives.

---

## 🔑 Key Features Predicting Fraud

- `amount`
- `type_TRANSFER`, `type_CASH_OUT`, `type_PAYMENT`
- `oldbalanceOrg`

These features were identified as the most important by the XGBoost model.

---

## 🔐 Recommendations for Prevention

- Implement real-time monitoring with fraud scores
- Flag high-value transfers (e.g., > 200,000)
- Use two-factor authentication for suspicious activity
- Review accounts with unusual balance patterns

---

## ✅ Success Metrics

After implementing fraud detection:
- Monitor drop in fraudulent transactions
- Compare fraud loss before/after
- Track false positives to fine-tune the model

---

## 💻 How to Run

1. Clone this repo:
```bash
 git clone https://github.com/DivyanshiRw/Fraud-Detection.git
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open and run the notebook:
```bash
jupyter notebook fraud_detection.ipynb
```

