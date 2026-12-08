# 🚢 Titanic Survival Analysis & Interactive Dashboard

**Student Name:** [Your Name]  
**Roll No. / ID:** [Your Roll No.]  
**Course / Exam:** Final Practical Exam — Spreadsheet & Data Visualization  
**Workbook File:** `Titanic_Practical_Dashboard_2.xlsx`  
**Dataset:** Titanic (`train.csv` — 891 Passenger Records)

How much did ticket class, gender, or age shape survival on the Titanic? This workbook transforms **891 passenger records** (`train.csv`) from raw data into a clean, formula-driven model and an interactive visual dashboard ready for exploration.

---

## 📊 Workbook Structure

* **`Raw_Data`** — The original, untouched baseline containing all **891** Titanic passenger entries (`train.csv`).
* **`Cleaned_Data`** — Cleaned records enriched with calculated columns:
  * **`Survival_Status`** (`IF`) — Labels outcomes clearly as **`Survived`** or **`Did Not Survive`**.
  * **`Age_Group`** (`Nested IF`) — Categorizes passengers into **`Child`**, **`Teen`**, **`Adult`**, and **`Senior`**.
  * **`Class_Name`** (`INDEX-MATCH`) — Resolves class codes into **`First Class`**, **`Second Class`**, and **`Third Class`** via a `Q1:R4` lookup table.
* **`Pivot Table 1`** — Three `COUNTA` (`PassengerId`) summary tables analyzing survival across:
  * **Gender (`Sex`)**
  * **Passenger Class (`Class_Name`)**
  * **Age Group (`Age_Group`)**
* **`Dashboard`** — Visual charts driven by the Pivot Tables paired with an interactive **`Class_Name` Slicer** for dynamic filtering.

---

## 🛠️ Workflow Summary

1. **Data Cleaning & Formatting:** Removed duplicates, handled missing `Age` and `Embarked` (`"S"`) values, and formatted `Fare` consistently.
2. **Formula Engineering:** Applied and filled down `IF`, `Nested IF`, and `INDEX-MATCH` formulas across all records.
3. **Pivot Aggregation:** Summarized passenger counts (`COUNTA`) by gender, class, and age group against survival status.
4. **Dashboard & Interactivity:** Arranged the charts on `Dashboard` and linked the `Class_Name` Slicer (`Cleaned_Data!A1:O892`) to the Pivot Tables.

---

## ✅ Submission Checklist

- [x] Raw dataset imported and cleaned (`891` records)
- [x] `IF`, `Nested IF`, and `INDEX-MATCH` columns verified
- [x] Pivot Tables (`COUNTA` of `PassengerId`) created for Gender, Class, and Age Group
- [x] `Dashboard` charts and `Class_Name` Slicer tested and exported (`Titanic_Practical_Dashboard_2.xlsx`)
