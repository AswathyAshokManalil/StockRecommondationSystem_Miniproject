# 📘 Stock Recommendation System using Machine Learning

## 📋 Project Overview
This project develops a machine learning-based stock recommendation system for predicting short-term **BUY signals** in NIFTY-50 stocks. The system analyzes comprehensive technical indicators and historical price data to identify profitable trading opportunities in the highly volatile Indian stock market.

## 🎯 Objective
To develop and compare multiple machine learning models for predicting short-term buy signals in NIFTY-50 stocks using technical indicators and historical price data, with the goal of identifying the **most accurate and reliable model** for stock price movement classification.

---

## 📊 Dataset Overview

### 📌 Source
- **Platform**: Yahoo Finance (yfinance API)
- **Time Period**: January 1, 2010 – December 31, 2024
- **Stocks Included**: 49 publicly listed NIFTY-50 companies
- **Raw Records**: 181,300 rows
- **Final Processed Data**: 172,989 samples with 35 features

### 📑 Dataset Features
| Feature | Description | Type |
|---------|-------------|------|
| Date | Trading date | DateTime |
| Open | Opening price | Float |
| High | Highest price of the day | Float |
| Low | Lowest price of the day | Float |
| Close | Closing price | Float |
| Volume | Trading volume | Float |
| Ticker | Stock symbol | String |

---

## 🔧 Technical Implementation

### 📈 Feature Engineering

#### 🔹 Trend Indicators
- **SMA_20, SMA_50** (Simple Moving Averages)
- **EMA_12, EMA_26, EMA_20** (Exponential Moving Averages)

#### ⚡ Momentum Indicators
- **RSI_14** (Relative Strength Index)
- **MACD, MACD_Signal, MACD_Histogram**
- **ROC_10** (Rate of Change)

#### 📊 Volatility Indicators
- **Daily Return**
- **Volatility_30d**
- **High–Low Range**

#### 🔄 Additional Features
- **Lag returns** (1, 2, 3, 5 days)
- **Rolling mean & rolling std**
- **Volume SMA**
- **Price position features**

### 🛠 Data Preprocessing Pipeline
- ✅ **Missing values** handled using forward + backward filling
- ✅ **StandardScaler** applied for normalization
- ✅ **SMOTE** used to fix BUY/NOT-BUY class imbalance
- ✅ **Train–test split** applied for evaluation

---

## 🤖 Machine Learning Models Used

| Model | Type | Reason |
|-------|------|---------|
| Logistic Regression | Linear | Baseline classifier |
| Decision Tree | Tree-based | Captures non-linear splits |
| Random Forest | Ensemble | Reduces overfitting, handles complex patterns |
| KNN | Distance-based | Simple, non-parametric |
| SVM | Kernel-based | Works well in high-dimensional spaces |

---

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|-----------|
| Logistic Regression | 0.6277 | 0.3125 | 0.0016 | 0.0031 |
| Decision Tree | 0.7685 | 0.6873 | 0.6915 | 0.6894 |
| **Random Forest ⭐ (Best)** | **0.8124** | **0.8841** | **0.5698** | **0.6930** |
| KNN | 0.5670 | 0.3905 | 0.2944 | 0.3357 |
| SVM | 0.6284 | 0.5319 | 0.0019 | 0.0039 |

---

## 🏆 Best Model: Random Forest Classifier

### ✔ Why Random Forest Performed the Best?
- ✅ **Effectively handles non-linear relationships**
- ✅ **Reduces overfitting** common in single Decision Trees
- ✅ **Works well with 35+ engineered features**
- ✅ **Robust even with class imbalance**, especially after SMOTE
- ✅ **Consistently high accuracy and F1-score**

---

## 🚀 Project Workflow

1. **📥 Data Collection** – Download NIFTY-50 historical data
2. **🧹 Preprocessing** – Cleaning, merging, scaling
3. **⚙️ Feature Engineering** – Generate 35 technical indicators
4. **🤖 Model Training** – Train 5 ML models
5. **📈 Evaluation** – Compare accuracy, precision, recall & F1
6. **🎯 Prediction Output** – Generate BUY/NOT-BUY signals

---

## 📝 Conclusion

This project successfully demonstrates how **machine learning can be applied to stock market prediction** using technical indicators. Among all tested models, the **Random Forest Classifier** proved to be the most effective due to its ability to:

- ✅ **Generalize well** on unseen data
- ✅ **Handle complex feature interactions**
- ✅ **Provide stable performance** across multiple evaluation metrics
- ✅ **Maintain robustness** in volatile market conditions

The system provides a **data-driven approach** to stock recommendation that can assist traders and investors in making informed decisions in the dynamic Indian stock market.

---

