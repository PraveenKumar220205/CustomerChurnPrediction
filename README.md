# 🔍 Customer Churn Prediction

## 📌 Overview
Built a classification model using Scikit-learn to predict telecom customer 
churn on a dataset of 7,000+ records.

---

## 🎯 Model Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~80% |
| Decision Tree | ~79% |
| Random Forest (Tuned) | ~88% ✅ Best |

---

## 📊 Model Accuracy Comparison
![Model Accuracy](outputs/model_accuracy_comparison.png)

---

## 📈 Confusion Matrix
![Confusion Matrix](outputs/confusion_matrix.png)

---

## 🔑 Top Features Driving Churn
![Feature Importance](outputs/feature_importance.png)

---

## 📉 Churn Distribution in Dataset
![Churn Distribution](outputs/churn_distribution.png)

---

## 🛠️ Tools & Libraries
- Python 3
- Scikit-learn (Logistic Regression, Decision Tree, Random Forest)
- Pandas, NumPy (Data processing)
- Seaborn, Matplotlib (Visualization)
- Jupyter Notebook

---

## 📂 Project Structure
CustomerChurnPrediction/
├── data/ ← Dataset
├── notebooks/ ← Full Jupyter notebook
├── models/ ← Saved Random Forest model
└── outputs/ ← All charts and visualizations

---

## 📁 Dataset
[Telco Customer Churn - Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## 🚀 How to Run
1. Clone this repo
2. Install requirements: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
3. Open `notebooks/churn_prediction.ipynb`
4. Run all cells top to bottom