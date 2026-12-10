# Elevate Labs – Task 1: Data Cleaning & Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing household electricity consumption data using Python. The objective is to prepare raw data for machine learning by handling missing values, encoding categorical features, scaling numerical data, and detecting outliers.

## Dataset
**Dataset Name:** Individual Household Electric Power Consumption

**Source:** UCI Machine Learning Repository

[Download Dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

The project uses the first 100,000 rows of the dataset.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Steps Performed

1. **Data Loading and Exploration:** Loaded the electricity consumption dataset and explored its shape, data types, missing values, and statistical summary.

2. **Handling Missing Values:** Identified missing values and replaced missing numerical values using the median.

3. **Categorical Encoding:** Created a Day_Period feature (Morning, Afternoon, Evening, Night) from the time column and applied One-Hot Encoding.

4. **Feature Scaling:** Applied Min-Max Normalization and Standardization to numerical features.

5. **Outlier Detection:** Used boxplots to visualize outliers in Voltage and Global Active Power.

6. **Outlier Removal:** Applied the Interquartile Range (IQR) method to remove outliers from Global Active Power.

7. **Data Export:** Saved the cleaned and normalized datasets as CSV files.

## Project Files

- `Elevate_Labs_Task_1_Data_Preprocessing.ipynb` – Complete Python notebook.
- `cleaned_electricity_data.csv` – Cleaned dataset after missing-value handling and outlier removal.
- `final_preprocessed_data.csv` – Final normalized dataset.

## Key Learnings

- Understanding and handling missing data.
- Encoding categorical variables.
- Difference between normalization and standardization.
- Detecting and handling outliers.
- Preparing data for machine learning.

## Conclusion

This task provided practical experience in data cleaning and preprocessing using Python. The project demonstrates how raw electricity consumption data can be transformed into a cleaner and more structured format for further analysis and machine learning applications.
