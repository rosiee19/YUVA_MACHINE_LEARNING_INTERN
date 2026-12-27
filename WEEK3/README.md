<div align="center">

# 📊 Week 3: Train Two Models

**Customer churn prediction: Logistic Regression vs Random Forest**

![Python](https://img.shields.io/badge/Python-3-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![Colab](https://img.shields.io/badge/Google-Colab-yellow)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rosiee19/intern-circle-week3/blob/main/week3_train_two_models.ipynb)

</div>

## 🎯 Objective
Predict whether a telecom customer will churn and compare two models.

## 🗂️ Dataset
[IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d): 7,043 rows, 21 columns, 26.5% churn.

## ⚙️ Method
Preprocessing pipeline → stratified 80/20 split → 5-fold cross-validation → test evaluation.

## 🏆 Results
| Model | Accuracy | Precision | Recall | F1 | CV F1 |
|---|---|---|---|---|---|
| **Logistic Regression** | **0.806** | 0.657 | **0.559** | **0.604** | **0.592** |
| Random Forest | 0.801 | **0.661** | 0.511 | 0.576 | 0.574 |

**Winner: Logistic Regression.** It catches more churners and has the higher F1 score.

## 🖼️ Visuals
![Confusion matrices](week3_confusion_matrix.png)
![Model comparison](week3_model_comparison.png)

## ▶️ Run it
Open the Colab badge above and choose **Runtime → Run all**.

## 👩‍💻 Author
**Roshini J** · [@rosiee19](https://github.com/rosiee19)
