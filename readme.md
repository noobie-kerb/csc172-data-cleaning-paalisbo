# Data Cleaning with AI Support

## Student Information
- Name: Kervin Lemuel D. Paalisbo
- Course Year: BSCS 4
- Date: 2003-26-05

## Dataset
- Source: https://www.kaggle.com/datasets/kenjee/simulated-missing-value-and-outlier-data
- Name: Simulated Missing Value and Outlier data

## Issues found
- Missing values: There are 2587 missing values
- Duplicates: There are some duplicates in id,  age, and income
- Inconsistencies: Gender:mixed cases and also some were abbreviated. City : inconsistent capitalization and some have extra spaces

## Cleaning steps
1. Missing values: Filled missing values that were numeric using median. Filled categorical missing values using mode
2. Duplicates: Removed using drop_duplicates() function
3. Inconsistencies: Gender:removed whitespace, converted to lowercase, no abbrevations. City: removed whitespace, converted to title case
4. Outliers: Numeric outliers were clipped using percentile clipping.

## AI prompts used
- Prompt 1: "Create me a data cleaning code for the attached CSV using pandas and numpy. Choose the best strategy for data cleaning on the attached dataset"
- Generated code: 
import pandas as pd
import numpy as np

#### 1️⃣ Load the raw data
df = pd.read_csv("../data/raw_dataset.csv")

#### ----- STRATEGY OVERVIEW -----
#### • Drop columns that do not provide useful information (like auto-generated index)
#### • Fill missing numeric values with the median to preserve central tendency
#### • Fill missing categorical values with the mode for most common category
#### • Standardize text formats for consistency
#### • Remove duplicate rows to prevent bias
#### • Detect and treat outliers using percentile clipping (1st and 99th percentiles)

#### 2️⃣ Drop unnecessary index-like column
#### Remove 'Unnamed: 0' as it was automatically created and has no analytical value
df.drop(columns=["Unnamed: 0"], inplace=True)

#### 3️⃣ Handle missing values
####    Numerical columns: replace NaNs with median to maintain central tendency
df['age'].fillna(df['age'].median(), inplace=True)

#### Fill NaNs for other numeric columns in the same way
for col in ['income', 'days_on_platform', 'purchases']:
    if df[col].isna().sum() > 0:
        df[col].fillna(df[col].median(), inplace=True)

#### Categorical columns: replace missing values with the mode (most frequent category)
for col in ['gender', 'city']:
    if df[col].isna().sum() > 0:
        df[col].fillna(df[col].mode()[0], inplace=True)

#### 4️⃣ Standardize text formats
####    Gender: strip spaces, convert to lowercase, unify abbreviations
df['gender'] = df['gender'].str.strip().str.lower()
df['gender'] = df['gender'].replace({'m': 'male', 'f': 'female'})
####    City: strip spaces and capitalize each word for consistency
df['city'] = df['city'].str.strip().str.title()

#### 5️⃣ Remove duplicates
####    Drop rows that are exact duplicates to avoid repeated entries
df.drop_duplicates(inplace=True)

#### 6️⃣ Detect and treat outliers
####    For numeric columns, use percentile clipping at 1st and 99th percentiles
####    to limit extreme values while keeping most data intact
for col in ['age', 'income', 'days_on_platform', 'purchases']:
    lower, upper = df[col].quantile([0.01, 0.99])
    df[col] = df[col].clip(lower, upper)

#### 7️⃣ Save the cleaned dataset
df.to_csv("../data/cleaned_dataset.csv", index=False)

#### 8️⃣ Print shapes to track cleaning effect
print("Before cleaning shape:", (1000, 8))  # replace with actual df.shape before cleaning if stored
print("After cleaning shape :", df.shape)

#### 9️⃣ Optional: show quick overview of numeric data after cleaning
print(df.describe())
print(df.head())




#### Results
- Rows before:5000(but 2587 values were missing)
- Rows after: 5000(No missing values)
- Columns before:8
- Colums after:7

Video: https://youtu.be/FaA-okM7ECo