# NutriClass: High-Accuracy Food Classification Model

## 🎯 Project Overview

This project successfully developed and benchmarked a multi-class machine learning classification system, **NutriClass**, to accurately categorize various food items (e.g., Pizza, Steak, Apple, Salad) based solely on their nutritional data. The model provides the foundational predictive engine for smart dietary applications.
The key objective was to benchmark several classifiers and gain deep insights into which nutritional components are the strongest drivers for food categorization.

---

## ✨ Key Results and Model Performance

The project identified the **Gradient Boosting Classifier (GBC)** as the optimal model after rigorous benchmarking against five other algorithms.

### Model Benchmark Summary

| Metric | Score |
| :--- | :--- |
| **Best Model** | **Gradient Boosting Classifier (GBC)** |
| **Weighted F1-Score** | **0.9949** |
| **Accuracy** | **0.9930** |

### Top 3 Classification Insights (Feature Importance)

The model's high accuracy is driven primarily by specific nutritional features, providing valuable domain knowledge:

| Rank | Feature | Importance | Insight |
| :--- | :--- | :--- | :--- |
| **1** | **Sodium** | 0.171 | **Key Differentiator:** Strongest predictor, effectively separates processed/savory foods (e.g., Pizza, Burger) from natural/sweet foods (e.g., Apple, Salad). |
| **2** | **Serving_Size** | 0.126 | **Physical Indicator:** Helps separate single-serving items and fruits from complex meal-sized dishes. |
| **3** | **Cholesterol** | 0.111 | **Dietary Indicator:** Crucial for separating animal products (meat, dairy) from purely plant-based or low-cholesterol items. |

---

## 💡 Business Application Fulfillment

The high-performance NutriClass model is the core asset required to power the following specified use cases:

1.  **Smart Dietary Applications:** The 99.49% reliability ensures the foundation for accurate food tracking, logging, and personalized nutrient recommendations.
2.  **Health Monitoring Tools:** Provides instant, automated food classification for nutritionists, significantly improving the efficiency of diet planning.
3.  **Food Logging Systems:** The trained model can be integrated into an API endpoint to automatically classify user-entered nutritional data into the correct category (e.g., 'Sushi', 'Donut').
4.  **Educational Platforms:** The **Feature Importance Insights** directly demonstrate which nutrients (like Sugar and Sodium) define different food categories, providing AI-driven educational content.
5.  **Grocery/Meal Planning Apps:** The accurate classification enables auto-suggestions for replacement foods within the same, correctly identified category.

---

## 🛠️ Setup and Installation

### Prerequisites

You need a Python environment (3.8+) with the following data science and machine learning libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn



Model Methodology

Data Preprocessing Pipeline
Data Cleaning: Duplicate rows were removed, and rows containing any missing values (NaN) were dropped (approx. 1.2% of the dataset) to ensure maximum data integrity.

Feature Engineering: All numerical features were standardized using StandardScaler. Categorical features were encoded, and the target variable was encoded using LabelEncoder.

Model Benchmarking
The following algorithms were compared to find the most effective classifier:

Gradient Boosting Classifier (Winner)

Random Forest Classifier

Logistic Regression

Linear SVM

K-Nearest Neighbors

Decision Tree
