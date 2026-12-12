# Workspace Price Tier Classification

A machine learning project focused on understanding workspace listing data and preparing it for multi-class price-tier classification.

This project explores the relationships between workspace characteristics, operator information, location, booking conditions, and customer reviews to identify patterns associated with different price tiers.

The primary focus of this notebook is **exploratory data analysis (EDA), feature engineering, and data preprocessing**.

## Objectives

- Understand the structure and distribution of workspace listing data.
- Investigate relationships between features and price tiers.
- Identify missing-value patterns and preserve useful missingness information.
- Engineer meaningful features from facilities, dates, and other workspace attributes.
- Investigate anomalies without unnecessarily removing potentially useful information.
- Prepare clean and consistent datasets for machine learning models.

## Key Areas Covered

### 1. Exploratory Data Analysis
- Dataset structure and feature distributions.
- Numerical and categorical feature analysis.
- Target variable distribution.
- Missing-value analysis.
- Relationships between workspace characteristics and price tiers.

### 2. Missing Value Analysis and Imputation
- Investigating patterns in missing values.
- Creating missingness indicators for informative features.
- Handling categorical missing values.
- Applying appropriate numerical imputation strategies.
- Preserving information associated with missing reviews, operator details, and booking terms.

### 3. Feature Engineering

**Facility features**
- Parsing facility information.
- Extracting the number of facilities.
- Multi-label binarization of facility categories.

**Datetime features**
- Extracting year and month information.
- Calculating snapshot duration.
- Deriving review duration and review recency features.

**Missingness features**
- Creating indicators for missing workspace, operator, review, and booking information.

### 4. Anomaly Investigation

Investigating potentially invalid values in:
- Booking-term variables.
- Geographic coordinates.
- Workspace characteristics such as workstations, zones, and utility rooms.

An important principle followed throughout the analysis is that **statistical outliers are not automatically data errors**. Values are investigated using their distributions, domain meaning, and relationship with the target before deciding whether to modify them.

### 5. Data Preprocessing
- Handling invalid values.
- Imputing missing numerical values.
- Preserving meaningful categorical information.
- Preparing features for subsequent model training.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost

## Evaluation Metric

The classification task uses **Macro F1-score** as its evaluation metric.

Macro F1 calculates the F1-score independently for each class and takes their unweighted average, giving equal importance to all price tiers.

## Key Takeaways

- Missing values can contain useful information and should not always be discarded.
- Domain knowledge is important when investigating anomalies.
- Extreme values can represent meaningful workspace characteristics rather than errors.
- Feature engineering can reveal information that is not directly represented in the original dataset.
- Preprocessing decisions should be supported by EDA rather than arbitrary assumptions.

## Future Work

- Complete final preprocessing and feature selection.
- Train and compare different classification models.
- Evaluate model performance using Macro F1-score.
- Experiment with additional feature engineering.
- Improve generalization to previously unseen workspace operators.

---

**Author:** Amulya Harish
