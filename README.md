# Data_Preprocessing

This project focuses on exploring, cleaning, analysing, and transforming employee data using Python. It addresses common data quality issues such as missing values, duplicate records, inappropriate values, outliers, and inconsistent formatting.

The analysis applies data preprocessing techniques to improve data quality and prepare the dataset for further machine learning applications. It also includes categorical encoding and feature scaling using StandardScaler and MinMaxScaler.

## Dataset

File: Employee.csv

Total Records: 148

Total Columns: 6

## Dataset Columns

Company

Age

Salary

Place

Country

Gender

## Objectives

Explore the dataset and identify unique values in each feature.

Perform descriptive statistical analysis of the dataset.

Rename columns for better readability.

Identify and handle missing and inappropriate values.

Replace zero values in the Age column with NaN.

Remove duplicate records.

Detect outliers using the Interquartile Range (IQR) method.

Handle missing numerical and categorical values using appropriate statistical measures.

Filter employees with age greater than 40 and salary less than 5000.

Visualize the relationship between employee age and salary.

Analyse the number of employees from each location.

Convert categorical variables into numerical representations.

Apply StandardScaler and MinMaxScaler for feature scaling.

## Analysis and Methods

**Data Exploration:** Examined the dataset structure, identified unique values and their counts, and performed descriptive statistical analysis.

**Missing Value Analysis:** Identified missing values in different columns and replaced zero values in the Age column with NaN.

**Data Cleaning:** Removed duplicate records, standardized text formatting, and handled missing numerical values using median and categorical values using mode.

**Outlier Detection:** Applied the Interquartile Range (IQR) method to identify potential outliers in Age and Salary.

**Data Filtering:** Selected employees with age greater than 40 and salary less than 5000.

**Data Visualization:** Used scatter plots to visualize age and salary and bar charts to represent employee distribution across different locations.

**One-Hot Encoding:** Converted categorical variables such as Company, Place, and Country into numerical representations.

**Label Encoding:** Demonstrated Label Encoding to convert categorical company names into numerical values.

**Standard Scaling:** Applied StandardScaler to transform features to have a mean of approximately zero and a standard deviation of approximately one.

**Min-Max Scaling:** Applied MinMaxScaler to transform feature values into a range between 0 and 1.

## Key Findings

The original dataset contains 148 records and 6 columns.

A total of 64 missing values were identified across Company, Age, Salary, and Place.

A total of 4 duplicate rows were identified and removed.

Zero values in the Age column were treated as missing values.

Missing numerical values were handled using median imputation, while categorical missing values were handled using mode imputation.

No outliers were detected in Age and Salary using the IQR method after replacing zero-age values with NaN and removing duplicate records.

The cleaned dataset contains 144 records.

A total of 15 employees satisfy the filtering conditions of age greater than 40 and salary less than 5000.

Mumbai has the highest employee representation in the cleaned dataset.

One-Hot Encoding and Label Encoding were demonstrated for categorical data transformation.

StandardScaler and MinMaxScaler were applied to scale the encoded features.

## Tools and Libraries

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook
