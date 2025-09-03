# 🎬 Movie Box Company Data Analysis

## 📌 Project Overview
This project explores the factors driving **movie success** using **Python**, **SQL**, and **Power BI**.  
The workflow involved:
- **Data Cleaning & Modeling** → SQL & Python (pandas, scikit-learn, XGBoost).  
- **Visualization & Business Insights** → Power BI.  
- **Prediction Model** → Machine Learning to classify movie success based on budget, revenue, popularity, and genre.

The primary goal was to uncover **key business insights** and build a **predictive model** that helps determine the financial success of a movie.

---

## 🛠 Tools & Technologies
- **Python** → Data preprocessing, feature engineering, and ML modeling.  
- **SQL** → Data extraction and cleaning.  
- **Power BI** → Interactive dashboards and trend analysis.  
- **Machine Learning** → Predictive modeling (XGBoost, Logistic Regression, Random Forest).

---

## 📊 Power BI Insights
From the visual analysis, the following **key insights** emerged:

1. **Language Dominance**  
   - English-language films significantly outperform others in both **frequency** and **profitability**.  

2. **Genre Matters**  
   - Adventure and Action dominate revenues and are most likely to fall into the **“Hit” ROI category**.  
   - Niche genres underperform financially.  

3. **Budget vs. Profitability**  
   - Larger budgets correlate with higher revenues, but **profitability depends on budget efficiency**.  
   - Several lower-budget films proved more profitable than big-budget ones.  

4. **Franchise & Brand Power**  
   - Sequels and franchise films (*Avatar, The Avengers, Jurassic World*) outperform stand-alone movies.  
   - **Brand recognition** is a critical success factor.  

5. **Overall Industry Success**  
   - Cumulative profits exceeded **$100bn**, showing the industry as a whole is financially strong.  

---

## 🤖 Machine Learning Model
To complement the BI insights, a predictive model was developed to determine **movie financial success**.

- **Definition of Success:** Revenue > Budget.  
- **Features Used:** Budget, popularity, genre, language, franchise, etc.  
- **Model Selection:** After testing multiple classifiers, **XGBoost** achieved the best performance.  

**Model Performance:**  
- **Best Model:** XGBoost  
- **ROC AUC Score:** `0.6922`  

This indicates the model has a **moderate ability** to distinguish between successful and unsuccessful movies, with room for improvement through feature engineering and additional data sources.

---
