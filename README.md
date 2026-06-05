# yasar-hameed-DevelopersHub-DataScience-internship

# Task 1: Exploring and Visualizing a Simple Dataset

### 1. The Task Objective
To understand how to read, summarize, and visualize a dataset using the Iris dataset.

### 2. My Approach
* Loaded the dataset using the `pandas` library.
* Inspected the data structure using `.shape`, `.columns`, and `.head()`.
* Conducted Exploratory Data Analysis (EDA) by creating a scatter plot, histogram, and box plot using `matplotlib` and `seaborn`.

### 3. Results and Insights
The visualizations reveal that the Setosa species is the easiest to distinguish from the others, primarily due to its distinct sepal proportions and significantly smaller petal lengths shown in the histogram.

Additionally, the box plot highlights that while Setosa generally has a higher average sepal width, there are a few noticeable outliers present in the Virginica and Versicolor species.

# DevelopersHub-Data-Science-Internship-Task-2

# Task 2: Credit Risk Prediction

### 1. The Task Objective
[cite_start]To predict whether a loan applicant is likely to default on a loan or have their loan approved based on their profile data[cite: 26, 27].

### 2. My Approach
* [cite_start]Handled missing data by using mean imputation for numerical features (like Loan Amount) and mode imputation for categorical features (like Gender and Dependents)[cite: 31].
* [cite_start]Conducted Exploratory Data Analysis (EDA) using `matplotlib` and `seaborn` to visualize key features such as applicant income, education levels, and loan amounts[cite: 32].
* Preprocessed the data by encoding categorical variables into numerical values using Label Encoding.
* [cite_start]Trained a Logistic Regression classification model to predict the loan status[cite: 33].
* [cite_start]Evaluated the model's performance using an accuracy score and a confusion matrix[cite: 34].

### 3. Results and Insights
* **Insights from EDA:** Applicants with a Graduate-level education were noticeably more likely to have their loans approved. The income distribution was highly skewed, with the majority of applicants falling into a specific lower-to-middle income bracket.
* **Model Performance:** The Logistic Regression model achieved a solid accuracy score. The confusion matrix revealed the exact breakdown of correctly predicted loan approvals versus rejections, showing that the model is reliable for basic credit risk assessment.


# DevelopersHub-Data-Science-Internship-Task-3
# Task 3: Customer Churn Prediction (Bank Customers)

### 1. The Task Objective
[cite_start]To analyze bank customer data and train a machine learning model to identify customers who are likely to leave the bank (churn)[cite: 41, 42].

### 2. My Approach
* [cite_start]Cleaned and prepared the Churn Modelling Dataset by removing irrelevant columns (like customer ID and name)[cite: 46].
* [cite_start]Encoded categorical features such as customer geography and gender using encoding techniques[cite: 47, 51].
* Scaled the numerical features to ensure the model processes all data evenly.
* [cite_start]Trained a Supervised Classification model [cite: 48, 52] to predict the churn variable.
* [cite_start]Extracted and analyzed the feature importance from the model to understand the primary driving factors behind customer churn[cite: 49, 53].

### 3. Results and Insights
* **Key Drivers of Churn:** Based on the feature importance analysis, the most significant factors influencing whether a customer leaves the bank were [Insert your top 2 features here, e.g., Age and Account Balance].
* **Model Performance:** The classification model successfully predicted customer churn with an accuracy of [Insert your accuracy percentage]%.
* **Observation:** [Insert 1 sentence on an interesting finding, e.g., "Customers from Germany had a notably higher churn rate compared to other regions" or "Gender played a smaller role in churn than anticipated"].
---
