Titanic Survival Analysis & Interactive Dashboard
This project presents data cleaning, advanced spreadsheet formulas, Pivot Tables, and interactive dashboard visualization on the Titanic dataset (train.csv, 891 passenger records).
Workbook Structure
Raw_Data: Original Titanic dataset (train.csv, 891 entries).
Cleaned_Data: Cleaned dataset with derived analysis columns:
Survival_Status (IF): Survival outcome (Survived / Did Not Survive).
Age_Group (Nested IF): Age categorization (Child, Teen, Adult, Senior).
Class_Name (INDEX-MATCH): Passenger class labels (First Class, Second Class, Third Class) mapped via a lookup table (Q1:R4).
Pivot Table 1: Three Pivot Tables summarizing PassengerId using COUNTA:
Gender (Sex) vs. Survival
Passenger Class (Class_Name) vs. Survival
Age Group (Age_Group) vs. Survival
Dashboard: Visual charts based on the Pivot Tables and an interactive Slicer filtering by Class_Name.
Workflow Summary
Data Cleaning: Removed duplicates, handled missing Age and Embarked ("S") values, and formatted Fare.
Advanced Formulas: Applied and filled down IF, Nested IF, and INDEX-MATCH formulas across the dataset.
Pivot Analysis: Created survival count summaries (COUNTA) across Gender, Class, and Age Group.
Dashboard & Interactivity: Arranged charts on the Dashboard, linked the Class_Name Slicer to the Pivot Tables, and exported the workbook as Titanic_Practical_Dashboard.xlsx.
