# customer-churn-prediction
Machine learning project to predict customer churn using classification models

This project addresses a supervised **classification** task in which the goal is to predict whether a telecom customer will churn or remain with the company. The target variable is *Churn*, which takes the value 1 for churners and 0 for non‑churners.

From a practical perspective, predicting churn is highly relevant for telecom providers because it allows the company to identify customers who are at high risk of leaving. By detecting such customers in advance, the company can design targeted retention actions, reduce revenue loss, and improve customer satisfaction through proactive interventions.

The dataset is a Telco Customer Churn dataset, where each row represents an individual customer account, including demographic attributes, subscribed services, contract type, billing method, and historical charges. The target variable indicates whether the customer has churned. Features include both numerical variables, such as tenure and billing amounts, and categorical variables describing services and contract characteristics.

## Tools used
- Python
- pandas
- scikit-learn
- matplotlib
- Jupyter Notebook

## Workflow
1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Feature engineering
4. Model training
5. Model evaluation

## Models used
- Logistic Regression
- Support Vector Machine (SVM)

## Evaluation metrics
The models were evaluated using recall, ROC AUC, and confusion matrix analysis. Threshold selection was also explored to improve recall.

## Project files
- `churn_prediction.ipynb`: full notebook with analysis and modeling
- `requirements.txt`: Python libraries used

- ## Business relevance
This project shows how machine learning can support customer retention by identifying customers who are more likely to churn.
