Healthcare Patient Analysis System (Synthetic Data)

Project Overview

The Healthcare Patient Analysis System is designed to generate, process, and analyze synthetic patient health data. The project focuses on performing Exploratory Data Analysis (EDA) to identify patterns, detect high-risk patients, and support healthcare decision-making.

Due to privacy concerns with real-world medical data, this project uses artificially generated data that simulates real patient records.

---
 Problem Statement

Healthcare institutions generate large volumes of patient data, but manual analysis is inefficient and error-prone. Additionally, real datasets are not easily accessible for academic purposes. This project addresses these challenges by creating a synthetic dataset and performing automated analysis.

---
 Dataset Description

The dataset contains 10,000 patient records with the following attributes:

| Column Name    | Description       |
| -------------- | ----------------- |
| Patient_ID     | Unique patient ID |
| Age            | Age (20–80)       |
| Gender         | Male / Female     |
| Blood_Pressure | 80–180            |
| Sugar_Level    | 70–200            |
| Cholesterol    | 150–300           |
| Heart_Rate     | 60–120            |

---

 Objectives

* Generate synthetic healthcare dataset
* Perform data preprocessing and cleaning
* Analyze data using descriptive statistics
* Classify patients into risk categories (Low, Medium, High)
* Identify high-risk patients
* Perform group-based analysis (Age, Gender)
* Study relationships between variables
* Visualize data using charts and graphs
* Derive meaningful healthcare insights

---

 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn

---

 Project Structure

```
Healthcare-Patient-Analysis/
│
├── patient_data.csv
├── processed_patient_data.csv
├── analysis.py
└── README.md
```

---

Steps Involved

1. Data Generation

Synthetic data is generated using NumPy and Pandas with realistic ranges for health parameters.

 2. Data Preprocessing

* Handling missing values
* Removing duplicates
* Checking data types

 3. Exploratory Data Analysis (EDA)

* Mean, Median, Mode
* Standard Deviation
* Distribution analysis

 4. Risk Classification

Patients are categorized based on thresholds:

* High Risk
* Medium Risk
* Low Risk

5. Data Analysis

* Age group vs Risk Level
* Gender-wise comparison
* High-risk patient identification

---
 Sample Output

* Risk distribution of patients
* Correlation between health parameters
* Identification of high-risk individuals

---

 Conclusion

This project demonstrates how synthetic healthcare data can be used to perform meaningful analysis. The system helps in identifying risk patterns and can support better healthcare decisions.

---

 Future Enhancements

* Machine Learning model for prediction
* Real-time patient monitoring system
* Dashboard using Power BI or Tableau
* Integration with real healthcare datasets

---

 How to Run the Project

1. Install required libraries:

```
pip install pandas numpy matplotlib seaborn
```

2. Run the Python script:

```
python analysis.py

