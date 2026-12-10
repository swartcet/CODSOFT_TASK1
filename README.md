# CODSOFT Internship – Task 1
## Data Cleaning and Preprocessing

### 1. Project Overview
This project focuses on cleaning and preprocessing the Titanic passenger dataset using Python.

The objective is to identify missing values, handle duplicate records, inspect data types, and prepare a clean dataset for further analysis.

### 2. Dataset Information
- Dataset: Titanic Dataset
- Original records: 891
- Original columns: 15
- Source: Seaborn Titanic Dataset

### 3. Technologies Used
- Python
- Pandas
- NumPy
- Google Colab

### 4. Data Cleaning Process

**Step 1: Data Inspection**
- Loaded the dataset using Pandas.
- Examined the first five records.
- Checked dataset dimensions and column data types.

**Step 2: Missing Value Detection**
Identified missing values in:
- Age
- Embarked
- Embark_town
- Deck

**Step 3: Duplicate Removal**
- Identified 107 exact duplicate rows.
- Removed exact duplicates before imputing missing values.

**Step 4: Missing Value Treatment**
- Replaced missing age values with the median.
- Replaced missing embarked values with the mode.
- Replaced missing embark_town values with the mode.
- Dropped the deck column due to excessive missing values.

**Step 5: Data Type Verification**
- Inspected numerical, categorical and Boolean columns.
- Confirmed that the existing data types were appropriate.

### 5. Final Results

| Metric | Result |
|---|---:|
| Final rows | 784 |
| Final columns | 14 |
| Missing values | 0 |
| Exact duplicates removed | 107 |
| Duplicates after imputation | 4 |

Note: Four records appear identical after imputation. They were retained because imputation can make originally distinct records identical.

### 6. Project Files
- CODSOFT_Task1_Data_Cleaning.ipynb – Complete Python notebook.
- cleaned_titanic.csv – Final cleaned dataset.

### 7. Conclusion
The Titanic dataset was successfully cleaned and prepared for further analysis. Missing values were handled, exact duplicate records were removed, and data types were verified.

**Internship:** CodSoft Data Analytics Internship  
**Task:** Data Cleaning and Preprocessing
