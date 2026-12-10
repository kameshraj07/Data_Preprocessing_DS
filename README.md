🩺 Diabetes Data Preprocessing and Exploratory Data Analysis

📌 Project Overview

This project focuses on data preprocessing, cleaning, and exploratory data analysis (EDA) using a Diabetes Patient Dataset.

The objective is to understand the dataset, handle missing values, identify and manage outliers, transform categorical variables, and scale numerical features using Python.

The project demonstrates practical data science techniques that help prepare healthcare data for further statistical analysis and machine learning applications.

🎯 Project Objectives

Load and inspect the diabetes dataset.

Identify numerical and categorical variables.

Rename columns for better readability.

Identify and handle missing values.

Check and remove duplicate records.

Detect outliers using statistical methods.

Retain selected medically relevant outliers.

Apply Label Encoding to categorical variables.

Perform feature scaling using StandardScaler.

Prepare a cleaned dataset for further analysis.

📂 Dataset Information

The original dataset contains 1,009 rows and 15 columns.

The dataset includes the following information:

Patient ID and Visit ID

Gender

Age

Blood glucose-related measurements

Creatinine (Cr)

Urea

HbA1c

BMI

Lipid profile measurements

Diabetes classification

🛠️ Technologies Used

Technology

Purpose

Python

Programming language

Pandas

Data manipulation and cleaning

NumPy

Numerical operations

Matplotlib

Data visualization

Seaborn

Statistical visualization

Scikit-learn

Encoding and feature scaling

Google Colab

Development environment

🔍 Project Workflow

1. Data Loading and Inspection

Imported the dataset using Pandas.

Examined the first and last records.

Checked dataset dimensions, column names, and data types.

Identified numerical and categorical columns.

2. Data Cleaning

Renamed ID to Visit_ID.

Renamed No_Pation to Patient_ID.

Standardized categorical values by removing extra spaces and converting text to uppercase.

Checked missing values.

Applied median imputation for numerical columns and mode imputation for categorical columns.

Checked for duplicate records.

3. Outlier Detection and Treatment

IQR Method

Used the Interquartile Range (IQR) method to identify outliers in:

AGE

HbA1c

BMI

LDL

VLDL

HDL

TG

Chol

AGE, HbA1c, and BMI outliers were retained as instructed.

Percentile Method

Applied percentile-based filtering:

Cr: Values above the 99.5th percentile.

Urea: Values above the 99.9th percentile.

4. Categorical Encoding

Applied LabelEncoder to convert Gender into numerical values.

Female = 0

Male = 1

Note: The original preprocessing workflow also encoded three missing Gender values as a separate NAN category. This should be corrected before using the dataset for machine learning.

5. Feature Scaling

Applied StandardScaler to selected numerical columns to standardize their values.

The scaling step was demonstrated on:

Patient_ID

AGE

BMI

Cr

Note: Patient_ID is an identifier and should generally be excluded from feature scaling and machine learning features.

📊 Key Findings

Analysis

Result

Original dataset records

1,009

Original dataset columns

15

Initially identified missing values

18

Exact duplicate records

0

AGE outliers identified

98

HbA1c outliers identified

6

BMI outliers identified

3

Cr values above threshold

4

Urea values above threshold

2

Records after Cr and Urea filtering

1,003

Final records after lipid outlier filtering

816

Final dataset size: 816 rows and 15 columns.

📈 Results and Conclusion

The project demonstrates a complete data preprocessing workflow using Python.

The dataset was reduced from 1,009 to 816 records after applying the specified outlier filtering techniques.

The analysis covered missing-value inspection, duplicate checking, outlier detection, categorical encoding, and feature scaling.

These preprocessing techniques help improve data quality and prepare the dataset for further exploratory analysis and machine learning applications.

📁 Repository Structure

Diabetes-Data-Analysis/
│
├── Data_Preprocessing_DS.ipynb
├── README.md
└── diabetes.csv

Note: Update the dataset filename in this structure if your uploaded CSV has a different name.

▶️ How to Run the Project

Clone or download this GitHub repository.

Open Google Colab or Jupyter Notebook.

Upload Data_Preprocessing_DS.ipynb.

Upload the diabetes CSV dataset when prompted.

Run all notebook cells sequentially.

Review the data-cleaning outputs and visualizations.

📚 Learning Outcomes

Through this project, I gained practical experience in:

Data inspection using Pandas.

Missing-value handling.

Duplicate detection.

Statistical outlier detection using IQR and percentiles.

Categorical data encoding.

Numerical feature scaling.

Exploratory data analysis.

👨‍💻 Author

Kamesh Raj

Data Science Learner

⭐ Acknowledgement

This project was completed as part of my Data Science learning journey to develop practical knowledge of Python-based data preprocessing and exploratory data analysis.
