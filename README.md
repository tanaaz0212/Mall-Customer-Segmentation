# Mall-Customer-Segmentation

# PR 1 – Mall Customer Segmentation

## Project Overview

Mall Customer Segmentation is an Unsupervised Machine Learning project. The main objective is to divide mall customers into different groups based on their annual income and spending score.

This project helps understand customer purchasing behaviour and identify different customer segments. Businesses can use these insights to improve marketing strategies and customer engagement.

## Project Details

- **Project Name:** PR 1 – Mall Customer Segmentation
- **Domain:** Machine Learning
- **Learning Type:** Unsupervised Learning
- **Platform:** Jupyter Notebook
- **Dataset:** Mall_Customers.csv

## Dataset Description

The project uses the Mall Customers dataset.

The original dataset contains the following columns:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

### Data Preprocessing

The following preprocessing steps were performed:

- Checked the dataset for missing values and duplicate records.
- Renamed columns for easier access.
- Removed CustomerID because it is not useful for clustering.
- Encoded Gender using LabelEncoder.
- Selected Annual Income and Spending Score for customer segmentation.
- Applied feature scaling before clustering.

## Machine Learning Algorithms

Three Unsupervised Machine Learning algorithms were implemented:

### 1. K-Means Clustering

K-Means divides customers into a predefined number of clusters based on similarities in their features.

The Elbow Method and Silhouette Score were used to help determine the appropriate number of clusters.

### 2. Hierarchical Clustering

Agglomerative Hierarchical Clustering groups similar customers by combining smaller clusters into larger clusters.

A dendrogram was used to understand the hierarchical relationships between customers.

### 3. DBSCAN Clustering

DBSCAN identifies clusters based on the density of data points. It can also identify noise points that do not belong to any cluster.

## Evaluation Metrics

The following evaluation metrics were used to compare clustering performance:

- **Silhouette Score:** Measures how well-separated the clusters are. Higher values are better.
- **Davies-Bouldin Index:** Measures similarity between clusters. Lower values are better.
- **Calinski-Harabasz Index:** Measures cluster separation and compactness. Higher values are generally better.

## Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Feature Scaling
6. K-Means Clustering
7. Hierarchical Clustering
8. DBSCAN Clustering
9. Algorithm Comparison
10. Customer Segmentation and Business Insights

## Business Applications

Customer segmentation can help businesses:

- Identify high-income and high-spending customers.
- Create targeted marketing campaigns.
- Provide personalized offers and discounts.
- Improve customer loyalty.
- Understand customer purchasing patterns.
- Develop better business strategies.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Files

| File Name | Description |
|---|---|
| UL_PR1_YourName_GRID.ipynb | Main Jupyter Notebook |
| Mall_Customers.csv | Dataset |
| README.md | Project documentation |
| summary.md | Project summary and conclusion |
| requirements.txt | Required Python libraries |
| UL_PR1_YourName_GRID.html | Exported notebook |

## How to Run the Project

1. Download or clone this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open Jupyter Notebook.
4. Open the project notebook.
5. Run all cells from beginning to end.

## Conclusion

This project demonstrates how Unsupervised Machine Learning
