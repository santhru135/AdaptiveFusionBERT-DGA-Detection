# AdaptiveFusionBERT-DGA-Detection

## Detecting and Classifying Zero-Day Domain Flux Attacks Using AdaptiveFusionBERT Framework

This project presents an intelligent cybersecurity framework for detecting and classifying malicious domains generated using Domain Generation Algorithms (DGAs). The proposed system combines DNS anomaly detection, semantic feature extraction using DistilBERT/BERT, and statistical feature analysis to improve zero-day attack detection.

---

## 📌 Project Overview

Modern malware uses DGAs to continuously generate random domain names for command-and-control (C2) communication. Traditional blacklist-based security systems fail to detect these dynamically changing domains.

The proposed **AdaptiveFusionBERT** framework improves detection accuracy using:

- DNS anomaly detection
- Adaptive Z-Score normalization
- Character-level BERT embeddings
- Statistical feature extraction
- Cross-attention feature fusion
- Contrastive multiclass classification

---

## 🚀 Features

- Detects DGA-generated malicious domains
- Supports zero-day attack detection
- Real-time DNS traffic monitoring
- NXDOMAIN anomaly analysis
- Semantic + statistical feature fusion
- Multiclass malware family classification
- CPU-efficient implementation
- Interactive visualization support

---

## 🧠 Technologies Used

- Python
- PyTorch / TensorFlow
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- DistilBERT / BERT
- Deep Learning

---

## 📂 Project Modules

### Module 1 — DNS Data Collection & Preprocessing
- Captures DNS traffic
- Cleans and preprocesses domain names
- Extracts second-level domains (SLD)

### Module 2 — Adaptive DNS Anomaly Detection
- Monitors NXDOMAIN responses
- Uses Adaptive Z-Score normalization
- Flags suspicious domains

### Module 3 — Cross-Attention Feature Fusion
- Extracts semantic embeddings using BERT
- Computes entropy, digit ratio, vowel ratio, etc.
- Combines features using attention mechanisms

### Module 4 — Contrastive Multiclass Classification
- Learns malware family similarities
- Performs final Softmax classification

---

## ⚙️ Workflow

1. Capture DNS traffic
2. Preprocess domains
3. Extract semantic features
4. Compute statistical features
5. Fuse features using cross-attention
6. Detect anomalies
7. Classify malicious domains
8. Predict DGA malware family

---

## 📊 Performance Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

---

## 💻 Hardware Requirements

- Intel i5 or above
- 16GB RAM minimum
- 200GB Storage
- Internet connection

---

## 🛠️ Installation

```bash
git clone https://github.com/your-username/AdaptiveFusionBERT-DGA-Detection.git
cd AdaptiveFusionBERT-DGA-Detection
pip install -r requirements.txt