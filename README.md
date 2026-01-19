[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farhanputrabungamayang/Plant-Classification-CNN/blob/main/Plant_Classification_CNN.ipynb)

# 🌿 Plant Classification using CNN

This repository contains the implementation of a **Convolutional Neural Network (CNN)** for classifying Monocot and Dicot plants based on leaf shape images. This project was developed as a final year thesis (Skripsi) at **Gunadarma University**.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=for-the-badge&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-Deep_Learning-red?style=for-the-badge&logo=keras)

## 📊 Project Overview

* **Objective:** To classify plant types (Monocot vs Dicot) using digital image processing and Deep Learning.
* **Method:** Convolutional Neural Network (CNN) with custom architecture.
* **Accuracy:** Achieved **98% accuracy** on the test dataset.
* **Dataset:** Collected from [Source, e.g., Kaggle / Field Observation] consisting of X images.

## 🧠 Model Architecture

The model utilizes a sequential CNN architecture with the following layers:
1.  **Conv2D** + ReLU Activation + MaxPooling
2.  **Conv2D** + ReLU Activation + MaxPooling
3.  **Flatten** Layer
4.  **Dense** (Fully Connected) + Dropout
5.  **Output Layer** (Sigmoid/Softmax)

## 📸 Prediction Demo

*(Masbro bisa taruh screenshot hasil prediksi di sini, misal: Gambar Daun -> Label: Monocot 99%)*

| Input Image | Prediction | Confidence |
| :---: | :---: | :---: |
| <img width="219" height="179" alt="image" src="https://github.com/user-attachments/assets/7aa5ccaa-b1bd-4530-968d-65bc9f26280e" />
 | **Monocot** | 99.49% |
| <img width="163" height="128" alt="image" src="https://github.com/user-attachments/assets/a0245931-84ed-4ed3-8eee-08443312c18f" />
 | **Dicot** | 99.54% |

## 🛠️ Tech Stack

* **Language:** Python 3.9
* **Libraries:** TensorFlow, Keras, NumPy, Pandas, Matplotlib, Scikit-learn.
* **Tools:** Jupyter Notebook / Google Colab.

## 🚀 How to Run

1.  Clone this repository.
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Download the dataset (Link provided below) and place it in the `dataset/` folder.
4.  Run the training notebook:
    ```bash
    jupyter notebook Train_Model.ipynb
    ```

## 📂 Dataset

Due to size limitations, the dataset is not included in this repo. You can download it here:
* [https://drive.google.com/drive/folders/1fo94knQusj_PjChlk_VUDMdmOs9m7ph4?usp=sharing]

---
**Author:** Farhan Putra 
**Degree:** Bachelor of Information Systems, Gunadarma University.
