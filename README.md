# 🧠 Brain Tumor Segmentation using Deep Learning

A deep learning-based system to automate brain tumor detection and segmentation using CNN and U-Net architectures. This project leverages image processing and semantic segmentation techniques to assist medical diagnosis from MRI scans.

---

## 📚 Table of Contents

1. [Introduction](#introduction)
2. [Dataset](#dataset)
3. [Problem Statement](#problem-statement)
4. [Approach](#approach)
5. [Model Architecture](#model-architecture)
6. [Training and Evaluation](#training-and-evaluation)
7. [Results](#results)
8. [Future Work](#future-work)
9. [Colab Notebook](#colab-notebook)

---

## 📘 Introduction

### 🎯 Objective:
To build an automated segmentation model that identifies and localizes brain tumors from MRI images using convolutional neural networks and the U-Net segmentation architecture.

### 🔍 Motivation:
Early detection of brain tumors is critical to improving survival rates. Manual segmentation by radiologists is time-consuming and subjective. Automating this process can greatly assist diagnosis and treatment planning.

---

## 📊 Dataset

- **Source**: [Kaggle Brain Tumor Segmentation Dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation)
- **Images**: MRI scans with corresponding segmentation masks
- **Classes**: Background, Tumor region
- **Preprocessing**: Resizing, normalization, augmentation (rotation, flipping)

---

## 📌 Problem Statement

Segment tumor regions accurately from MRI scans, minimizing false positives and false negatives, while maintaining high Dice coefficient and Intersection over Union (IoU) values.

---

## 🧪 Approach

- Preprocess MRI images (resize, normalize)
- Apply data augmentation to avoid overfitting
- Train a U-Net model for semantic segmentation
- Use Binary Cross Entropy and Dice Loss for optimization
- Evaluate model performance on test set using segmentation metrics

---

## 🧠 Model Architecture

- **Encoder**: Convolutional layers with ReLU and MaxPooling
- **Bottleneck**: Deep feature extraction with dropout
- **Decoder**: Transposed convolutions with skip connections from encoder
- **Output**: Sigmoid activation for binary segmentation
- 

> ![Instance Segmentation](<img width="516" height="493" alt="image" src="https://github.com/user-attachments/assets/9de6789e-450e-4a88-bbd7-bd28d062532f" />)
> ![Proposed Model](<img width="625" height="520" alt="image" src="https://github.com/user-attachments/assets/25027520-0f2a-40e0-a6c7-a7b4f5e1e265" />)
> ![Architechture](<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/78315c7d-d80e-46db-9b13-8066f6fa9558" />)



---

## 🏋️ Training and Evaluation

- **Framework**: Python, TensorFlow, Keras
- **Optimizer**: Adam (LR = 0.001)
- **Loss Function**: Binary Crossentropy + Dice Loss
- **Metrics**: Accuracy, Precision, Recall, Dice Score, IoU
- **Epochs**: 25+
- **Batch Size**: 16
>![Unet Training and Validation loss](<img width="486" height="465" alt="image" src="https://github.com/user-attachments/assets/e47bc83d-fabe-4680-9c82-afca90b9bf50" />)
>![Efficent BNet7 Training and Validation loss](<img width="482" height="459" alt="image" src="https://github.com/user-attachments/assets/aeebbde7-5b10-4ef0-98af-2df5c10a54a1" />)
--

## 📈 Results

- **Dice Coefficient**: ~0.87
- **IoU Score**: ~0.81
- **Precision**: 89%
- **Recall**: 84%
- Visual validation confirmed accurate segmentation of tumor boundaries even in noisy regions.
- >![Metric Results](<img width="606" height="140" alt="image" src="https://github.com/user-attachments/assets/60015a8a-38b0-44ad-9907-85d13269cc1f" />)
  >![Semantic Results](<img width="504" height="163" alt="image" src="https://github.com/user-attachments/assets/016228c2-a609-4f1e-b088-02b1a80da564" />)
  >![Instance Results](<img width="610" height="176" alt="image" src="https://github.com/user-attachments/assets/781f6139-d83d-4c1a-acfa-8e31eb197503" />)


## 🚀 Future Work

- Incorporate attention U-Net or 3D CNNs for volumetric data
- Train on BraTS multi-class datasets for glioma classification
- Deploy a real-time tumor detection system with live MRI integration



