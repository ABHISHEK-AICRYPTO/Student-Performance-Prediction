# 🎓 Student Performance Prediction

A Machine Learning web application that predicts students' final marks based on their study hours, attendance percentage, and previous exam marks.

## 🚀 Project Overview

This project uses a Random Forest Regression model to predict student performance. Users can enter student details through an interactive Streamlit web interface and get predicted final marks.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib

## 📊 Input Features

- Study Hours
- Attendance Percentage
- Previous Exam Marks

## 🤖 Machine Learning Model

- Algorithm: Random Forest Regressor
- Number of Estimators: 100
- Random State: 42

## 📈 Model Evaluation

- Mean Absolute Error (MAE): 2.25
- R² Score: 0.99

**Note:** These evaluation results are based on a very small synthetic dataset of 20 records and should not be considered representative of real-world performance.

## 💻 How to Run the Project

1. Clone or download this repository.
2. Open the project folder.
3. Install the required dependencies.
4. Run the application:

```bash
python -m streamlit run app.py
```

5. Open the local URL displayed in the terminal.

## 📁 Project Structure

```text
Student_Performance_Prediction/
│
├── app.py
├── student_performance_model.pkl
├── requirements.txt
└── README.md
```
## 📸 Project Screenshot

![Student Performance Prediction App](student_prediction_app.png)

## 🚀 Live Demo

[Click here to use Student Performance Prediction App](https://student-performance-prediction-ogna2macjun7nmrfrk862n.streamlit.app/)

## ⚠️ Disclaimer

This project is an educational demonstration. Predictions are based on a small synthetic dataset and are not validated for real student assessments.

## 👨‍💻 Author

Student Performance Prediction – Machine Learning Project
