# Case 2: Silent Groups in Mall

## Problem Statement
A mall has loyalty card data but no predefined customer categories.

After analysis, the marketing team started sending different offers to different sets of customers — even though no categories existed earlier.

 **Challenge:**  
How can we group customers without predefined labels?

---

## Project Files

| File | Description |
|------|------------|
|  [Dataset](./mall_loyalty_synthetic_dataset.csv) | Customer data |
|  [Notebook](./Silent_Groups_in_Mall.ipynb) | Full ML code |
|  [Report](./Report_Silent_Groups.pdf) | Project explanation |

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

Dataset: [Download CSV](./mall_loyalty_synthetic_dataset.csv)  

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

## Business Insights

| Cluster 0 – Regular | Cluster 1 – Budget | Cluster 2 – High Income Low Engagement | Cluster 3 – Premium |
|----------------------|----------------------|------------------------------------------|-----------------------|
| Moderate income & spending | Lower income | High income | High spending |
| Frequent visits | Controlled spending | Low visits | Frequent visits |
| **Strategy:** | **Strategy:** | **Strategy:** | **Strategy:** |
| Loyalty rewards | Discounts | Personalized offers | VIP programs |
| Membership benefits | Cashback | Engagement campaigns | Exclusive deals |

Jupyter Notebook: [View Notebook](./Silent_Groups_in_Mall.ipynb)  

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


Report (PDF): [View Report](./Report_Silent_Groups.pdf)

---

## License

MIT License  

Copyright (c) 2026 Disha Girase  

Permission is hereby granted, free of charge, to any person obtaining a copy of this project to use, modify, and distribute it for educational purposes.

---
