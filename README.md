Breast Cancer Classification ML Project
Overview
This project uses machine learning to classify breast cancer tumors as malignant (M) or benign (B) based on features from digitized images of fine needle aspirates (FNA) of breast masses. The dataset is the Wisconsin Breast Cancer Dataset, commonly used for binary classification tasks.
The goal is to train and evaluate multiple ML models to predict the diagnosis and compare their performance.

Dataset

Source: The data is loaded from data.csv (assumed to be the Wisconsin Breast Cancer Dataset from UCI ML Repository or similar).
Features: 30 features describing cell nuclei characteristics (e.g., radius_mean, texture_mean, perimeter_mean, etc.).
Target: diagnosis column ('M' for malignant, 'B' for benign).
Size: 569 samples (212 malignant, 357 benign).
Preprocessing:
Label encoding: 'M' → 1, 'B' → 0.
Train/Test/Validation split (60%/20%/20%).
Oversampling minority class using RandomOverSampler.
Feature scaling using StandardScaler.

Models Implemented
Several classification models are trained and evaluated:

K-Nearest Neighbors (KNN)
Naive Bayes
Decision Tree
Random Forest
XGBoost
Neural Network (using TensorFlow/Keras: 3-layer MLP with ReLU and sigmoid activations)
Logistic Regression
Support Vector Machine (SVM)

اكتبلي README عشان لهفاعلاBreast_Cancer_Classification_ML_Project.ipynbBreast Cancer Classification ML Project
Overview
This project uses machine learning to classify breast cancer tumors as malignant (M) or benign (B) based on features from digitized images of fine needle aspirates (FNA) of breast masses. The dataset is the Wisconsin Breast Cancer Dataset, commonly used for binary classification tasks.
The goal is to train and evaluate multiple ML models to predict the diagnosis and compare their performance.
Dataset

Source: The data is loaded from data.csv (assumed to be the Wisconsin Breast Cancer Dataset from UCI ML Repository or similar).
Features: 30 features describing cell nuclei characteristics (e.g., radius_mean, texture_mean, perimeter_mean, etc.).
Target: diagnosis column ('M' for malignant, 'B' for benign).
Size: 569 samples (212 malignant, 357 benign).
Preprocessing:
Label encoding: 'M' → 1, 'B' → 0.
Train/Test/Validation split (60%/20%/20%).
Oversampling minority class using RandomOverSampler.
Feature scaling using StandardScaler.


Models Implemented
Several classification models are trained and evaluated:

K-Nearest Neighbors (KNN)
Naive Bayes
Decision Tree
Random Forest
XGBoost
Neural Network (using TensorFlow/Keras: 3-layer MLP with ReLU and sigmoid activations)
Logistic Regression
Support Vector Machine (SVM)

Evaluation

Metrics: Accuracy, Precision, Recall, F1-Score (from classification_report).
Results Summary (based on test set):
KNN: ~97% accuracy
Naive Bayes: ~94% accuracy
Decision Tree: ~94% accuracy
Random Forest: ~99% accuracy
XGBoost: ~99% accuracy
Neural Network: ~98% accuracy (with training/validation accuracy plots)
Logistic Regression: ~98% accuracy
SVM: ~99% accuracy
A bar plot compares the accuracies of all models.
The highest-performing models are Random Forest, XGBoost, and SVM, achieving up to 99% accuracy.


Requirements

Python 3.x
Libraries:
numpy
pandas
matplotlib
scikit-learn (for models, preprocessing, metrics)
imbalanced-learn (for RandomOverSampler)
xgboost
tensorflow (for Neural Network)



