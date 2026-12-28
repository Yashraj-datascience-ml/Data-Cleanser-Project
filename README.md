# 🧹 DATA CLEANSER

### Data Preprocessing & Feature Engineering | Python Project

\<p align="center">
&#x20; \<strong>Turning Raw Patient Data into Clean, Reliable & Analysis-Ready Data\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)" />
&#x20; \<img src="[https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)" />
&#x20; \<img src="[https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-Data%20Science-success](https://img.shields.io/badge/Project-Data%20Science-success)" />
\</p>

---

## 📌 Project Overview

**Data Cleanser** is a Python-based Data Preprocessing and Feature Engineering project focused on identifying and handling missing values and detecting and treating outliers in a synthetic Patient Health Records dataset.

The project demonstrates practical data cleaning techniques using Python libraries and statistical methods to prepare a cleaner dataset for downstream machine learning tasks.

## 🎯 Project Objectives

- Generate a synthetic healthcare dataset containing 1,000 patient records.
- Identify and analyse missing values.
- Implement different missing value imputation techniques.
- Detect and treat extreme numerical observations.
- Compare data before and after preprocessing.
- Prepare and export a final cleaned dataset.

## 📊 Dataset Information

**Dataset Name:** Patient Health Records

| Feature        | Description                 | Data Type   |
| -------------- | --------------------------- | ----------- |
| patient_id     | Unique patient identifier   | Integer     |
| age            | Patient age                 | Numerical   |
| gender         | Male / Female               | Categorical |
| region         | North / South / East / West | Categorical |
| bmi            | Body Mass Index             | Float       |
| blood_pressure | Blood pressure              | Float       |
| cholesterol    | Cholesterol level           | Float       |
| glucose        | Fasting glucose level       | Float       |
| disease_risk   | 0 = Low, 1 = High           | Binary      |

**Dataset Size:** 1,000 Records
**Total Features:** 9

*Note: This is a synthetically generated dataset for educational and data science practice purposes. It does not contain real patient records.*

## 🛠️ Technologies & Tools

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Python           | Programming               |
| Jupyter Notebook | Development Environment   |
| Pandas           | Data Manipulation         |
| NumPy            | Numerical Operations      |
| Matplotlib       | Data Visualization        |
| Seaborn          | Statistical Visualization |
| Scikit-learn     | Missing Value Imputation  |
| SciPy            | Statistical Analysis      |

## 🔍 Project Implementation

### 1. Dataset Generation

- Generated 1,000 synthetic patient records.
- Created demographic and medical attributes.
- Introduced artificial missing values.
- Added synthetic extreme observations.

### 2. Exploratory Data Analysis (EDA)

- Dataset structure and shape analysis.
- Data type identification.
- Statistical summary.
- Missing value count and percentage.
- Histograms and boxplot visualizations.

### 3. Missing Value Imputation

The following techniques were implemented:

| Technique                | Application                      |
| ------------------------ | -------------------------------- |
| Mean Imputation          | Numerical values                 |
| Median Imputation        | Numerical values                 |
| Mode Imputation          | Categorical values               |
| Random Sample Imputation | Numerical and categorical values |
| KNN Imputer              | Numerical features               |
| MICE Algorithm           | Numerical features               |

**Additional:** Missing indicator columns were created to preserve information about originally missing entries.

### 4. Outlier Detection & Treatment

Four methods were implemented:

**Z-Score Method**

- Identifies extreme observations using standard deviations.
- Uses an absolute Z-score threshold greater than 3.

**IQR Method**

- Uses Q1, Q3 and Interquartile Range.
- Identifies potential outliers using quartile boundaries.

**Percentile Method**

- Uses the 1st and 99th percentiles.
- Caps values outside selected boundaries.

**Winsorization**

- Limits extreme values using percentile boundaries.
- Preserves the total number of observations.

### 5. Before vs After Comparison

- Compared dataset records across different outlier methods.
- Visualized numerical attributes using boxplots.
- Examined the effect of outlier treatment.
- Checked missing values after imputation.

### 6. Final Clean Dataset

The final dataset was prepared using:

- MICE imputation for numerical attributes.
- Most Frequent Imputation for Gender and Region.
- Winsorization for selected medical attributes.
- Original `disease_risk` target variable preserved.

**Final Output:** `final_cleaned_patient_health_records.csv`

## 📈 Project Visualizations

The repository includes visualizations generated during the project:

- Missing Values in Patient Health Records
- Distribution of Medical Attributes
- Boxplot of Four Medical Attributes
- Outliers Before Treatment
- Outlier Treatment – Before vs After

These visualizations help understand data quality and the impact of preprocessing techniques.

## 📁 Project Files

| File                                           | Description                    |
| ---------------------------------------------- | ------------------------------ |
| `Data_Cleanser.ipynb`                          | Complete Python implementation |
| `patient_health_records.csv`                   | Original synthetic dataset     |
| `final_cleaned_patient_health_records.csv`     | Final cleaned dataset          |
| `Boxplot of four medical attributes.png`       | Medical attribute boxplots     |
| `Distribution of Medical Attributes.png`       | Distribution charts            |
| `Missing Values in Patient Health Records.png` | Missing value visualization    |
| `Outlier Treatment_Before vs After.png`        | Outlier treatment comparison   |
| `outliers before treatment.png`                | Initial outlier visualization  |

## ⚙️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/Yashraj-datascience-ml/Data-Cleanser-Project.git
```

**Step 2:** Navigate to the project folder.

```bash
cd Data-Cleanser-Project
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy missingno
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Data_Cleanser.ipynb` and execute the cells in sequence.

*Note: The notebook uses relative file paths. Keep the notebook and dataset in the expected folder structure when running it locally, or adjust the paths accordingly.*

## 🏁 Expected Outcome

By completing this project, we demonstrate practical understanding of:

- Data Cleaning and Preprocessing.
- Missing Value Imputation.
- Statistical Outlier Detection.
- Data Visualization.
- Numerical and Categorical Data Handling.
- Preparing datasets for Machine Learning.

## 👨‍💻 Author

**Yashraj Sharma**

Data Science & Machine Learning Learner

**Skills:** Python | Pandas | NumPy | SQL | Excel | Power BI | Machine Learning

---

\<p align="center">   \<strong>DATA CLEANSER\</strong>\<br/>   Cleaning Data. Improving Quality. Enabling Better Analysis. \</p>

\<p align="center">   ⭐ If you find this project useful, feel free to explore the repository! \</p>
