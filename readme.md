# 🚀 Spaceship Titanic - Machine Learning Classification

## 📌 Overview

This project predicts whether a passenger aboard the **Spaceship Titanic** was transported to another dimension using machine learning.

The project follows a complete end-to-end workflow:

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Engineering
- Model Training
- Hyperparameter Tuning
- Kaggle Submission

---

## 📂 Dataset

Dataset: **Kaggle - Spaceship Titanic**

**Target**

- `Transported`
  - `True` → Passenger was transported
  - `False` → Passenger was not transported

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost

---

## 📊 Exploratory Data Analysis

Key findings:

- Target classes are nearly balanced (~50/50).
- All features contain less than **3% missing values**.
- Spending features are highly right-skewed with many zero values.
- **CryoSleep** is one of the strongest predictors of transportation.
- Passengers with high **RoomService**, **Spa**, and **VRDeck** spending are less likely to be transported.

---

## 🧹 Data Cleaning

- Split `PassengerId` into **Group** and **IdMember**
- Split `Cabin` into **Deck**, **Num**, and **Side**
- Extract passenger **LastName**
- Fill missing categorical values with `"Unknown"`
- Impute missing numerical values using domain knowledge and grouped statistics:
  - Spending = **0** for passengers in **CryoSleep**
  - Spending = **0** for children (0–12 years old)
  - Remaining spending values filled using **VIP median**
  - Age filled using **HomePlanet** median and overall median
  - Cabin number filled using **Group**, **Deck**, then global median

---

## ⚙️ Feature Engineering

Created several new features:

- **TotalSpend**
- **NoSpending**
- **GroupSize**
- **IsSolo**
- **FamilySize**
- **AgeGroup**

---

## 🔠 Feature Encoding

- **Ordinal Encoding**
  - CryoSleep
  - VIP
  - Deck
  - Side
  - AgeGroup

- **One-Hot Encoding**
  - HomePlanet
  - Destination

---

## 🤖 Model

**CatBoostClassifier**

Hyperparameter tuning:

- RandomizedSearchCV
- Stratified 5-Fold Cross Validation
- Accuracy as the evaluation metric

Tuned parameters:

- iterations
- depth
- learning_rate
- l2_leaf_reg

---

## 🏆 Result

- **Best cross-validation accuracy: 81.26%** (stratified 5-fold, tuned CatBoost)

---

## 📁 Project Structure

```
.
├── train.csv              # Kaggle training data
├── test (1).csv           # Kaggle test data
├── 1_EDA.ipynb            # Exploratory data analysis
├── 2_DC_PR_FE.ipynb       # Data cleaning, preprocessing, feature engineering
├── 3_BuildModel.ipynb     # CatBoost tuning and prediction
├── submission.csv         # Kaggle predictions
└── readme.md
```

---

## 🚀 Workflow

```
Data
   │
EDA
   │
Data Cleaning
   │
Feature Engineering
   │
Encoding
   │
CatBoost
   │
Hyperparameter Tuning
   │
Prediction
```

---

## 💡 Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning
- Missing Value Imputation
- Feature Engineering
- Data Visualization
- Cross Validation
- Hyperparameter Tuning
- CatBoost
- Machine Learning Classification

---

## ▶️ How to Run

```bash
git clone https://github.com/binhhy14/SpaceShip.git
cd SpaceShip
pip install pandas numpy matplotlib seaborn scikit-learn catboost jupyter
```

Run the notebooks in order: `1_EDA.ipynb` → `2_DC_PR_FE.ipynb` → `3_BuildModel.ipynb`.
