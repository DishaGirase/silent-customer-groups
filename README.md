# Case 2: Silent Groups in Mall

## Problem Statement
A mall has loyalty card data but no predefined customer categories.

After analysis, the marketing team started sending different offers to different sets of customers — even though no categories existed earlier.

 **Challenge:**  
How can we group customers without predefined labels?

---

##  Learning Approach

###  Unsupervised Learning
- No labeled data is provided  
- Model finds hidden patterns automatically  
- Groups customers based on similarity  

###  Technique: K-Means Clustering
- Divides customers into K groups  
- Similar customers fall into same cluster  
- Used for customer segmentation  

---

##  Dataset Information
- **Total Records:** 300 customers  

### Features:
- Customer ID  
- Age  
- Gender  
- Annual Income  
- Visit Frequency  
- Average Bill Amount  
- Recency (days)  
- Total Spending  

---

##  Data Cleaning
- Negative values in **Total Spending** corrected  
- Used clipping (set to 0)  
- No missing values  

---

##  Exploratory Data Analysis (EDA)
- Data distribution analyzed  
- Customer patterns observed  
- Visualizations using:
  - Matplotlib  
  - Seaborn  

---

##  Feature Selection
- Annual Income  
- Total Spending  

###  Scaling
- Applied **StandardScaler**  
- Ensures fair distance calculation  

---

##  Optimal Clusters (Elbow Method)
- WCSS drops till **k = 4**  
- Curve stabilizes after that  

 **Optimal Clusters = 4**

---

##  Model Training
- Algorithm: K-Means  
- Clusters: 4  
- Each customer assigned to a cluster  

---

##  Cluster Distribution

| Cluster | Customers |
|--------|----------|
| 0 | 58 |
| 1 | 114 |
| 2 | 62 |
| 3 | 66 |

---

##  Model Evaluation
- **Silhouette Score:** ~0.32  
- Indicates reasonable clustering  

---

##  Business Insights

###  Cluster 0 – Regular Customers
- Moderate income & spending  
- Frequent visits  

**Strategy:**  
- Loyalty rewards  
- Membership benefits  

---

###  Cluster 1 – Budget Customers
- Lower income  
- Controlled spending  

**Strategy:**  
- Discounts  
- Cashback  

---

###  Cluster 2 – High Income, Low Engagement
- High income  
- Low visits  

**Strategy:**  
- Personalized offers  
- Engagement campaigns  

---

###  Cluster 3 – Premium Customers
- High spending  
- Frequent visits  

**Strategy:**  
- VIP programs  
- Exclusive deals  

---

##  Key Learning
- No labels → still possible to group data  
- Unsupervised learning finds hidden patterns  
- K-Means is effective for segmentation  

---
---

##  Conclusion
This project demonstrates how unsupervised learning can identify hidden customer groups without predefined labels.

These insights can help businesses improve marketing strategies and customer engagement.

---

