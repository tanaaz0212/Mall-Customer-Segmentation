# Project Summary – Mall Customer Segmentation

## 1. Project Objective

The objective of this project is to segment mall customers into different groups based on their Annual Income and Spending Score using Unsupervised Machine Learning algorithms.

Customer segmentation helps businesses understand customer behaviour and develop effective marketing strategies.

## 2. Dataset Information

The project uses the Mall_Customers.csv dataset.

The dataset contains the following columns:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

During preprocessing, column names were renamed, CustomerID was removed, and Gender was encoded using LabelEncoder.

Annual Income and Spending Score were selected as the main features for clustering.

## 3. Algorithms Implemented

Three clustering algorithms were used:

**K-Means Clustering:** Divides customers into a predefined number of clusters based on similarities.

**Hierarchical Clustering:** Groups similar customers by progressively combining smaller clusters.

**DBSCAN Clustering:** Identifies clusters based on data density and detects noise points.

## 4. Evaluation Metrics

The following evaluation metrics were used:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

These metrics help evaluate cluster quality, separation, and compactness.

## 5. Key Project Activities

- Data loading and cleaning.
- Exploratory Data Analysis (EDA).
- Feature selection and scaling.
- Implementation of K-Means clustering.
- Implementation of Hierarchical clustering.
- Implementation of DBSCAN.
- Comparison of clustering algorithms.
- Customer profiling and business insights.

## 6. Business Insights

Customer segmentation can help identify different customer groups, such as:

- High-income and high-spending customers.
- High-income and low-spending customers.
- Low-income and high-spending customers.
- Low-income and low-spending customers.
- Customers with moderate income and spending behaviour.

These segments can help malls create targeted marketing campaigns, personalized offers, and customer loyalty programs.

## 7. Overall Conclusion

This project demonstrates the use of Unsupervised Machine Learning for Mall Customer Segmentation.

K-Means, Hierarchical Clustering, and DBSCAN were implemented and evaluated using different clustering metrics.

Each algorithm provides a different approach to grouping customers. The project helped develop practical knowledge of data preprocessing, exploratory data analysis, feature scaling, clustering techniques, model evaluation, and business interpretation.

Overall, customer segmentation can help businesses understand customer purchasing behaviour and make better data-driven marketing decisions.
