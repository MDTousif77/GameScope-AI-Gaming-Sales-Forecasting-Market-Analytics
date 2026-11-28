# 🕹️ GameScope AI — Gaming Sales Forecasting & Market Analytics

**Leveraging Machine Learning and Data Analytics to understand gaming market dynamics and predict video game sales.**

## 📌 Project Overview

GameScope AI is a machine learning-based predictive analytics project that examines historical video game sales to identify market patterns and estimate worldwide sales performance using gaming platforms, genres, publishers, and release years.

## 🚨 Problem Statement

The gaming industry is highly competitive, making it difficult to estimate the commercial success of video games. This project implements machine learning techniques to analyze historical sales patterns and generate data-driven sales predictions.

## 🎯 Project Objectives

- Explore historical video game sales data.
- Identify gaming industry trends and sales patterns.
- Perform data cleaning and feature engineering.
- Estimate worldwide video game sales.
- Compare and optimize regression models.
- Classify games into high-sales and low-sales categories.
- Export the best-performing predictive model.

## 📊 Dataset Description

**Dataset:** `vgsales.csv`

| Property | Value |
|---|---|
| Total records | 16,598 |
| Total attributes | 11 |
| Target variable | Global_Sales |
| Learning approach | Supervised Learning |
| Problem type | Regression |
| Sales measurement | Millions of units |

### Key Dataset Features

- **Game information:** Name, platform, genre, release year, and publisher.
- **Regional performance:** North American, European, Japanese, and other regional sales.
- **Market indicators:** Global sales and sales ranking.

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Historical Gaming Dataset] --> B[Data Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Train-Test Split]
    E --> F[Regression Models]
    F --> G[Cross-Validation]
    G --> H[Hyperparameter Optimization]
    H --> I[Performance Evaluation]
    I --> J[Optimal Model Selection]
    J --> K[Global Sales Estimation]
    J --> L[Model Serialization]
```

## 🧠 How the System Works

1. **Dataset Acquisition:** Import and examine historical gaming sales records.
2. **Data Preparation:** Handle missing values, duplicates, and categorical attributes.
3. **Exploratory Analysis:** Investigate sales distributions, gaming platforms, genres, and yearly trends.
4. **Feature Engineering:** Select relevant predictors and transform categorical variables using one-hot encoding.
5. **Model Development:** Train regression algorithms using an 80:20 train-test split.
6. **Model Optimization:** Implement GridSearchCV and 5-Fold Cross-Validation.
7. **Performance Assessment:** Compare regression metrics and identify the optimal model.
8. **Prediction & Export:** Generate sales estimates, categorize sales performance, and save the trained model.

## 🤖 Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Linear Regression | Baseline sales estimation |
| Decision Tree Regressor | Nonlinear relationship modelling |
| Random Forest Regressor | Ensemble-based sales forecasting |

## 🚀 Key Features

- Worldwide video game sales estimation
- Gaming industry trend analysis
- Automated data transformation
- Platform and genre performance analysis
- Statistical data visualization
- Sales performance categorization
- Regression model comparison
- Hyperparameter optimization
- Predictive model serialization

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Analytics:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Preprocessing:** SimpleImputer, OneHotEncoder, ColumnTransformer
- **Optimization:** GridSearchCV, KFold
- **Visualization:** Matplotlib, Seaborn
- **Model Storage:** Joblib
- **Development:** Google Colab, Jupyter Notebook
- **Version Control:** GitHub

## 📈 Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Precision, Recall and F1-Score
- Confusion Matrix

## 🏆 Model Performance

| Model | MAE | R² Score |
|---|---:|---:|
| Linear Regression | 0.5590 | 0.0895 |
| Tuned Decision Tree | 0.5464 | 0.0598 |
| Tuned Random Forest | 0.5183 | 0.1120 |

**Best Performing Model:** Tuned Random Forest Regressor.

## 🌍 Real-World Applications

- Gaming market research
- Publisher decision support
- Video game commercial performance estimation
- Gaming platform and genre analysis
- Entertainment industry business intelligence

## 🔮 Future Enhancements

- Advanced ensemble learning algorithms
- XGBoost and LightGBM integration
- SHAP-based model explainability
- Interactive analytics dashboard
- API-based sales prediction
- Real-time gaming market data integration
- Cloud-based deployment

## ⚠️ Limitations

Video game sales are influenced by marketing strategies, pricing, franchise reputation, game quality, and audience engagement. Historical game metadata alone provides limited predictive capability. The current model and data-cleaning pipeline require further refinement.

---

**Exploring Gaming Markets Through Data. Forecasting Sales Through Intelligence.**
