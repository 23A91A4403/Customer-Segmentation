# Customer Segmentation using K-Means Clustering

## Overview
This project performs customer segmentation using the K-Means clustering algorithm. The goal is to group customers based on their age, annual income, and spending behavior. These customer segments can help businesses understand different types of customers and design better marketing strategies.

---

## Objective
- Segment customers using K-Means clustering
- Identify meaningful customer groups
- Visualize customer segments using PCA
- Extract business insights from the clusters

---

## Dataset
The dataset contains customer demographic and spending information, including:
- **CustomerID**
- **Genre**
- **Age**
- **Annual Income (k$)**
- **Spending Score (1-100)**

--- 

## Approach
- Loaded and explored the dataset
- Selected relevant numerical features
- Scaled the data using StandardScaler
- Used the Elbow Method to find the optimal number of clusters
- Applied K-Means clustering with 5 clusters
- Visualized clusters using PCA
- Analyzed and interpreted each customer segment

---

## Customer Segments
- **Cluster 0:** Cautious Seniors  
- **Cluster 1:** Young Big Spenders  
- **Cluster 2:** Budget Enthusiasts  
- **Cluster 3:** Average Young Shoppers  
- **Cluster 4:** Rich but Frugal  

---

## Business Insights
- High-income, high-spending customers are ideal for premium offers
- Young high spenders respond well to trend-based marketing
- High-income but low-spending customers may need personalized promotions

---

## Conclusion
This project demonstrates how K-Means clustering can be used to segment customers effectively. The insights obtained can support better decision-making in marketing and customer relationship management.
