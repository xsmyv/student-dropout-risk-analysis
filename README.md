**Student Dropout Risk Analysis and Prediction Using Machine Learning** 

**Author: Xsmyv Okechukwu**

**Problem Statement**



Student dropout is a critical issue in higher education institutions, affecting graduation rates and institutional performance. This project focuses on identifying the key academic, behavioral, and environmental factors that influence whether a student drops out or remains enrolled. The goal is to develop a data-driven approach that enables early identification of at-risk students, allowing academic advisors and support services to intervene before withdrawal occurs.



**Dataset Description**

* Source: Kaggle; Student Dropout Prediction Dataset
* Size: 10,000 rows × 19 columns
* Target Variable: Dropout Status (0 = Retained, 1 = Dropped Out)



**Key Feature Groups:**

* Academic Factors: GPA, Attendance Rate.
* Psychological Factors: Stress Index.
* Environmental Factors: Internet Access, Part-Time Job,  Scholarship Status.



**Project Objectives**

* Identify students at risk of dropping out early.
* Analyze academic, behavioral, and environmental drivers of dropout.
* Build a predictive classification model using Logistic Regression.
* Evaluate model performance.
* Develop an interactive Tableau dashboard for insights and storytelling
* 

**Tools \& Technologies Used**

* **Language**: Python
* **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
* **Visualization**: Tableau
* **Model**: Logistic Regression



**Methodology**

1. Data Cleaning and preprocessing (handling missing values, scaling features)
2. Exploratory Data Analysis (EDA) to identify key patterns and relationships
3. Feature selection based on EDA insights
4. Model training using Logistic Regression
5. Handling class imbalance using class weighting
6. Threshold tuning (0.4 and 0.5) to optimize recall vs precision
7. Model evaluation using Accuracy, Precision, Recall, and F1-score



**Key Findings**

* GPA is the strongest predictor of student dropout
* Stress levels significantly increase dropout risk
* Attendance, scholarship, internet access, and part-time jobs show moderate influence
* Demographic factors such as gender, department, and parental education have minimal impact
* Dropout is primarily driven by academic performance and psychological pressure



**Recommendations \& Interventions**

* Early academic monitoring for students with declining GPA
* Stress-based counselling interventions for high-risk students
* Targeted support for students with part-time jobs or limited internet access
* Scholarship and financial support optimization for vulnerable students
* Data-driven intervention strategies for academic advisors and support staff



**Conclusion**

This project demonstrates that student dropout is primarily driven by academic performance and stress-related factors, while demographic variables have limited predictive power. The combination of machine learning modeling and Tableau-based visualization provides actionable insights that can support early intervention strategies and improve student retention outcomes.



