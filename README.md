E-Commerce Product Segmentation Using Hierarchical Clustering

Project Overview

This project focuses on segmenting e-commerce products using Unsupervised Machine Learning. Hierarchical Agglomerative Clustering is applied to identify groups of products based on their customer ratings and return rates.

The project uses a synthetically generated dataset containing 200 records and 5 numerical features. The main objective is to discover similarities between products and identify meaningful product groups that can help understand product performance and customer satisfaction.

Project Objectives

- Analyze e-commerce product data.
- Identify similarities between products.
- Apply Hierarchical Agglomerative Clustering.
- Understand different product behaviour patterns.
- Visualize clusters using dendrograms and PCA.
- Explore different linkage methods.
- Identify suitable cluster groups.

Dataset Information

The dataset contains 200 records and 5 columns:

| Feature | Description |
|---|---|
| Product_Price | Price of the product |
| Monthly_Sales | Number of monthly sales |
| Customer_Rating | Customer rating out of 5 |
| Return_Rate | Percentage of returned products |
| Customer_Reviews | Number of customer reviews |

**Features used for clustering:**
- Customer_Rating
- Return_Rate

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

Algorithm Used

**Hierarchical Agglomerative Clustering**

This project uses a bottom-up clustering approach in which individual data points are gradually merged into larger clusters based on similarity.

**Ward Linkage:** Used to minimize the increase in within-cluster variance during merging.

 Project Workflow

1. Import required libraries.
2. Generate the E-commerce Product Dataset.
3. Explore and analyze the dataset.
4. Select Customer_Rating and Return_Rate for clustering.
5. Standardize the selected features using StandardScaler.
6. Generate a dendrogram using Ward linkage.
7. Compare Single, Complete, Average, and Ward linkage methods.
8. Apply Agglomerative Clustering.
9. Visualize clusters using PCA.
10. Analyze the resulting product groups.

 Visualizations

- Product data scatter plot.
- Hierarchical clustering dendrogram.
- Comparison of linkage methods.
- PCA-based cluster visualization.

 Clustering Details

| Component | Value |
|---|---|
| Dataset size | 200 records |
| Total features | 5 |
| Clustering features | 2 |
| Algorithm | Agglomerative Clustering |
| Linkage method | Ward |
| Number of clusters | 4 |

 Applications

- Product performance analysis.
- Customer satisfaction analysis.
- Product return pattern analysis.
- E-commerce business insights.
- Product segmentation and categorization.


 Conclusion

This project demonstrates how Hierarchical Agglomerative Clustering can be used to identify meaningful groups in e-commerce product data. By analyzing customer ratings and return rates, the project explores similarities between products and provides insights into product performance using unsupervised machine learning.
