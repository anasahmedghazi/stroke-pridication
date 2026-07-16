# 🧠 Stroke Prediction Using Machine Learning

## 📌 Overview
A Machine Learning project that predicts the possibility of stroke occurrence based on patient health and lifestyle factors.  
The project includes data preprocessing, exploratory data analysis, model training, evaluation, and a user-friendly GUI for making predictions.

## 🎯 Objective
The main goal is to build a predictive system that helps identify patients who may be at risk of stroke using Machine Learning techniques.

## 📊 Dataset
The project uses a stroke prediction dataset containing medical and demographic features such as:
- Age
- Gender
- BMI
- Glucose Level
- Hypertension
- Heart Disease
- Smoking Status
- Work Type
- Residence Type

## ⚙️ Machine Learning Workflow
- Data Cleaning & Preprocessing
- Encoding Categorical Features
- Feature Scaling
- Handling Class Imbalance
- Exploratory Data Analysis (EDA)
- Model Training and Comparison

## 🤖 Models Used
The following Machine Learning models were implemented and compared:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest

## 🏆 Best Model
**Random Forest Classifier**

Selected because it achieved a strong balance between:
- Stroke detection (Recall)
- Overall performance (ROC-AUC)
- Model interpretability through Feature Importance

## 📈 Evaluation Metrics
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

## 🖥️ GUI Application
A graphical user interface was developed to allow users to:
- Enter patient information
- Predict stroke risk
- Get instant prediction results

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-Learn
- Imbalanced-Learn
- Matplotlib
- Seaborn
- Tkinter (GUI)

## 🚀 Future Improvements
- Improve model performance with advanced tuning
- Add more medical features
- Deploy the application as a web app
