# Financial Fraud Detection Agent

## Overview
This project implements an AI-based system to detect fraudulent financial transactions in real time. The system uses data preprocessing, feature engineering, anomaly detection, and visualization techniques to identify suspicious activities.

---

## Problem Statement
Financial fraud is a major issue in digital transactions. The objective of this project is to develop an intelligent agent that can detect fraudulent transactions efficiently and generate alerts.

---

## Dataset
- Dataset used: Credit Card Fraud Detection Dataset  
- Source: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud  

Note: The dataset is not included in this repository. Please download it from the above link and place it in the `data/` folder.

---

## Project Workflow

The project is divided into five stages:

1. Data Preprocessing  
   - Handling missing values  
   - Data cleaning  
   - Feature selection  

2. Feature Engineering  
   - Creating new features such as balance differences  
   - Identifying suspicious transaction patterns  

3. Unsupervised Model  
   - Isolation Forest used for anomaly detection  
   - Fraud transactions detected as anomalies  

4. Visualization  
   - Fraud distribution  
   - Transaction analysis  
   - Correlation heatmaps  

5. Interpretation and Ethics  
   - Model limitations  
   - Ethical considerations such as privacy, bias, and false positives  

---

## Technologies Used

- Python 3.10+  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## How to Run the Project

### Step 1: Clone the Repository
```bash
git clone https://github.com/Asra-jml/Fraud_detection_PS7.git
cd Fraud_detection_PS7
