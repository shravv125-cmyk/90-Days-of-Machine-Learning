# Week 1 – 90 Days of Machine Learning Challenge

## 📌 Overview

This folder contains my first week of the **90 Days of Machine Learning Challenge**, where I am learning and implementing Machine Learning algorithms through hands-on projects.

During Week 1, I explored regression algorithms, data preprocessing, feature engineering, model evaluation and model comparison.

## 📅 Daily Projects

| Day | Project | Algorithm / Concept |
|---|---|---|
| Day 1 | Student Marks Prediction | Simple Linear Regression |
| Day 2 | House Price Prediction | Multiple Linear Regression |
| Day 3 | Salary Prediction | Polynomial Regression |
| Day 4 | Medical Insurance Cost Prediction | Multiple Linear Regression & Feature Engineering |
| Day 5 | Used Car Price Prediction | Decision Tree Regression |
| Day 6 | House Price Prediction 2.0 | Random Forest Regression |
| Day 7 | Regression Model Comparison | Linear Regression, Decision Tree & Random Forest |

## 📊 Projects and Results

### Day 1 – Student Marks Prediction
- Implemented Simple Linear Regression.
- Predicted student marks based on study hours.
- Learned train-test splitting and regression evaluation metrics.
- **R² Score:** 0.9986

### Day 2 – House Price Prediction
- Implemented Multiple Linear Regression.
- Used multiple features to predict house prices.
- Learned feature selection, coefficients and data leakage.
- **R² Score:** 0.99

### Day 3 – Salary Prediction
- Compared Linear Regression and Polynomial Regression.
- Used PolynomialFeatures to capture nonlinear patterns.
- Experimented with polynomial degrees.
- **Polynomial Regression (Degree 3) R² Score:** 0.98

### Day 4 – Medical Insurance Cost Prediction
- Predicted medical insurance charges.
- Performed categorical encoding and feature engineering.
- Created interaction features such as BMI × Smoker.
- Observed how feature engineering improved model performance.

**Final Model Results:**
- MAE: 2369.00
- RMSE: 4346.33
- R² Score: 0.8783

### Day 5 – Used Car Price Prediction
- Predicted used car prices using vehicle-related features.
- Implemented Decision Tree Regression.
- Performed data cleaning, preprocessing and feature engineering.
- **R² Score:** 0.7617

### Day 6 – House Price Prediction 2.0
- Implemented Random Forest Regression.
- Performed EDA, correlation analysis and categorical encoding.
- Experimented with hyperparameter tuning.
- Analyzed feature importance.

**Baseline Model Results:**
- MAE: ₹1,025,824.38
- RMSE: ₹1,404,074.82
- R² Score: 0.6100

### Day 7 – Regression Model Comparison
Compared three regression algorithms using the same Housing dataset and train-test split.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 970043.40 | 1324506.96 | **0.6529** |
| Decision Tree | 1234858.00 | 1699626.00 | 0.4285 |
| Random Forest | 1025824.38 | 1404074.82 | 0.6100 |

**Best Performing Model:** Linear Regression

This experiment demonstrated that a simpler model can outperform more complex models depending on the dataset.

## 🛠️ Technologies & Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 📚 Key Learnings

- Understanding Simple and Multiple Linear Regression.
- Polynomial Regression and feature transformation.
- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Categorical feature encoding.
- Feature engineering and interaction features.
- Decision Tree and Random Forest Regression.
- Hyperparameter experimentation.
- Model evaluation using MAE, MSE, RMSE and R².
- Comparing multiple regression models.

## 🎯 Week 1 Outcome

Successfully completed seven hands-on Machine Learning projects and developed a foundation in regression algorithms, data preprocessing, feature engineering and model evaluation.

**Next:** Week 2 – Continuing the Machine Learning journey with new algorithms and practical projects.

---

*Part of my 90 Days of Machine Learning Challenge – Learning, experimenting and improving one project at a time.*
