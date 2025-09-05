# Stress Level Prediction from Survey Data 🧠

A data science project that analyzes a stress survey dataset to predict the type of stress (Eustress vs. Distress) a person is experiencing based on their physiological, psychological, and environmental responses.

---

## 📋 Project Overview

This project walks through a complete data science workflow to explore factors related to stress and build a machine learning model to predict stress types. The goal was to identify the key indicators of negative stress (Distress) from survey data.

---

## 📊 Dataset

The dataset used is the `Stress_Dataset.csv`, which contains 843 responses to a survey about stress. The features include responses to questions about physiological symptoms (e.g., `rapid_heartbeat`), environmental factors (e.g., `unpleasant_environment`), and academic pressures (e.g., `peer_competition`).

---

## 🚀 Project Workflow

1.  **Data Exploration & Cleaning**: Loaded the dataset, cleaned the column names, handled outliers (e.g., an age of 100), and performed an initial exploratory data analysis (EDA).
2.  **Data Visualization**: Created visualizations to understand the distributions of age, gender, and stress types. Explored relationships between variables like academic confidence and class attendance.
3.  **Feature Engineering**: Simplified the target variable into a binary classification problem ('Eustress' vs. 'Distress') and prepared the data for modeling.
4.  **Modeling**:
    * Trained a **Logistic Regression** model, which highlighted the challenge of the imbalanced dataset.
    * Trained a **Random Forest Classifier**, which performed better and was able to identify the minority 'Distress' class.
5.  **Model Evaluation**: Evaluated models using accuracy, classification reports, and confusion matrices.
6.  **Feature Importance**: Analyzed the trained Random Forest model to identify the most influential factors for predicting stress.

---

## 💡 Key Findings

* The Random Forest model achieved an accuracy of **92.26%** and was able to successfully identify cases of 'Distress', unlike the simpler Logistic Regression model.
* The most important factors for predicting stress type were physiological symptoms like **rapid heartbeat**, **irritability**, and **headaches**.
* Environmental factors, such as an **unpleasant work/study environment**, were also found to be significant predictors.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** for data manipulation
* **Matplotlib** & **Seaborn** for data visualization
* **Scikit-learn** for machine learning modeling and evaluation

---

## ▶️ How to Run

1.  Clone the repository:
    ```bash
    git clone [https://github.com/Pectoralis-hub/stress-type-prediction.git](https://github.com/Pectoralis-hub/stress-type-prediction.git)
    ```
2.  Install the necessary libraries:
    ```bash
    pip install pandas matplotlib seaborn scikit-learn
    ```
3.  Run the analysis scripts or Jupyter notebook.

---

## ✍️ Author

* **Anjeryan** - *Feel free to add a link to your LinkedIn or another portfolio here!*