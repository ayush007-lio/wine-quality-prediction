# 🍷 Wine Quality Prediction (Red Wine)

Predicting wine quality using data science and machine learning.

This project explores the **Wine Quality – Red Wine** dataset and builds predictive models to understand which physicochemical properties influence the quality of red wine. It combines **exploratory data analysis (EDA)**, **data preprocessing**, and **machine learning models** to estimate wine quality scores.

---

## 📌 Project Overview

Wine quality is influenced by several chemical characteristics such as acidity, sugar, alcohol, and sulphates. The goal of this project is to:

* Analyze key features affecting red wine quality
* Visualize relationships between chemical properties and quality
* Train machine learning models to predict wine quality
* Evaluate and compare model performance

This project is ideal for showcasing **end‑to‑end data science skills**.

---

## 📂 Dataset

* **Name:** Wine Quality – Red Wine
* **Source:** UCI Machine Learning Repository
* **Samples:** 1,599
* **Features:** 11 physicochemical attributes
* **Target:** Wine quality score (0–10)

### Features

* Fixed acidity
* Volatile acidity
* Citric acid
* Residual sugar
* Chlorides
* Free sulfur dioxide
* Total sulfur dioxide
* Density
* pH
* Sulphates
* Alcohol

---

## 🛠️ Tech Stack

* **Language:** Python 🐍
* **Libraries:**

  * NumPy
  * Pandas
  * Matplotlib
  * Seaborn
  * Scikit-learn
* **Environment:** Jupyter Notebook

---

## 🔍 Exploratory Data Analysis (EDA)

Key steps performed:

* Data cleaning and validation
* Statistical summary of features
* Correlation analysis
* Visualization using heatmaps, histograms, and box plots

EDA helped identify important factors such as **alcohol content**, **volatile acidity**, and **sulphates** as strong indicators of wine quality.

---

## 🤖 Machine Learning Models

The following models were implemented and evaluated:

* Linear Regression
* Logistic Regression (for classification variants)
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

### Evaluation Metrics

* Accuracy
* Mean Squared Error (MSE)
* R² Score
* Confusion Matrix (where applicable)

---

## 📈 Results & Insights

* Alcohol level shows a strong positive correlation with wine quality
* High volatile acidity negatively impacts quality
* Ensemble models (e.g., Random Forest) generally outperform basic models

These insights can help both **wine producers** and **data scientists** understand quality drivers better.

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/wine-quality-prediction.git
   ```
2. Navigate to the project directory:

   ```bash
   cd wine-quality-prediction
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook:

   ```bash
   jupyter notebook
   ```

---

## 📌 Project Structure

```
wine-quality-prediction/
│
├── data/
│   └── winequality-red.csv
├── notebooks/
│   └── wine_quality_analysis.ipynb
├── README.md

```

---

## 🎯 Future Improvements

* Hyperparameter tuning
* Feature engineering
* Model deployment using Flask or FastAPI
* Separate regression and classification pipelines

---

## 👤 Author

**Ayush**
Aspiring Data Scientist | Machine Learning Enthusiast

---

## ⭐ Acknowledgements

* UCI Machine Learning Repository
* Kaggle & open-source data science community

If you found this project helpful, feel free to ⭐ the repository!
