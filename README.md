# Hospital Stay Prediction

## Project Overview
This project uses machine learning to predict hospital stay categories based on patient details, hospital information and admission-related features.

## Dataset
- 318,438 records
- 15 input features
- 11 hospital stay categories

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- Jupyter Notebook

## Machine Learning Models
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. XGBoost
5. LightGBM

## Best Model: XGBoost
- Accuracy: 42.08%
- Macro F1-score: 25.38%
- Ordinal MAE: 1.0673 categories

## Key Findings
Visitors with Patient, Ward Type and Hospital Code were among the important features.

## Project Limitation
The target contains hospital stay intervals, not exact stay days. The model predicts categories rather than exact days.

## Author
Abhishek Tiwari
