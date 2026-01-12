## Medical Insurance Cost Analysis Using SQL and Python

This project explores the factors that influence medical insurance costs using real-world data and SQL-based analysis with DuckDB and Pandas.  
The goal was to gain meaningful insights that could support smarter pricing and policy decisions in the insurance industry.

---

## Dataset

[Source: Kaggle – Medical Insurance Cost Prediction](https://www.kaggle.com/datasets/hetmengar/medical-insurance-cost-prediction)
- File: [`insurance.csv`](data/insurance.csv)  
- Columns:  
  - `age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges` 

---

## Project Goals

1. Explored how factors like smoking, BMI, age, and region affect insurance costs.
2. Analyzed combinations of features to identify high-risk customer segments.
3. Generated insights that can help insurers design smarter policies.

---

## Technologies Used

- Python
- DuckDB 
- Pandas
- Matplotlib

---

## Analysis Overview

### Data Quality Checks
- Row count, schema, and missing value validation confirmed dataset integrity (no nulls or corrupted entries).

### Key Exploratory Analyses
- Smoking Status: Most significant cost driver.
- BMI: Higher BMI levels linked to significantly higher insurance charges.
- Age Groups: Insurance charges increase steadily with age.
- Region: Regional variation exists but is less significant than lifestyle or demographic factors.
- Combined Effects: Smokers with BMI ≥ 30 incur more than 4× the cost of non-smokers with healthy BMI.

---

## Business Implications
Based on the analysis, several practical recommendations emerge that could benefit both insurers and customers:

- High charges among smokers and individuals with high BMI suggest opportunities for:
  - Preventive health programs  
  - Dynamic pricing models  
  - Targeted interventions for high-risk groups

---

## Project Structure
The project is structured to separate data, code, and documentation, making it easier for reviewers and collaborators to follow the workflow.
- `data/insurance.csv` – The dataset used for the analysis.
- `notebooks/analysis.ipynb` – The Jupyter Notebook containing all the code and visualizations.
- `README.md` – This file, with the project overview and key insights. 

---

Feel free to explore the notebook for code and visualizations.
