# 🫁 Pneumonia Detection Using CNN (Chest X-Ray Images)

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-success)
![Medical AI](https://img.shields.io/badge/Domain-Medical%20Imaging-red)

---

## 📌 Project Summary (TL;DR)
Built a **CNN-based deep learning model** to automatically detect **Pneumonia from Chest X-ray images**, achieving **93.1% test accuracy** and **97.6% recall**, which is critical for medical diagnosis.

✔ End-to-end ML pipeline  
✔ Real-world healthcare use case  
✔ Strong evaluation metrics  

---

## 👨‍💻 Author
**Matin Raheman Nadaf**  
B.Tech – Computer Science & Engineering  

---

## 🎯 Problem & Motivation
Manual pneumonia diagnosis from X-rays:
- Requires expert radiologists  
- Is time-consuming  
- Risks missed or late diagnosis  

This project automates detection using **Deep Learning**, improving **speed, consistency, and reliability**.

---

## 🧠 Solution Approach
- Formulated the problem as **binary image classification**
- Designed and trained a **Convolutional Neural Network (CNN)**
- Evaluated performance using **accuracy, precision, recall, F1-score**
- Focused on **high recall** to minimize false negatives

---

## 📂 Dataset Overview
- Chest X-ray images
- Classes:
  - **Normal**
  - **Pneumonia**
- Data split:
  - Training
  - Validation
  - Test

### Sample Dataset Images
![Chest X-rays Dataset](Images/Chest_Xrays.png)

---

## 🏗️ Model Architecture
- Convolution + ReLU layers for feature extraction
- MaxPooling layers to reduce spatial dimensions
- Fully Connected Dense layers
- Sigmoid activation for binary classification

---

## ⚙️ Tech Stack
- **Programming:** Python  
- **Deep Learning:** TensorFlow, Keras  
- **Data Processing:** NumPy  
- **Visualization:** Matplotlib  
- **Image Handling:** OpenCV  

---

## 📊 Results & Evaluation

### 🔹 Test Performance
- **Accuracy:** 93.10%
- **Precision:** 91.81%
- **Recall:** 97.69%
- **F1-Score:** 94.65%
- **Training Accuracy:** 96.68%

> High recall ensures fewer pneumonia cases are missed — a key requirement in healthcare applications.

### 🔹 Confusion Matrix
![Evaluation Metrics](Images/Evaluation.png)


---

## 📈 Training Insights
Training and validation curves show:
- Stable learning behavior
- Decreasing loss across epochs
- Good generalization on unseen data

![Accuracy & Loss Curves](Images/Model_accuracy_loss.png)

---

## 🔍 Sample Predictions
Model outputs **probability of pneumonia** for unseen X-rays along with actual labels.

![Model Output](Images/Output%20Classification.png)

---

## 🚀 Key Takeaways
- Successfully built a **medical image classification system**
- Achieved **industry-relevant evaluation metrics**
- Demonstrated ability to handle **real-world ML workflows**

---

## 🔮 Future Improvements
- Transfer Learning (ResNet, DenseNet, VGG)
- Model explainability using Grad-CAM
- Web deployment using Flask / FastAPI
- Multi-class lung disease classification

---

## ⚠️ Disclaimer
This project is intended for **educational and research purposes only** and is **not a substitute for professional medical diagnosis**.

---

⭐ If you found this project useful, feel free to star the repository!
