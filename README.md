 # 🛡️ AI Spam & Phishing Detection System

An end-to-end **Machine Learning based web application** that detects **Spam and Phishing attacks** in:

- 📧 Emails  
- 📩 SMS Messages  
- 🔗 URLs  
- 📷 QR Codes  

Built using **Python, Scikit-learn, NLP, OpenCV, and Flask**, this project provides **real-time threat detection** with an interactive web interface.

---

## 🚀 Key Features

- ✅ Email Spam Detection  
- ✅ SMS Spam Detection  
- ✅ Phishing URL Detection  
- ✅ QR Code Phishing Detection (OpenCV)  
- ✅ Real-time Prediction  
- ✅ Color-coded Results (Spam 🔴 / Ham 🟢)  
- ✅ Detection History Panel  
- ✅ Modular ML Training Pipeline  

---

## 🧠 Tech Stack

### 🔹 Backend
- Python  
- Flask  

### 🔹 Machine Learning
- Scikit-learn  
- Logistic Regression  
- Support Vector Classifier (SVC)  
- TF-IDF Vectorizer  
- Label Encoding  

### 🔹 Deep Learning (Extension Ready)
- LSTM (TensorFlow/Keras)  

### 🔹 Computer Vision
- OpenCV (QR Code Scanning)  

### 🔹 Frontend
- HTML  
- CSS  
- Bootstrap  

---

## 📂 Project Structure

```
AI-Spam-Phishing-Detector/
│
├── 📁 models/                     # Saved ML models
│   ├── email_model.pkl
│   ├── url_model.pkl
│   ├── vectorizer.pkl
│   └── label_encoder.pkl
│
├── 📁 templates/                  # HTML files (Frontend)
│   └── index.html
│
├── 📁 static/                     # CSS / Static assets
│   └── styles.css
│
├── 🧠 train_models.py             # Model training script
├── 🚀 app.py                      # Main Flask application
└── 📦 requirements.txt            # Project dependencies
```
---

## ⚙️ How It Works

### 1️⃣ Text-Based Detection (Email / SMS / URL)

- Text Preprocessing  
- TF-IDF Vectorization  
- Classification using:
  - Logistic Regression  
  - SVC  
- Output: **Spam / Ham**

---

### 2️⃣ QR Code Detection

- Upload QR image  
- Decode using OpenCV  
- Extract URL from QR  
- Analyze using phishing detection model  
- Display final result instantly  

---

## 🛠 Installation & Setup

### Step 1: Clone the Repository
bash-
```
git clone https://github.com/your-username/AI-Spam-Phishing-Detector.git
cd AI-Spam-Phishing-Detector
```

### Step 2: Install Dependencies
``` 
pip install -r requirements.txt
```

### Step 3: Train Models (Optional if models already saved)
``` 
python train_models.py
```

### Step 4: Run the Application
``` 
python app.py
```

Open in browser:

http://127.0.0.1:5000/

## 📊 Machine Learning Pipeline

1. Data Cleaning  
2. Text Preprocessing  
3. TF-IDF Feature Extraction  
4. Model Training  
5. Model Saving using joblib  
6. Deployment with Flask  

## 🔒 Use Cases

- Detect phishing links in SMS
- Prevent malicious email attacks
- Identify fake banking/payment links
- Scan suspicious QR codes
- Cybersecurity awareness tool

## 📈 Future Improvements

- Chrome Extension Integration
- Cloud Deployment (AWS / Render)
- Model Performance Dashboard
- Deep Learning Enhancement
- Database Logging System