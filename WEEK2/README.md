<div align="center">

# 🧹 Titanic DataPrep: From Raw to Ready
### Week 2: Prepare the Data
**By Roshini J**

![Python](https://img.shields.io/badge/Python-3-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-preprocessing-F7931E) ![Split](https://img.shields.io/badge/split-80%2F20-green) ![Colab](https://img.shields.io/badge/Google-Colab-orange)

[Open in Colab](https://colab.research.google.com/drive/1EaBBDfdUDxpoIPoQ8dFUctOo6HvFGdvP) · [View Notebook](Week2_Prepare_Data.ipynb)

</div>

---

## 📌 Overview
A model learns only as well as its data allows. This week I cleaned, encoded, scaled and split the Titanic data so it is ready for training.

## 🔄 Pipeline
`Raw data → Select features → Split 80/20 → Fill missing → Encode → Scale`

## ⚙️ Preparation Steps
| Step | Action | Reason |
|---|---|---|
| 1 | Added FamilySize | Combines SibSp and Parch |
| 2 | Dropped PassengerId, Name, Ticket, Cabin | IDs, free text or mostly empty |
| 3 | Split the data | Keeps test data unseen |
| 4 | Filled Age with median (28.5) | Median resists extreme values |
| 5 | Filled Embarked with S | Most common port |
| 6 | Label encoded Sex | Two categories |
| 7 | One-hot encoded Embarked | Ports have no order |
| 8 | Standardised Age, Fare, FamilySize | Puts them on a similar scale |

## ✂️ Train and Test Split
| Set | Rows | Share |
|---|---|---|
| Training | 712 | 80% |
| Testing | 179 | 20% |

**Why test on unseen data?** A model tested on rows it has already learned may just remember the answers. Unseen data shows whether it has learned general patterns.

**No data leakage:** fill values and scaling were learned from the training data only.

## ⭐ Top 5 Features
| Feature | Why it matters (training data) |
|---|---|
| Sex | Women 74.3% survived, men 18.5% |
| Pclass | 1st 64.9%, 2nd 44.7%, 3rd 24.3% |
| Fare | Median 26.0 for survivors, 10.5 for others |
| Age | Children under 12: 59.3%, overall: 38.3% |
| FamilySize | Families of 2 to 4 did better |

## 📸 Screenshots
### Missing Values
![Missing values](images/missing_values.png)

### Train and Test Split
![Train test split](images/train_test_split.png)

### Encoded Data
![Encoded data](images/encoded_data.png)

### Scaled Data
![Scaled data](images/scaled_data.png)

## 🚀 How to Run
1. Open the Colab link above
2. Click **Runtime → Run all**

## 📚 What I Learned
- Split before filling and scaling to avoid leakage
- Text must become numbers before most models can use it

---
<div align="center">Made with 💙 by Roshini J</div>
