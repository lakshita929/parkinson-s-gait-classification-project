Parkinson’s Disease Gait Classification Using Wearable Sensor Data
Overview

This project focuses on classifying Parkinson’s Disease (PD) vs healthy control subjects using gait time-series data collected from wearable foot pressure sensors. By combining signal processing, feature engineering, and machine learning, the project demonstrates how objective gait biomarkers can support data-driven neurological assessment.

Dataset

80 subjects (40 Parkinson’s Disease, 40 Control – balanced dataset)

Wearable force sensors under left and right feet (8 sensors per foot)

Sampling rate: 100 Hz

Additional demographics: age, gender, height, weight, walking speed, TUAG score

Missing demographic values handled using group- and gender-wise mean imputation

Methodology
Signal Preprocessing

Applied 4th-order Butterworth low-pass filtering (≤8 Hz) to remove high-frequency noise

Implemented gait event detection:

Initial Contact (IC)

Final Contact (FC)

Mid-stance peak (M)

Feature Engineering

Extracted 10 clinically relevant gait features, including:

Step count

Mean stride time

Stride time variability

Stride time asymmetry

Mean swing percentage

Swing variability

Step time variability

Step length variability

RMS symmetry between feet

Autocorrelation of foot force across strides

All features were Min-Max scaled for distance-based models.

Machine Learning Models

Implemented a standardized training and evaluation pipeline with:

Models:

K-Nearest Neighbors (KNN)

Support Vector Machine (SVM)

Random Forest

Validation Strategy:

Nested Stratified 10-Fold Cross-Validation

Sequential Forward Selection (SFS) for feature selection (inner CV)

Evaluation Metrics:

Accuracy

Precision

Recall

F1-Score

Results

Best Model: Support Vector Machine (C = 1.0)

Performance:

Accuracy ≈ 0.82

F1-Score ≈ 0.83

Feature selection helped reduce overfitting and improve generalization.

Results confirm that gait variability, asymmetry, and rhythm disruption are strong indicators of Parkinson’s Disease.

Impact

Demonstrates how Parkinson’s Disease alters gait symmetry, regularity, and timing

Enables objective, data-driven differentiation between PD and healthy individuals

Highlights potential for remote monitoring and digital health diagnostics using wearable sensors

Tech Stack

Python

NumPy, Pandas, SciPy

scikit-learn

Signal Processing (Butterworth filtering)

Machine Learning & Feature Selection
