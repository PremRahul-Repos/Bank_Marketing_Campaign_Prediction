# 🏦 Bank Marketing Campaign Analysis & Prediction

A machine learning project that helps banks identify which customers are most likely to subscribe to term deposits, turning marketing campaigns into data-driven decisions.

## 🎯 What This Project Does

Banks spend a lot of money on telemarketing campaigns, but not every customer is equally likely to subscribe. This project analyzes past campaign data to predict who's worth calling, helping marketing teams work smarter instead of harder.

The challenge? Only about 11% of customers actually subscribe, making this a classic imbalanced classification problem. Simple accuracy won't cut it here.

## 💡 Key Highlights

- **Real business impact**: Built with actual marketing constraints in mind, not just ML metrics
- **Smart threshold tuning**: Adjustable predictions based on whether you want more reach or higher conversion
- **Handles imbalanced data**: Used class weighting and tested SMOTE to deal with the 89-11 class split
- **Actionable insights**: Not just predictions, but clear recommendations for the marketing team

## 🔍 What I Discovered

Through exploratory data analysis, I found some interesting patterns:

- Age matters, but not in the way you'd think
- Customers previously contacted in successful campaigns are gold
- More calls ≠ better results (there's a sweet spot)
- Economic indicators like employment rates and interest rates affect subscription likelihood
- Call duration predicts outcomes, but I dropped it to avoid data leakage

## 🛠️ Tech Stack

**Core Tools:**
- Python 3.x
- Jupyter Notebook

**Data & Analysis:**
- Pandas, NumPy
- Matplotlib, Seaborn

**Machine Learning:**
- Scikit-learn
- XGBoost
- Imbalanced-learn

## 📊 My Approach

### 1. Data Preprocessing
- Cleaned and encoded categorical variables
- Handled the infamous `pdays = 999` (customers never contacted before)
- Dropped features that would cause data leakage
- Applied class weights to address imbalance

### 2. Model Development
I tested three different approaches:

**Logistic Regression** → Simple baseline for interpretability  
**Random Forest** → Tested with and without SMOTE  
**XGBoost** → Winner! Best balance of performance and flexibility

### 3. Evaluation Strategy
I didn't just chase accuracy. Instead, I focused on:
- **Precision**: When we predict "yes", how often are we right?
- **Recall**: What percentage of actual subscribers are we catching?
- **F1-Score**: The balance between the two
- **ROC-AUC**: Overall model discrimination ability

### 4. Threshold Tuning
This was crucial. By adjusting the decision threshold, the bank can:
- Use a **higher threshold** (0.6+) when resources are limited → call fewer people, higher conversion
- Use a **lower threshold** (0.3-0.4) for broader campaigns → reach more potential subscribers

## 🎯 Final Model: XGBoost with Threshold Control

Why XGBoost won:
- Best performance on the minority class (actual subscribers)
- Flexible threshold tuning for different business scenarios
- Robust to imbalanced data
- Captures non-linear relationships in the data

## 💼 Business Recommendations

Based on the analysis, here's what I'd tell the marketing team:

1. **Prioritize smart, not hard**: Focus on high-probability customers identified by the model
2. **Don't overdo it**: Too many calls hurt your chances more than help
3. **Learn from success**: Customers with positive past interactions are your best bet
4. **Adapt your strategy**: Use different thresholds based on your goals and budget
5. **Watch the economy**: Employment rates and interest rates matter for timing campaigns

## 📈 Results

The model successfully identifies customers with higher subscription probability while giving the marketing team control over their precision-recall tradeoff. This means they can adjust their strategy based on available resources without retraining the model.


## 📁 Project Structure

```
bank-marketing-prediction/
│
├── data/
│   └── bank-marketing.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   └── 03_Modeling.ipynb
│
├── models/
│   └── xgboost_final
