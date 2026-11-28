# 🛒 SmartCart Customer Segmentation using Clustering

## 📌 Project Overview

SmartCart Customer Segmentation is an **Unsupervised Machine Learning project** that groups supermarket customers into meaningful segments based on their demographics, income, spending behaviour, and shopping channels.

Instead of treating every customer the same way, this project uses clustering algorithms to identify distinct customer groups and recommends targeted business strategies such as discount coupons, loyalty programs, digital engagement, and premium services.

## 🎯 Project Objectives

- Clean and preprocess raw customer data for clustering.
- Engineer useful features such as age, customer tenure, total spending, and number of children.
- Detect and remove outliers.
- Apply Principal Component Analysis (PCA) for dimensionality reduction.
- Visualize customer segments in 2D and 3D.
- Determine the optimal number of clusters using the Elbow Method and Silhouette Score.
- Compare K-Means and Agglomerative (Hierarchical) Clustering.
- Profile customer segments and recommend suitable business strategies.

## 📁 Dataset Information

The project uses `smartcart_customers.csv`.

| Attribute | Details |
|---|---|
| Total Customers | 2,240 |
| Total Columns | 22 |
| Missing Values | 24 (Income) |
| Customers After Outlier Removal | 2,236 |

### Feature Categories

| Category | Features |
|---|---|
| Demographics | Year of Birth, Education, Marital Status, Kids and Teens at Home |
| Income | Annual Household Income |
| Spending | Wines, Fruits, Meat, Fish, Sweets, and Gold Products |
| Purchase Channels | Web, Catalog, Store Purchases, Deal Purchases |
| Engagement | Recency, Campaign Response, Complaints, Website Visits |
| Customer Information | Customer Join Date |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.x | Programming Language |
| Pandas | Data Manipulation |
| Matplotlib | Data Visualization, including 3D Plots |
| Seaborn | Statistical Visualization |
| Scikit-learn | Preprocessing, PCA, Clustering, and Evaluation |
| Kneed | Automatic Elbow Detection |
| Jupyter Notebook | Data Analysis and Experimentation |

## 🔍 Project Workflow

### 1. Data Understanding
- Loaded the customer dataset.
- Inspected the data using `head()`, `describe()`, and missing-value checks.
- Analyzed feature distributions and data types.

### 2. Data Preprocessing
- Identified 24 missing values in the Income column.
- Filled missing Income values using the mean.

### 3. Feature Engineering

Created meaningful features to improve customer segmentation:

- **Age:** `2026 - Year of Birth`
- **Customer Tenure:** Number of days between the customer's join date and the latest join date in the dataset.
- **Total Spending:** Sum of spending across all six product categories.
- **Total Children:** Kids at home + Teens at home.
- **Education:** Grouped into Undergraduate, Graduate, and Postgraduate.
- **Living_with:** Grouped marital status into Partner (Married, Together) and Alone (all other categories).

Dropped unnecessary columns, including ID, birth year, marital status, individual children counts, join date, and individual product spending columns.

### 4. Outlier Detection and Removal

- Used pair plots to identify unrealistic values.
- Detected unusually high age and income values.
- Removed 4 outlier records using the following conditions:
  - Age ≥ 90
  - Income ≥ 600,000

**Final dataset: 2,236 customers.**

### 5. Correlation Analysis

Created a correlation heatmap to understand relationships between customer features.

Key observations:

- Income has a strong positive correlation with Catalog Purchases (0.69).
- Income has a positive correlation with Store Purchases (0.63).
- Income has a strong negative correlation with Website Visits per Month (-0.65).

### 6. Encoding and Feature Scaling

- Applied One-Hot Encoding to Education and Living_with.
- Used `StandardScaler` to normalize the features.
- Prepared 18 features for clustering.

### 7. Dimensionality Reduction using PCA

Applied Principal Component Analysis (PCA) to reduce dimensionality and visualize customer groups.

| PCA Components | Explained Variance |
|---|---|
| 2 Components | ~34.5% |
| 3 Components | ~45% |

Visualized customer distributions using 2D and 3D PCA plots.

### 8. Finding the Optimal Number of Clusters

Used two evaluation techniques:

- **Elbow Method:** Applied `KneeLocator` for automatic elbow detection.
- **Silhouette Score:** Evaluated cluster quality for K values ranging from 2 to 10.

Both methods indicated **K = 4** as a suitable number of clusters.

### 9. Clustering Algorithms

Implemented and compared:

- **K-Means Clustering:** K = 4
- **Agglomerative Clustering:** K = 4, Ward Linkage

Agglomerative Clustering produced visually cleaner and better-separated groups in the 3D PCA visualization. Therefore, its cluster labels were selected for the final customer profiling.

### 10. Cluster Profiling

- Calculated the average values of customer features for each cluster.
- Analyzed demographic, income, spending, and purchasing behaviour.
- Visualized customer segments using Income vs. Total Spending.
- Developed targeted business recommendations for each segment.

## 📊 Customer Segments and Business Strategies

Identified four meaningful customer segments:

| Cluster | Customer Segment | Customer Profile | Recommended Strategy |
|---|---|---|---|
| 0 🔴 | Budget Families | Low-to-moderate income and spending, more children, low purchases across channels, and poor campaign response. | Discount Coupons |
| 1 🔵 | Affluent Loyal Shoppers | High income and spending, fewer children, strong store and catalog purchases, and average campaign response. | Loyalty Programs |
| 2 🟡 | Digital Browsers | Low income and spending, more children, frequent website visits, but fewer actual purchases. | Digital Engagement |
| 3 🟢 | Premium High-Value Customers | Moderate-to-high income, high spending, fewer children, strong campaign response, and high purchases across channels. | Premium Services |

### Average Customer Metrics by Cluster

| Cluster | Average Income | Web Purchases | Catalog Purchases | Store Purchases |
|---|---:|---:|---:|---:|
| 0 | ~39,690 | ~3.2 | ~1.0 | ~4.1 |
| 1 | ~72,815 | ~5.7 | ~5.5 | ~8.7 |
| 2 | ~36,974 | ~2.7 | ~0.8 | ~3.6 |
| 3 | ~70,730 | ~5.8 | ~5.0 | ~8.4 |

## 💡 Key Business Insights

- Customers are broadly divided into high-income, high-spending groups (Clusters 1 and 3) and low-income, low-spending groups (Clusters 0 and 2).
- High-income customers show stronger purchasing activity through catalog and physical stores.
- Lower-income customers tend to visit websites more frequently but make fewer purchases.
- Customers with more children generally show lower income and spending patterns.
- Cluster 3 demonstrates the strongest campaign response, making it a promising target for premium offers and personalized services.
- Different customer segments require different marketing strategies rather than a single approach for everyone.

## 📂 Project Structure

```text
SmartCart-Customer-Segmentation/
│
├── Smart_cart_clustering.ipynb
├── smartcart_customers.csv
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/SmartCart-Customer-Segmentation.git

cd SmartCart-Customer-Segmentation
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install pandas matplotlib seaborn scikit-learn kneed jupyter
```

Alternatively:

```bash
pip install -r requirements.txt
```

### 5. Run the Jupyter Notebook

Make sure `smartcart_customers.csv` is in the same directory as the notebook.

```bash
jupyter notebook
```

Open `Smart_cart_clustering.ipynb` and run all cells.

## ⚠️ Limitations

- Clustering was performed using the first three PCA components, which explain approximately 45% of the total variance. Therefore, some information is lost during dimensionality reduction.
- The selection of Agglomerative Clustering over K-Means was primarily based on visual separation. Adding numerical evaluation metrics such as Silhouette Score and Davies-Bouldin Index would strengthen the comparison.
- Missing Income values were filled using the mean, which may slightly reduce income variation.
- Since clustering is an unsupervised learning technique, there is no ground-truth accuracy. The resulting segments are evaluated through their interpretability and business relevance.

## 🚀 Future Scope

- Compare K-Means, Agglomerative Clustering, DBSCAN, and Gaussian Mixture Models using numerical cluster evaluation metrics.
- Test cluster stability with different random seeds and PCA component configurations.
- Develop an interactive Streamlit application to assign new customers to appropriate segments.
- Combine customer clusters with campaign response data to develop targeted marketing prediction models.

---

**If you find this project useful, feel free to ⭐ the repository!**
