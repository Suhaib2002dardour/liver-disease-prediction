# 🏥 Cirrhosis Patient Outcomes Prediction

## 📌 Project Overview

A Machine Learning multiclass classification project developed during AI training to predict patient outcomes associated with liver cirrhosis using clinical and demographic data.

## 🎯 Project Objectives

- Perform exploratory data analysis (EDA).
- Apply data preprocessing techniques.
- Compare different classification models.
- Evaluate model performance using multiclass log loss.
- Generate predictions for the Kaggle competition.

## 📊 Dataset

- Training samples: 7,905
- Testing samples: 5,271
- Target classes: C, CL, D

Source: [Kaggle Playground Series S3E26](https://www.kaggle.com/competitions/playground-series-s3e26)

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Kaggle

## 🧠 Machine Learning Techniques

- Logistic Regression
- Random Forest
- Gradient Boosting
- Feature Transformation
- Class Weighting
- Regularization
- Probability Calibration
- Stratified 5-Fold Cross-Validation

## 📈 Model Performance

| Metric | Result |
|---|---:|
| Best Model | Gradient Boosting |
| Accuracy (Out-of-Fold) | 83% |
| Baseline Log Loss | 0.52595 |
| Final CV Log Loss | 0.45025 |
| Standard Deviation | 0.00673 |
| Public Kaggle Score | 0.42467 |
| Private Kaggle Score | 0.43230 |
| Improvement over Baseline | 14.39% |

## 🏆 Kaggle Results

![Kaggle Results](kaggle_score.png)

## 📂 Project Files

- `cirrhosis.ipynb` — Complete implementation.
- `cirrhosis_submission.csv` — Prediction probabilities.
- `kaggle_score.png` — Kaggle submission results.

## ⚠️ Limitations

The minority class CL achieved approximately 13% recall. Further improvements are needed to address class imbalance.

This project is intended for educational purposes and is not suitable for clinical decision-making.

## 👨‍💻 Author

**Suhaib Dardour**

Computer Science Graduate

Jordan University of Science and Technology (JUST)

Artificial Intelligence & Machine Learning

[GitHub Profile](https://github.com/Suhaib2002dardour)

