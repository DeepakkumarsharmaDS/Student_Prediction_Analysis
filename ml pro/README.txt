README - Student Academic Performance Prediction Project
=========================================================

Project Title: Explainable Machine Learning for Student Academic Performance Prediction
Module: Data Mining and Machine Learning
College: National College of Ireland
Dataset: UCI Student Performance Dataset (student-mat.csv)


---------------------------------------------------------
What this project does
---------------------------------------------------------

This project predicts whether a student will pass or fail
their final exam using only behavioural and lifestyle information
like study time, absences, family background and social habits.

We used three machine learning models and compared them:
- Logistic Regression
- Random Forest
- Gradient Boosting

We also used SHAP to explain why the model made each prediction.
The best model was Random Forest with a ROC-AUC of 0.6477.


---------------------------------------------------------
Files included
---------------------------------------------------------

student_performance_xai.py  - main Python code file
student-mat.csv             - dataset file (from UCI)
ieee_report_final.docx      - the IEEE format report
README.txt                  - this file


---------------------------------------------------------
How to run the code
---------------------------------------------------------

Step 1 - Make sure you have Python installed (Python 3.8 or above)

Step 2 - Install the required libraries by running this in terminal:

    pip install pandas numpy matplotlib seaborn scikit-learn shap

Step 3 - Put the dataset file (student-mat.csv) in the same
         folder as the Python file

Step 4 - Run the code:

    python student_performance_xai.py

That is it. The code will run and save the output plots
in the same folder automatically.


---------------------------------------------------------
Output files the code creates
---------------------------------------------------------

eda_plots.png           - exploratory data analysis charts
confusion_matrix.png    - confusion matrix for Random Forest
roc_curves.png          - ROC curves for all 3 models
feature_importance.png  - top 15 features by importance
shap_summary.png        - SHAP beeswarm summary plot
shap_bar.png            - SHAP bar chart
shap_waterfall.png      - local explanation for one student


---------------------------------------------------------
Libraries and versions used
---------------------------------------------------------

Python          3.8+
pandas          1.5.0
numpy           1.23.0
matplotlib      3.6.0
seaborn         0.12.0
scikit-learn    1.1.0
shap            0.41.0


---------------------------------------------------------
Dataset information
---------------------------------------------------------

Dataset name  : UCI Student Performance Dataset
File used     : student-mat.csv (Math course)
Source        : https://archive.ics.uci.edu/ml/datasets/student+performance
Number of rows: 395 students
Separator     : semicolon (;)

Note: The dataset file is not included in this submission
because it is publicly available at the link above.
Just download student-mat.csv and place it in the same
folder as the Python file before running.


---------------------------------------------------------
Random seed
---------------------------------------------------------

We used random_state = 42 everywhere in the code so that
results are the same every time you run it.


---------------------------------------------------------
Contact
---------------------------------------------------------

If there are any issues running the code please check
that all libraries are installed and the dataset file
is in the correct folder.
