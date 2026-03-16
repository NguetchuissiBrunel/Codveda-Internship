# Level 2: Intermediate Data Science Tasks

This folder focuses on Supervised Learning: Predictive Modeling (Regression) and Categorical Classification.

## Task 1: Predictive Modeling (Regression)
**Dataset**: `house Prediction Data Set.csv`

### Objective
Build a regression model to predict a continuous variable (house prices) based on structural and environmental features.

### Methodology
1. **Data Splitting**: Partitioned the data into 80% training and 20% testing sets.
2. **Linear Regression**: Implemented a baseline Linear Regression model using `scikit-learn`.
3. **Advanced Modeling**: Experimented with a `RandomForestRegressor` to capture non-linear relationships.
4. **Evaluation**: Used Root Mean Squared Error (RMSE) and R-squared (R²) metrics to assess accuracy.

### Key Results
- The Random Forest model significantly outperformed simple Linear Regression, demonstrating a higher R² score and lower error metrics.
- Visual analysis of "Actual vs Predicted" plots confirmed the model's reliability in price estimation.

---

## Task 2: Classification (Logistic Regression)
**Dataset**: `iris.csv`

### Objective
Apply the Logistic Regression algorithm to classify flowers into one of three species.

### Methodology
1. **Feature Engineering**: Selected sepal/petal dimensions as predictors.
2. **Model Training**: Trained a multi-class Logistic Regression model (using the 'one-vs-rest' approach).
3. **Performance Metrics**: Calculated Accuracy, Precision, Recall, and F1-score.
4. **Error Analysis**: Produced a Confusion Matrix to visualize where the model makes correct predictions and which species are occasionally confused.

### Key Findings
- The model achieved high accuracy (>95%), consistent with the clear clustering observed in the Level 1 EDA.
- Precision and Recall remained balanced across all three species classes.

## Tools Used
- Scikit-learn (Linear Models, Ensemble, Metrics)
- Pandas
- Matplotlib & Seaborn (Evaluation plots)
