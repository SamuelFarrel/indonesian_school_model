# Itovations' EDA and Modeling on Indonesian School Data

This group project was developed as the **final project for the *Introduction to AI and Data Science*** course.  
It focuses on **Exploratory Data Analysis (EDA)** and **Machine Learning modeling** using datasets related to Indonesian schools and students.  
The goal is to uncover patterns and relationships in **school capacity**, **accreditation**, and **student performance** through data exploration and predictive modeling.

---

## Exploratory Data Analysis (EDA)

The EDA was done using few python libraries like *pandas*, *NumPy*, *Seaborn*, and *Matplotlib* to explore trends and correlations within the datasets and find some meaningful insights or patterns.

EDA Takeaways:
- **New student enrollment** is strongly correlated with **school capacity**, such as the number of teachers and classrooms.  
- **Repeating students** show similar trends between genders but are not significantly influenced by capacity.  
- **Private schools** tend to have better facilities (computer labs, sanitation) compared to public schools, highlighting inequality in infrastructure.  
- **Accreditation levels** are moderately related to teacher certification and overall capacity.  

---

## Modelling Results

### Classification  
Built a **Random Forest model** with **SMOTE oversampling** to predict **school accreditation**.  
**Best Result:** `F1-score = 0.85`

### Regression  
Used a **Gradient Boosting Regressor** to forecast the **number of students repeating a grade**.  
**Best Result:** `RMSE = 4.1`

### Clustering  
Applied **K-Means (Elbow Method)** to identify the most influential attributes separating **high-performing and low-performing schools**. Clusters revealed distinctions based on teacher certification, classroom capacity, and lab availability.

---

## Datasets Used

1. **province_students.csv** — Student distribution by province and education level.  
2. **indonesian_schools_train.csv** — Main dataset containing school attributes (teachers, facilities, curriculum, accreditation).  
3. **indonesian_schools_test_regress.csv** — Dataset for regression experiments (student repetition prediction).  
4. **indonesian_schools_test_classif.csv** — Dataset for classification experiments (school accreditation prediction).
