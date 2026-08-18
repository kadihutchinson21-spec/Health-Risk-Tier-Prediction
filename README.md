# Health Risk Tier Prediction Using Artificial Neural Networks

**Machine Learning | Healthcare Analytics | Multiclass Classification**

---

## Project Overview

This project develops and evaluates Artificial Neural Network (ANN) models to classify patients into three health risk tiers using demographic, lifestyle, and clinical indicators.

The project compares multiple ANN configurations with a traditional Logistic Regression baseline to evaluate whether neural networks can improve multiclass classification performance.

It demonstrates an end-to-end machine learning workflow, including data preparation, preprocessing, model development, hyperparameter tuning, regularization, evaluation, and model comparison.

> **Note:** This is an educational machine learning and healthcare analytics project. The predictions are not intended for medical diagnosis or clinical decision-making.

---

## Objective

The primary objective is to develop a machine learning approach for predicting patient health risk tiers and evaluate how different ANN architectures perform compared with Logistic Regression.

### Key Questions

* Can ANN models improve classification accuracy compared with a Logistic Regression baseline?
* How does increasing ANN architecture complexity affect predictive performance?
* Can L2 regularization improve model generalization and reduce overfitting?

---

## Dataset

The dataset contains **600 patient records** classified into **three health risk tiers**.

### Features

* Age
* BMI
* Blood Pressure
* Glucose
* Cholesterol
* Physical Activity
* Sleep Duration
* Stress Level
* Family History

---

## Methodology

The project follows a standard supervised machine learning workflow:

1. Load and inspect the dataset.
2. Prepare predictor variables and target health-risk tiers.
3. Preprocess the data for machine learning.
4. Establish Logistic Regression as a baseline model.
5. Develop and evaluate multiple ANN architectures.
6. Experiment with model complexity and hyperparameters.
7. Apply L2 regularization to improve generalization.
8. Compare models using classification performance metrics and visualizations.

---

## Models Evaluated

### Logistic Regression Baseline

A traditional multiclass Logistic Regression model was used as a benchmark for evaluating the ANN models.

### ANN Configuration 1

A single-hidden-layer neural network was developed as the initial ANN model.

### ANN Configuration 2

A deeper ANN architecture was evaluated to determine whether additional network capacity could improve classification performance.

### ANN with L2 Regularization

L2 regularization was introduced to help control model complexity, reduce overfitting, and improve generalization.

---

## Tools & Technologies

* **Python**
* **TensorFlow / Keras**
* **Scikit-learn**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Jupyter Notebook**

---

## Results

| Model                   |   Accuracy |
| ----------------------- | ---------: |
| Logistic Regression     | **71.67%** |
| ANN Configuration 1     | **77.50%** |
| ANN Configuration 2     | **80.83%** |
| ANN + L2 Regularization | **81.67%** |

### Key Findings

* ANN models outperformed the Logistic Regression baseline.
* Increasing ANN complexity improved classification accuracy from the first to the second ANN configuration.
* L2 regularization produced the strongest result among the evaluated models.
* The final ANN approach achieved an accuracy of **81.67%**.
* This represents a **10 percentage-point improvement** over the Logistic Regression baseline.
* Learning-curve analysis was used to assess training and validation performance and investigate potential overfitting.

---

## Visualizations & Evaluation

The project includes visual analysis and model evaluation using learning curves, confusion matrices, model accuracy comparison, classification metrics, and training and validation performance.

### Model Accuracy Comparison

The models were compared based on classification accuracy. The ANN models outperformed the Logistic Regression baseline, with the ANN + L2 Regularization model achieving the highest accuracy of **81.67%**.

![Model Accuracy Comparison](images/model_accuracy_comparison.png)

### Learning Curve

The learning curve for ANN Configuration 2 compares training and validation accuracy across different training set sizes. Training accuracy remained close to 100%, while validation accuracy increased to approximately 80%. The gap between training and validation performance indicates potential overfitting.

![Learning Curve](images/learning_curve.png)

### ANN Configuration 2 Confusion Matrix

The confusion matrix shows the classification performance of ANN Configuration 2 across the three health-risk tiers. It provides a visual comparison between the actual and predicted classes.

![ANN Configuration 2 Confusion Matrix](images/ann_confusion_matrix.png)

---

## Repository Contents

* `Patient_Health_Risk_Prediction_Using_ANN.ipynb` — complete analysis and model development notebook
* `Health_Risk_Tiers_v2.xlsx` — project dataset
* `requirements.txt` — Python dependencies
* `images/` — project visualization images

---

## Future Improvements

* Evaluate the approach on a larger and more diverse healthcare dataset.
* Explore additional neural network architectures and hyperparameter combinations.
* Investigate class imbalance and evaluate techniques such as SMOTE where appropriate.
* Add cross-validation and additional performance metrics such as precision, recall, and F1-score by class.
* Develop an interactive analytics interface for demonstrating model predictions.

---

## Disclaimer

This project was developed for educational and portfolio purposes. It demonstrates machine learning techniques for health-risk classification and should not be used as a substitute for professional medical assessment, diagnosis, or treatment.

