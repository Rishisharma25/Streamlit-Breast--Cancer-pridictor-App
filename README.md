# 🩺 Breast Cancer Prediction System

## 📖 Overview

This project is a Machine Learning-powered web application developed using Streamlit to predict whether a breast tumor is **Benign** or **Malignant** based on cell nuclei measurements.

The application provides an interactive interface where users can adjust feature values using sliders and instantly receive predictions along with probability scores and visual analytics.

---

## 🚀 Features

* Interactive Streamlit Web Interface
* Breast Cancer Prediction using Logistic Regression
* Data Preprocessing and Feature Scaling
* Probability Score for Predictions
* Radar Chart Visualization using Plotly
* User-Friendly Sidebar Controls
* Real-Time Predictions

---

## 🛠️ Tech Stack

### Frontend

* Streamlit

### Machine Learning

* Scikit-Learn
* Logistic Regression

### Data Processing

* Pandas
* NumPy

### Visualization

* Plotly

### Model Storage

* Pickle

---

## 📂 Project Structure

```bash
Breast-Cancer-Prediction/
│
├── app.py                 # Streamlit Application
├── main.py                # Model Training Script
│
├── data/
│   └── data.csv           # Dataset
│
├── model/
│   ├── model.pkl          # Trained Model
│   └── scaler.pkl         # Feature Scaler
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

The project uses the Wisconsin Breast Cancer Dataset containing various cell nuclei measurements such as:

* Radius
* Texture
* Perimeter
* Area
* Smoothness
* Compactness
* Concavity
* Symmetry
* Fractal Dimension

These features are used to classify tumors as:

* **Benign (B)**
* **Malignant (M)**

---

## 🤖 Machine Learning Workflow

1. Load Dataset
2. Clean Data
3. Encode Target Variable
4. Scale Features using StandardScaler
5. Train Logistic Regression Model
6. Save Model and Scaler using Pickle
7. Deploy Prediction Interface with Streamlit

---

## ⚡ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Breast-Cancer-Prediction.git
cd Breast-Cancer-Prediction
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Application

```bash
streamlit run app.py
```

---

## 📈 Model Performance

The model is trained using Logistic Regression with feature scaling and train-test split validation.

Evaluation Metrics:

* Accuracy Score
* Classification Report
* Prediction Probabilities

---

## 🎯 Learning Objectives

This project was developed to strengthen understanding of:

* Machine Learning Fundamentals
* Data Preprocessing
* Model Training & Evaluation
* Streamlit Development
* Interactive Data Visualization
* End-to-End ML Project Deployment

---

## 👨‍💻 Author

**Rishi Sharma**

B.Tech (Artificial Intelligence & Machine Learning)

Passionate about Machine Learning, Data Science, Python Development, and Building Real-World AI Applications.

---

⭐ If you found this project useful, consider giving it a star on GitHub!
