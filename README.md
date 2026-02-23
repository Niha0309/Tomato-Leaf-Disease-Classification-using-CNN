# Tomato Leaf Disease Classification using CNN

## 📌 Overview

This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to classify tomato leaf diseases from images. The model is trained on the **PlantVillage dataset (Kaggle)** and can identify multiple categories of tomato leaf diseases.

## 📂 Dataset

* Source: [PlantVillage Dataset – Kaggle](https://www.kaggle.com/datasets/arjuntejaswi/plant-village/)
* The dataset is filtered to include only **Tomato leaf disease classes**.
* Images are loaded using TensorFlow’s `image_dataset_from_directory` API.

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy & Pandas
* Matplotlib
* OpenDatasets (for Kaggle download)

## ⚙️ Model Details

* Image Size: 256x256
* Batch Size: 64
* Epochs: 50
* CNN-based deep learning architecture
* Trained using categorical image data

## 🚀 How to Run

1. Install dependencies:

   ```bash
   pip install tensorflow opendatasets matplotlib pandas numpy
   ```
2. Run the notebook:

   ```bash
   jupyter notebook Tomato_Leaf_Disease_Classification_using_CNN_.ipynb
   ```
3. The dataset will be automatically downloaded from Kaggle (Kaggle API credentials required).

## 📊 Output

* Trained CNN model for tomato leaf disease classification
* Accuracy and loss visualization plots
* Saved model for future predictions

## 🎯 Goal

To assist in **early detection of tomato plant diseases** using deep learning, helping improve crop management and agricultural productivity.
