# ❤️ RhythmAI – Cardiac Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![License](https://img.shields.io/badge/Status-Academic%20Project-orange)

## 📖 Overview

**RhythmAI** is an AI-powered web platform designed to assist healthcare professionals in the analysis of electrocardiograms (ECGs). The platform combines deep learning models with a modern web application to provide fast and accurate cardiac disease classification.

The project leverages multimodal artificial intelligence by combining ECG signals, ECG images, and patient metadata to improve diagnostic performance.

---

## ✨ Features

* 🔍 ECG signal analysis
* 🖼️ ECG image analysis
* 🧠 Multimodal AI Fusion Model
* 🤖 AI Medical Assistant
* 👨‍⚕️ Doctor Authentication System
* 📊 Patient History Dashboard
* 📁 ECG Upload Interface
* ⚡ Inference in less than 2 seconds (CPU)
* 📈 Interactive Results Visualization

---

## 🏗️ Architecture

```text
                ECG Signal
                     │
                     ▼
              Signal Model
                     │
                     ▼
               Feature Vector
                     │
                     ├────────────┐
                     │            │
ECG Image ──► Image Model         │
                     │            │
                     ▼            │
               Feature Vector     │
                     │            │
             Patient Metadata     │
                     │            │
                     └──────┬─────┘
                            ▼
                 Multimodal Fusion
                            │
                            ▼
              Cardiac Disease Prediction
```

---

## 📊 Dataset

* **PTB-XL Dataset**
* 21,837 annotated ECG records
* Multiple cardiac conditions
* 12-lead ECG signals
* Associated metadata

---

## 🧠 AI Model

* Signal Deep Learning Model
* ECG Image Deep Learning Model
* Multimodal Gated Fusion Network
* Five cardiac classes:

  * NORM
  * MI
  * STTC
  * CD
  * ARR

---

## 📈 Performance

| Metric         | Score                 |
| -------------- | --------------------- |
| Macro F1-Score | **83.3%**             |
| Inference Time | **< 2 seconds (CPU)** |
| Dataset        | **21,837 ECGs**       |

---

## 🛠️ Technology Stack

### Artificial Intelligence

* PyTorch
* NumPy
* Pandas
* WFDB

### Backend

* FastAPI
* SQLAlchemy
* JWT Authentication
* APScheduler

### Frontend

* React
* Vite
* Axios

### Database

* SQLite
* PostgreSQL

---

## 🚀 Installation

```bash
git clone https://github.com/YOUR_USERNAME/rhythmai_pfa.git

cd rhythmai_pfa
```

### Backend

```bash
cd backend

pip install -r requirements.txt

python main.py
```

### Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## 📂 Project Structure

```text
backend/
frontend/
training/
docs/
ecg_data/
```

---

## 🎯 Future Improvements

* Explainable AI (XAI)
* Cloud Deployment
* Mobile Application
* Multi-language Support
* Real-time ECG Streaming
* Additional Cardiac Diseases

---

## 👩‍💻 Author

**Loujein Zaghdoud**

Artificial Intelligence & Big Data Engineering Student

Software Engineering • AI • Big Data • Deep Learning

---

## 📜 Academic Project

This repository contains the implementation of the RhythmAI platform developed as part of a Final Year Project (PFA).
