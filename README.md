# 🚀 Spaceship Titanic – Kaggle Competition

## 📌 Overview
This repository contains my solution for the **Kaggle Spaceship Titanic Classification Competition**, where the objective is to predict whether passengers were transported to an alternate dimension after a spacetime anomaly.

With careful feature engineering and a CatBoost-based machine learning model, I achieved a **Top ~3% ranking (Rank 72 out of 2584 participants)** on the public leaderboard.

---

## 🏆 Performance
- **Public Leaderboard Accuracy:** ~0.812  
- **Leaderboard Rank:** 72 / 2584  
- **Cross-Validation Accuracy:** ~0.90 (5-Fold Stratified CV)

---

## 🧠 Approach & Methodology

### 🔹 Feature Engineering
Key engineered features include:
- Passenger group analysis (`Group`, `GroupSize`, `IsAlone`)
- Spending behavior (`TotalSpend`, `NoSpend`)
- Domain-driven interaction (`CryoSleep × NoSpend`)
- Cabin decomposition (`Deck`, `CabinNum`, `Side`)
- Demographic patterns (`IsChild`, `IsSenior`)
- Name-based feature (`NameLength`)

---

### 🔹 Model Selection
- **Algorithm:** CatBoostClassifier  
- **Why CatBoost?**
  - Native handling of categorical features
  - Strong performance on structured/tabular datasets
  - Reduced preprocessing complexity

---

### 🔹 Validation Strategy
- 5-Fold **Stratified Cross-Validation**
- Optimized hyperparameters for generalization
- Focus on stability over leaderboard overfitting

---


## ⚙️ How to Run
1. Clone this repository  
2. Download the dataset from Kaggle  
3. Update dataset paths in the notebook  
4. Run all cells to generate `submission.csv`

---

## 📈 Key Learnings
- Importance of domain-aware feature engineering
- Handling categorical data effectively with CatBoost
- Understanding the difference between CV accuracy and leaderboard performance
- Building stable models without relying on data leakage

---

## 🔗 Competition Link
https://www.kaggle.com/competitions/spaceship-titanic

---

