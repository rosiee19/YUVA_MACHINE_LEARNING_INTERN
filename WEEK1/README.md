<div align="center">

# 🚢 Titanic Explorer: Stories in the Data
### Week 1: Explore a Dataset
**By Roshini J**

![Python](https://img.shields.io/badge/Python-3-blue) ![pandas](https://img.shields.io/badge/pandas-EDA-150458) ![seaborn](https://img.shields.io/badge/seaborn-charts-4c72b0) ![Colab](https://img.shields.io/badge/Google-Colab-orange)

[Open in Colab](https://colab.research.google.com/drive/1mcl4fJTamEOBNMagS56Tbfqql8H5cCSF) · [View Notebook](Week1_Titanic.ipynb)

</div>

---

## 📌 Overview
Who had a better chance of surviving the Titanic? In this project I load the passenger data, check its quality and use charts to look for patterns. It is the first step of my machine learning internship.

## 🎯 Objectives
- Understand supervised and unsupervised learning
- Load a dataset with pandas
- Check shape, data types, missing values and statistics
- Visualise the data with matplotlib and seaborn

## 🧠 Supervised vs Unsupervised Learning
| | Supervised | Unsupervised |
|---|---|---|
| Data | Labelled | Unlabelled |
| Goal | Predict an answer | Find hidden patterns |
| Examples | Spam filtering, house prices | Customer grouping, unusual transactions |

📖 Reference: [IBM: What is machine learning?](https://www.ibm.com/in-en/think/topics/machine-learning)

## 🗂️ About the Dataset
891 rows and 12 columns. [Source](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

| Column | Meaning |
|---|---|
| Survived | 0 = No, 1 = Yes |
| Pclass | Ticket class (1, 2, 3) |
| Sex, Age | Passenger gender and age |
| SibSp, Parch | Family members aboard |
| Fare | Ticket price |
| Cabin, Embarked | Cabin number and boarding port |

## 🔍 Data Quality
| Column | Missing values |
|---|---|
| Cabin | 687 (77.1%) |
| Age | 177 (19.9%) |
| Embarked | 2 (0.2%) |

## 📊 Visual Insights

### Age Distribution
![Age histogram](images/age_histogram.png)

Most passengers with a recorded age were around 20 to 40 years old.

### Survival by Sex
![Survival by sex](images/survival_by_sex.png)

74.2% of women survived, compared with 18.9% of men.

### Survival by Class
![Survival by class](images/survival_by_class.png)

First class: 63.0%, second: 47.3%, third: 24.2%.

### Correlation Heatmap
![Correlation heatmap](images/correlation_heatmap.png)

Class has a negative link with survival (-0.34) and fare a positive one (0.26). Correlation does not mean cause.

## 🚀 How to Run
1. Open the Colab link above
2. Click **Runtime → Run all**

## 📚 What I Learned
- Always check missing values before modelling
- Charts show patterns that tables can hide

---
<div align="center">⭐ Next: Week 2, preparing the data</div>
