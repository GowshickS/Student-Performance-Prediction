<div align="center">

# 🎓 Student Performance Prediction

### 🚀 A Comparative Machine Learning Study

**Predicting Student Performance & Parent Satisfaction using Machine Learning**

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge\&logo=scikit-learn\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas\&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)

<br>

![GitHub repo size](https://img.shields.io/github/repo-size/Anandh9344/Student-Performance-Prediction?style=flat-square)
![GitHub stars](https://img.shields.io/github/stars/Anandh9344/Student-Performance-Prediction?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/Anandh9344/Student-Performance-Prediction?style=flat-square)

</div>

---

## 🌟 About The Project

**Student Performance Prediction** is a machine learning project that analyzes the relationship between **student engagement, attendance, academic performance, and parent satisfaction**.

Using the **xAPI-Edu-Data** dataset containing **480 student records and 17 features**, the project compares **7 different machine learning algorithms** across multiple prediction tasks.

> 💡 **Goal:** Discover which machine learning approaches are most effective for understanding student behaviour and predicting educational outcomes.

---

## 🎯 Prediction Tasks

<table>
<tr>
<td width="33%" align="center">

### 📚 Student Performance

Predict the student's overall performance:

**Low · Middle · High**

</td>

<td width="33%" align="center">

### 👨‍👩‍👧 Parent Satisfaction

Predict parent satisfaction:

**Good · Bad**

</td>

<td width="33%" align="center">

### 📈 Engagement Analysis

Predict continuous:

**Discussion Score**

</td>
</tr>
</table>

---

## 🧠 Machine Learning Models

The project compares **7 algorithms**:

| #   | Algorithm                | Type           |
| --- | ------------------------ | -------------- |
| 1️⃣ | 📈 Linear Regression     | Regression     |
| 2️⃣ | 🎯 Logistic Regression   | Classification |
| 3️⃣ | 🌳 Decision Tree         | Classification |
| 4️⃣ | 🌲 Random Forest         | Classification |
| 5️⃣ | ⚡ Support Vector Machine | Classification |
| 6️⃣ | 📍 K-Nearest Neighbors   | Classification |
| 7️⃣ | 🔮 Naive Bayes           | Classification |

---

## 📊 Dataset

### `xAPI-Edu-Data.csv`

The dataset contains **480 students × 17 features** covering:

```text
👤 Demographics
├── Gender
├── Nationality
└── Place of Birth

📚 Academic Information
├── Stage
├── Grade
├── Section
├── Topic
└── Semester

🧑‍💻 Student Engagement
├── Raised Hands
├── Resources Visited
├── Announcements Viewed
└── Discussion

📅 Attendance
└── Absence Days

👨‍👩‍👧 Parent Feedback
├── Parent Survey
└── Parent School Satisfaction

🏆 Outcome
└── Overall Performance Class
```

### 🔑 Core Features

`raisedhands` · `VisITedResources` · `AnnouncementsView` · `Discussion` · `StudentAbsenceDays`

---

## 🏆 Model Performance

| 🤖 Model               | 🎯 Target           |      📊 Result |
| :--------------------- | :------------------ | -------------: |
| 📈 Linear Regression   | Discussion          | **R² = 0.206** |
| 🎯 Logistic Regression | Parent Satisfaction |      **80.2%** |
| 🌳 Decision Tree       | Student Class       |      **77.1%** |
| 🌲 Random Forest       | Student Class       |      **75.0%** |
| ⚡ SVM                  | Parent Satisfaction |      **77.1%** |
| 📍 KNN                 | Parent Satisfaction |      **80.2%** |
| 🔮 Naive Bayes         | Parent Satisfaction |      **79.2%** |

### 🥇 Best Classification Result

<div align="center">

## 🎯 80.2%

### Logistic Regression & KNN

**Highest classification accuracy achieved in the study**

</div>

---

## 🔬 ML Pipeline

```mermaid
flowchart LR
    A[📂 Dataset] --> B[🔍 Data Exploration]
    B --> C[🧹 Preprocessing]
    C --> D[🔤 Feature Encoding]
    D --> E[🎯 Feature Selection]
    E --> F[✂️ Train / Test Split]
    F --> G[⚖️ Feature Scaling]
    G --> H[🤖 Model Training]
    H --> I[🔮 Prediction]
    I --> J[📊 Evaluation]
    J --> K[📈 Visualization]
```

---

## 📈 Key Findings

### 🔥 What did we learn?

* 🧑‍💻 **Student engagement** is an important signal for predicting educational outcomes.
* 🏆 **Logistic Regression and KNN** achieved the highest classification accuracy of **80.2%**.
* 🌳 The **Decision Tree achieved 77.1%**, slightly outperforming the Random Forest on the tested split.
* 📈 Engagement activity showed a **positive but limited relationship** with Discussion scores.
* ⚡ Simpler models performed surprisingly well compared with more complex algorithms.
* 📊 Behavioural features such as `raisedhands`, `Discussion`, and `VisITedResources` were repeatedly useful across models.

---

## 🛠️ Technology Stack

<div align="center">

| Technology              | Purpose                       |
| ----------------------- | ----------------------------- |
| 🐍 **Python**           | Programming                   |
| 🐼 **Pandas**           | Data manipulation             |
| 🔢 **NumPy**            | Numerical computing           |
| 🤖 **Scikit-learn**     | Machine learning              |
| 📊 **Matplotlib**       | Data visualization            |
| 📓 **Jupyter Notebook** | Development & experimentation |

</div>

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Anandh9344/Student-Performance-Prediction.git
cd Student-Performance-Prediction
```

### 2️⃣ Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### 3️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

> ⚠️ Make sure `xAPI-Edu-Data.csv` is located in the expected project directory.

---

## 📁 Project Structure

```text
📦 Student-Performance-Prediction
│
├── 📊 xAPI-Edu-Data.csv
│
├── 📓 student_performance_prediction.ipynb
│
├── 🖼️ figures/
│   ├── linear_regression.png
│   ├── logistic_regression.png
│   ├── decision_tree.png
│   ├── random_forest.png
│   ├── svm.png
│   ├── knn.png
│   └── naive_bayes.png
│
└── 📄 README.md
```

---

## 📊 Evaluation Metrics

Different metrics were used depending on the prediction task.

### 📈 Regression

**R² Score**

Measures how well the model explains variation in the target.

**RMSE**

Measures the average magnitude of prediction errors.

### 🎯 Classification

**Accuracy**

Measures the percentage of correctly classified samples.

**Confusion Matrix**

Shows correct and incorrect predictions for each class.

---

## 💡 Why This Project?

This project demonstrates a complete machine learning workflow:

```text
Data
 ↓
Exploration
 ↓
Preprocessing
 ↓
Feature Engineering
 ↓
Model Selection
 ↓
Training
 ↓
Prediction
 ↓
Evaluation
 ↓
Comparison
```

It also provides a practical comparison between:

**Linear → Tree-based → Ensemble → Distance-based → Probabilistic → Margin-based models**

---

## 🎯 Conclusion

The experiment shows that **model complexity does not always guarantee better performance**.

On this dataset, **Logistic Regression and KNN reached the highest observed classification accuracy of 80.2%**, demonstrating that relatively simple algorithms can perform very well when the selected features contain meaningful behavioural information.

Overall, the project highlights how **student engagement and attendance data can be used to explore and predict educational outcomes using machine learning.**

---

## 👨‍💻 Author

<div align="center">

### **Gowshick**

💻 Machine Learning Enthusiast
📊 Data Science & Analytics
🤖 AI & ML Learner

<br>

⭐ **If you found this project useful, consider starring the repository!**

</div>

---

<div align="center">

### 🚀 Learn. Build. Experiment. Predict.

**Made with ❤️ and Python**

</div>
