# 🛡️ Intelligent Phishing Website Detection System Using Machine Learning

## 📌 Overview

Phishing attacks are among the most common cybersecurity threats used to steal sensitive information such as usernames, passwords, banking credentials, and personal data. This project leverages Machine Learning techniques to automatically identify phishing websites by analyzing URL characteristics and website-related features.

The system classifies websites as either **Legitimate** or **Phishing**, helping users and organizations improve online security.

---

## 🎯 Problem Statement

Traditional phishing detection methods rely on blacklists and manual verification, which often fail to identify newly created phishing websites.

This project aims to:

✅ Detect phishing websites automatically
✅ Analyze suspicious URL patterns
✅ Improve cybersecurity awareness
✅ Reduce online fraud and credential theft

---

## 🚀 Features

* 🔍 URL-Based Phishing Detection
* 🤖 Machine Learning Classification
* 📊 Data Analysis & Visualization
* 🧹 Data Preprocessing
* ⚡ Feature Engineering
* 📈 Model Evaluation
* 🛡️ Cybersecurity Analytics

---

## 📂 Dataset

The dataset contains various website attributes commonly used in phishing detection.

### Features

* URL Length
* Presence of IP Address
* HTTPS Usage
* Domain Age
* Redirect Count
* Number of Subdomains
* Suspicious Characters
* Website Traffic Information

### 🎯 Target Variable

| Value | Meaning            |
| ----- | ------------------ |
| 0     | Legitimate Website |
| 1     | Phishing Website   |

---

## 🏗️ Project Workflow

### 1️⃣ Data Collection

Gather phishing and legitimate website data from publicly available datasets.

### 2️⃣ Data Preprocessing

* Handle missing values
* Remove duplicates
* Encode categorical variables
* Scale numerical features

### 3️⃣ Feature Engineering

Extract meaningful URL-based features such as:

* URL Length
* Number of Dots
* HTTPS Presence
* Domain Characteristics
* Redirect Information

### 4️⃣ Exploratory Data Analysis (EDA)

* Distribution Analysis
* Correlation Analysis
* Feature Importance Analysis
* Class Balance Analysis

### 5️⃣ Model Training

Machine Learning Algorithms:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

### 6️⃣ Model Evaluation

Performance Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

---

## 🛠️ Technologies Used

### Programming Language

* Python 🐍

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

### Tools

* Jupyter Notebook
* VS Code
* Git & GitHub

---

## 📁 Project Structure

```text
Intelligent-Phishing-Website-Detection-System/
│
├── data/
├── notebooks/
├── models/
├── images/
├── README.md
├── requirements.txt
└── app.py
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone <repository-url>
```

Move to project directory:

```bash
cd Intelligent-Phishing-Website-Detection-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python app.py
```

---

## 📊 Results

The machine learning model successfully classifies websites as **Phishing** or **Legitimate** using URL-based features.

### Benefits

✅ Improved Cybersecurity Awareness
✅ Faster Threat Detection
✅ Automated Website Risk Assessment
✅ Reduced Risk of Credential Theft

---

## 🎓 Skills Demonstrated

* Machine Learning
* Classification Algorithms
* Cybersecurity Analytics
* Feature Engineering
* Data Cleaning
* Exploratory Data Analysis
* Model Evaluation
* Predictive Modeling

---

## 🔮 Future Enhancements

* 🌐 Real-Time URL Scanner
* 🧠 Deep Learning Models
* 📱 Browser Extension
* 📊 Streamlit Dashboard
* ☁️ Cloud Deployment
* 🔍 Explainable AI (SHAP)

---

## 💼 Business Applications

* Enterprise Cybersecurity
* Browser Security Tools
* Threat Intelligence Platforms
* Email Security Systems
* Fraud Detection Solutions

---

## 👨‍💻 Author

**Bindu Mogilicherla**

Aspiring AI & ML Engineer passionate about Artificial Intelligence, Machine Learning, and Cybersecurity Analytics.

⭐ If you found this project useful, consider giving it a star!
