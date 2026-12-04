# Heart Disease Severity Prediction and Analysis

## Overview

This project is a collaborative machine learning project developed by a team of two to explore heart disease severity prediction and analyze patient data using different machine learning techniques.

The project applies supervised learning models to classify heart disease severity and uses unsupervised learning to explore patterns within the dataset. Multiple models are evaluated and compared to understand their performance.

## Project Objectives

- Explore and preprocess a heart disease dataset.
- Predict heart disease severity using supervised machine learning algorithms.
- Compare the performance of different classification models.
- Apply clustering to identify patterns in the dataset.
- Evaluate model performance using appropriate metrics and visualizations.

## Machine Learning Models

### Supervised Learning

Three classification models were implemented:

- **K-Nearest Neighbors (KNN):** Classifies instances based on the nearest data points.
- **Decision Tree:** Uses decision-based rules to classify heart disease severity.
- **Neural Network:** Uses a multi-layer neural network for multi-class classification.

### Unsupervised Learning

- **K-Means Clustering:** Groups data points into five clusters to explore patterns in the dataset.

## Methodology

The project follows these main steps:

1. **Data Loading:** Load the heart disease dataset using Pandas.
2. **Data Preprocessing:** Handle missing values, encode categorical features, and standardize numerical data.
3. **Feature Selection:** Explore feature correlations to identify relevant attributes.
4. **Data Splitting:** Divide the dataset into training and testing sets using an 80:20 ratio.
5. **Model Training:** Train KNN, Decision Tree, and Neural Network classifiers.
6. **Clustering:** Apply K-Means clustering to explore the dataset without using class labels.
7. **Evaluation:** Compare classification models and examine clustering performance.

## Evaluation Metrics

The supervised models are evaluated using:

- Accuracy
- Weighted Precision
- Weighted Recall
- Confusion Matrices
- Multi-class ROC Curves and Macro AUC

K-Means clustering is evaluated using the **Silhouette Score**.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Repository Structure

```text
Heart-Disease-Prediction/
│
├── HeartDisease_prediction.ipynb
│
│
├── data/
│   └── heart_disease.csv
│
│── images/
│    └── dataset_preview.png
│
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open `Heart_Disease_Prediction.ipynb` using Jupyter Notebook or Google Colab.
3. Ensure the dataset is available in the `data/` directory.
4. Update the dataset loading path if necessary.
5. Run the notebook cells sequentially.

## Project Type

**Collaborative Academic Project — Team of 2**

## Disclaimer

This project is developed for academic and educational purposes. Its predictions are experimental and are not intended for clinical diagnosis or medical decision-making.
