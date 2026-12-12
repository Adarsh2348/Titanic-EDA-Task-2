# Exploratory Data Analysis (EDA) - Titanic Dataset

## 1. Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset.

The main objective is to understand the dataset using descriptive statistics, data visualization, and feature analysis. The analysis helps identify patterns, trends, missing values, and potential outliers.

## 2. Dataset

**Dataset:** Titanic Dataset

The dataset contains passenger information such as:
- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

## 3. Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## 4. Steps Performed

1. Imported the required Python libraries.
2. Loaded the Titanic dataset using Pandas.
3. Inspected dataset structure, columns, and data types.
4. Identified missing values and duplicate records.
5. Generated descriptive statistics such as mean, median, mode, and standard deviation.
6. Created histograms to understand numerical data distributions.
7. Created boxplots to identify potential outliers.
8. Analysed survival rates based on gender and passenger class.
9. Created pairplots to explore relationships between features.
10. Generated a correlation matrix and heatmap.
11. Calculated skewness of numerical features.
12. Identified potential outliers using the IQR method.
13. Created interactive visualizations using Plotly.

## 5. Key Findings

### Survival Analysis by Gender
- Female survival rate: 74.20%.
- Male survival rate: 18.89%.
- Female passengers had a considerably higher survival rate.

### Survival Analysis by Passenger Class
- First Class: 62.96%.
- Second Class: 47.28%.
- Third Class: 24.24%.
- First-class passengers had the highest survival rate.

### Missing Value Analysis
- Age: 177 missing values.
- Cabin: 687 missing values.
- Embarked: 2 missing values.
- Cabin had the highest number of missing values.

### Skewness Analysis
- Age skewness: 0.389.
- Fare skewness: 4.787.
- Fare was highly positively skewed.

### Outlier Analysis
- Age: 11 potential outliers.
- Fare: 116 potential outliers.
- Fare contained more potential outliers than Age.

## 6. Conclusion

Exploratory Data Analysis helped identify important patterns and relationships in the Titanic dataset.

The analysis showed differences in survival rates based on gender and passenger class. It also revealed missing values, skewed numerical distributions, and potential outliers.

These findings provide a better understanding of the dataset and demonstrate the importance of EDA before Machine Learning.

## 7. Project Files

- `Titanic-Dataset.csv` - Original dataset.
- `eda_titanic.ipynb` - Jupyter Notebook containing the analysis and visualizations.
- `README.md` - Project documentation.