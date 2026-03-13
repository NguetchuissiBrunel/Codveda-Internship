# Level 1: Basic Data Science Tasks

This folder contains the foundational tasks of the Data Science internship: Data Cleaning and Exploratory Data Analysis (EDA).

## Task 2: Data Cleaning and Preprocessing
**Dataset**: `churn-bigml-80.csv`

### Objective
To transform raw customer churn data into a clean, structured format suitable for machine learning models.

### Methodology
1. **Data Inspection**: Identified data types and checked for missing values.
2. **Handling Missing Data**: Verified completeness (no missing values found in this specific dataset).
3. **Feature Encoding**: Used `LabelEncoder` to convert categorical variables (State, International Plan, Voice Mail Plan, Churn) into numerical values.
4. **Outlier Detection**: Applied the Interquartile Range (IQR) method to identify anomalies in usage columns like 'Total day minutes'.
5. **Feature Scaling**: Implemented `StandardScaler` to normalize numerical features, ensuring all variables are on the same scale for future modeling.

---

## Task 3: Exploratory Data Analysis (EDA)
**Dataset**: `iris.csv`

### Objective
To understand the underlying structure, distributions, and relationships within the Iris dataset.

### Methodology
1. **Descriptive Statistics**: Computed mean, median, and variance to understand the spread of the data.
2. **Univariate Analysis**: Created histograms and box plots to visualize the distribution of sepal and petal dimensions.
3. **Bivariate Analysis**: Developed scatter plots and pairplots (using Seaborn) to observe how species are clustered based on feature pairs.
4. **Correlation Analysis**: Generated a correlation heatmap to identify strong linear relationships between features (e.g., strong correlation between petal length and width).

### Key Findings
- Petal dimensions (length and width) provide the clearest separation between species.
- *Iris-setosa* is easily distinguishable from the other two species using any single feature.
- *Iris-versicolor* and *Iris-virginica* have some overlap but are most distinct in petal measurements.

## Tools Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (Preprocessing)
