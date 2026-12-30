# Intelligent_Network_Intrusion_Detection_Random_Forest
An intelligent Network Intrusion Detection System (NIDS) leveraging a Random Forest ensemble model to identify anomalous patterns and cyber threats in network traffic.

# Intelligent Network Intrusion Detection System (Random Forest)

A machine learning-based Network Intrusion Detection System (NIDS) built with a **Random Forest Classifier** to detect and classify malicious network traffic. This project trains and evaluates the model using the **NSL-KDD** benchmark dataset (`KDDTrain+` and `KDDTest+`).

---

## 📌 Project Overview

Network intrusions and cyberattacks pose significant threats to modern infrastructure. This project applies supervised machine learning to analyze network connection records and distinguish between normal traffic and various attack types with high accuracy and low false-alarm rates.

---

## 📊 Dataset

This project uses the **NSL-KDD** dataset, an improved version of the classic KDD'99 dataset that removes redundant records to prevent biased evaluation.

* **`KDDTrain+.txt`** — Used for training the Random Forest model.
* **`KDDTest+.txt`** — Used for evaluating the model's generalization performance on unseen network traffic (including attack types not present in the training set).

### Attack Categories
The dataset classifies network traffic into **Normal** traffic and four major attack categories:
1. **DoS** (Denial of Service)
2. **Probe** (Surveillance and scanning)
3. **R2L** (Remote to Local unauthorized access)
4. **U2R** (User to Root privilege escalation)

---

## ⚙️ Workflow & Methodology

1. **Data Loading:** Load `KDDTrain+` and `KDDTest+` with the 41 feature columns, attack label, and difficulty level.
2. **Data Preprocessing:**
   * Handle categorical features (`protocol_type`, `service`, `flag`) using encoding (e.g., One-Hot or Label Encoding).
   * Drop the `difficulty_level` column if not used as a feature.
   * Map specific attack labels into binary (`Normal` vs `Attack`) or multi-class categories (`Normal`, `DoS`, `Probe`, `R2L`, `U2R`).
   * Scale numerical features where necessary.
3. **Model Training:** Train a `RandomForestClassifier` (from `scikit-learn`) on the preprocessed `KDDTrain+` dataset.
4. **Evaluation:** Test the trained model on `KDDTest+` using standard classification metrics:
   * Accuracy
   * Precision, Recall, and F1-Score
   * Confusion Matrix

---

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn`
* **Visualization:** `matplotlib`, `seaborn`

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/abdvrrahmaan/Intelligent_Network_Intrusion_Detection_Random_Forest.git](https://github.com/abdvrrahmaan/Intelligent_Network_Intrusion_Detection_Random_Forest.git)
cd Intelligent_Network_Intrusion_Detection_Random_Forest
