# AI & ML Internship – Task 1: Data Cleaning & Preprocessing

## 📌 Objective

The objective of this task is to learn how to clean and preprocess raw data before using it for Machine Learning models. Data preprocessing improves data quality and helps build more accurate and reliable ML models.

---

## 🛠️ Tools & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Dataset

Dataset Used: Titanic Dataset

The dataset contains passenger information such as age, gender, ticket class, fare, and survival status.

---

## 📋 Task Performed

### 1. Imported Required Libraries
Imported the following Python libraries:
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### 2. Loaded the Dataset
- Loaded the Titanic dataset using Pandas.
- Displayed the first few rows of the dataset.

### 3. Explored the Dataset
Performed basic data exploration using:
- `head()`
- `shape`
- `info()`
- `describe()`
- `dtypes`

### 4. Checked Missing Values
- Identified missing values using:
  ```python
  df.isnull().sum()