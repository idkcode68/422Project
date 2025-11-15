Machine learning-based retail store sales analysis.

This effort outlines an end-to-end machine learning process of retail store purchase data, forecasting customer purchasing behaviour and customer segmentation to market to specific customer groups. Through supervised and unsupervised learning, the system determines the high-spending customers and clusters them in meaningful segments to support the creation of data-driven business decisions.

Project Overview

Retailers have amassed a lot of transaction data and are thus able to afford to understand how to market as well as optimizing the marketing strategies. The focus of this project is:

1. Knowing whether a customer is a high spender or not.
2. Customer segmentation with the K-Means clustering.
3. Comparison of several machine learning models.
4. Data and cluster structure visualisation.

Dataset Summary

Total Transactions: 12 575  
Features: 11

Numerical: Unit Price, Unit Quantity, Unit Amount Spent.  
Categorical: Payment Method, Location, Category.

Target Variable:  
High Spender (binary) - determined based on the median of Total Spent.

Preprocessing Steps

- Numeric values which were not there were imputed with median.  
- Nominal characteristics were converted to One-Hot Encoding.  
- StandardScaler was used to scale the numerical features.  
- The data were divided into 80% training set and 20% test set.

Machine Learning Models Utilised.

Supervised Models

- K‑Nearest Neighbours (KNN)  
- Decision Tree  
- Logistic Regression  
- Naïve Bayes  
- Neural Network (MLP)

Unsupervised Learning

- K -Means (k = 3, chosen through the Elbow Method)  
- Dimensionality reduction and visualisation by PCA.

Model Performance


| Model            | Accuracy | Precision | Recall | F1-Score | CV Score |
|------------------|----------|-----------|--------|----------|-----------|
| KNN              | 0.903    | 0.89      | 0.91   | 0.90     | 0.903 ± 0.009 |
| Decision Tree    | 0.938    | 0.94      | 0.93   | 0.94     | 0.938 ± 0.017 |
| Logistic Reg.    | 0.899    | 0.90      | 0.89   | 0.90     | 0.899 ± 0.015 |
| Naïve Bayes      | 0.895    | 0.88      | 0.90   | 0.89     | 0.895 ± 0.007 |
| Neural Network   | 0.946    | 0.95      | 0.94   | 0.95     | 0.949 ± 0.011 |


Accuracy, precision, recall, and cross-validation consistency had the best scores with the Neural Network.

Customer Segmentation (K -Means)

The K-Means (k=3) produced three different groups of customers:

- Cluster 0: 3 517 customers  
- Cluster 1: 3 348 customers  
- Cluster 2: 3 195 customers  

These groups are low, medium, and high-spending groups and PCA has validated distinct separation.

Key Insights

My spending behaviour is highly influenced by quantity, price, product category and method of payment.  
- The Neural Networks are quite effective in capturing nonlinear relationships.  
- Decision Trees are interpretable and competitive.  
- The performance of the Naive Bayes is restrained by its independence assumptions.  
- K-Means segmentation offers a powerful tool of customer segmentation.

References

- Pedregosa et al. Scikit-Learn: Python machine learning (2011).  
- Deep Learning. Goodfellow et al. MIT Press (2016).  
- Shmueli et al. Data Mining to Business Analytics (2020).
