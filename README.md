# 🚀 ML Model Deployment Platform – End-to-End ML Engineering System

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Deployment-green)
![FastAPI](https://img.shields.io/badge/FastAPI-API-teal)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red)
![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-purple)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

# 📌 Project Overview

This project builds a **production-style machine learning deployment platform** for **customer churn prediction**.

The system includes:

- data loading and preprocessing
- model training and evaluation
- best model saving
- experiment tracking with **MLflow**
- inference backend using **FastAPI**
- interactive frontend using **Streamlit**
- containerization with **Docker**

The goal is to create a **complete ML engineering workflow** from raw data to deployable prediction system.

---

# 🎯 Problem Statement

Customer churn prediction is important for:

- customer retention strategy
- subscription business optimization
- telecom analytics
- revenue protection
- targeted intervention campaigns

This project aims to build an **end-to-end churn prediction platform** that can train, track, serve, and interactively use machine learning models.

---

# 📊 Dataset

This project uses the **Telco Customer Churn** dataset.

Main features include:

- `gender`
- `SeniorCitizen`
- `Partner`
- `Dependents`
- `tenure`
- `PhoneService`
- `MultipleLines`
- `InternetService`
- `OnlineSecurity`
- `OnlineBackup`
- `DeviceProtection`
- `TechSupport`
- `StreamingTV`
- `StreamingMovies`
- `Contract`
- `PaperlessBilling`
- `PaymentMethod`
- `MonthlyCharges`
- `TotalCharges`

Target variable:

```text
Churn
```

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Joblib
- MLflow
- FastAPI
- Uvicorn
- Streamlit
- Docker
- Pydantic

---

# 📂 Project Structure

```text
ml-model-deployment-platform/

│
├── api/
│   └── main.py                # FastAPI backend
│
├── app/
│   └── streamlit_app.py       # Streamlit frontend
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   ├── best_model.pkl
│   └── preprocessor.pkl
│
├── notebooks/
│   └── eda.ipynb
│
├── outputs/
│   ├── plots/
│   └── metrics/
│
├── src/
│   ├── data_loader.py
│   ├── preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│   ├── mlflow_tracking.py
│   ├── predict.py
│   └── utils.py
│
├── Dockerfile
├── requirements.txt
└── README.md
```

---

# ⚙️ ML Pipeline

The deployment workflow is:

```text
Raw Dataset
    ↓
Preprocessing Pipeline
    ↓
Model Training
    ↓
Model Evaluation
    ↓
Best Model Saving
    ↓
MLflow Experiment Tracking
    ↓
FastAPI Prediction API
    ↓
Streamlit Frontend
```

---

# 🤖 Models Trained

The project trains and compares multiple classification models:

## 1️⃣ Logistic Regression
Baseline classification model.

## 2️⃣ Random Forest
Ensemble learning model with nonlinear decision boundaries.

## 3️⃣ Gradient Boosting
Boosting-based classifier used for strong tabular performance.

The best model is selected based on evaluation metrics and saved for deployment.

---

# 📈 Evaluation Metrics

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Generated metrics are saved in:

```text
outputs/metrics/model_metrics.csv
```

---

# 🧪 MLflow Experiment Tracking

This project includes **MLflow** for experiment management.

MLflow is used to track:

- model name
- hyperparameters
- evaluation metrics
- saved model artifacts

Run MLflow UI:

```bash
mlflow ui
```

Then open:

```text
http://127.0.0.1:5000
```

---

# 🌐 FastAPI Backend

The FastAPI app exposes:

## `GET /`
Health check endpoint

## `POST /predict`
Returns churn prediction and churn probability.

Run the API:

```bash
uvicorn api.main:app --reload
```

Open docs:

```text
http://127.0.0.1:8000/docs
```

---

# 🖥 Streamlit Frontend

The Streamlit app provides an interactive web interface where users can enter customer details and get a churn prediction.

Run the app:

```bash
streamlit run app/streamlit_app.py
```

Open:

```text
http://localhost:8501
```

---

# 🐳 Docker Support

This project includes a Dockerfile for containerized deployment.

Build image:

```bash
docker build -t ml-model-deployment-platform .
```

Run container:

```bash
docker run -p 8000:8000 ml-model-deployment-platform
```

---

# 📦 Outputs

Important generated files include:

- `models/best_model.pkl`
- `models/preprocessor.pkl`
- `outputs/metrics/model_metrics.csv`
- `outputs/metrics/mlflow_experiment_results.csv`

---

# 🚀 Future Improvements

Possible improvements include:

- model registry integration
- FastAPI + Streamlit multi-service Docker setup
- CI/CD deployment pipeline
- cloud deployment on AWS / Azure / GCP
- user authentication
- batch prediction support
- monitoring and logging

---

# 👨‍💻 Author

Bhushan Patil

AI / Machine Learning Engineer  
Pune, Maharashtra, INDIA