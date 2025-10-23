# 🧠 Animal Recognition for Autonomous Driving

This project, **"Animal Recognition for Autonomous Driving"**, was developed as part of a university course in *Deep Learning and Artificial Neural Networks*.  
The goal is to create a **Convolutional Neural Network (CNN)** capable of distinguishing **animals from vehicles** in images, contributing to safer autonomous driving systems and wildlife monitoring.

---

## 🚗 Project Overview

**VisionTech Solutions** aims to develop an intelligent image recognition system to help reduce traffic accidents caused by unexpected animal crossings.  
The system uses real-time image classification to distinguish **animals** from **vehicles**, allowing municipalities to install smart cameras that alert drivers through electronic road signs.

### 🎯 Objectives

- **Automation:** Enable automatic detection of animals and vehicles without manual monitoring.  
- **Accuracy:** Achieve high classification precision using CNNs.  
- **Efficiency:** Process large amounts of image data in real time.  
- **Safety:** Improve road safety and protect both animals and drivers.

---

## 📂 Dataset

- **Dataset Used:** [CIFAR](https://www.cs.toronto.edu/~kriz/cifar.html)  
- Contains thousands of labeled images across multiple categories, including **animals** and **vehicles**.  
- The dataset was preprocessed and split into training, validation, and test sets.

---

## 🧩 Model Architecture

- **Model Type:** Convolutional Neural Network (CNN)  
- **Framework:** TensorFlow / Keras  
- **Layers:**
  - Convolutional layers for feature extraction  
  - MaxPooling layers for dimensionality reduction  
  - Fully connected (Dense) layers for classification  
  - Softmax activation for multi-class output  

---

## ⚙️ Training and Evaluation

- **Loss Function:** Categorical Cross-Entropy  
- **Optimizer:** Adam  
- **Metrics:** Accuracy, Precision, Recall  
- **Evaluation:**
  - Model accuracy on the test set  
  - Confusion matrix analysis to identify misclassifications  
  - Discussion on model limitations and possible improvements

---

## 📊 Results

- The trained model successfully classifies images as either **animal** or **vehicle**.  
- Performance metrics demonstrate good generalization on unseen data.  
- Misclassification patterns were analyzed to guide future improvements (e.g., deeper architectures or data augmentation).

---

## 🚀 Future Improvements

- Implement real-time video recognition using OpenCV.  
- Extend the dataset with higher-resolution and more diverse samples.  
- Optimize the model for embedded hardware used in autonomous vehicles.  

---

## 🧑‍💻 Author

** RICCARDO CIULLINI **  
*Deep Learning and Artificial Neural Networks Project – Academic Year 2025* 
