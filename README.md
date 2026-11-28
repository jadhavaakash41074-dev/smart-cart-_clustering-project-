🛒 SmartCart Customer Segmentation using Clustering
📌 Project Overview

SmartCart Customer Segmentation is an unsupervised Machine Learning project that groups supermarket customers into meaningful segments based on their demographics, income, spending behaviour and shopping channels.

Instead of treating every customer the same way, the project uses clustering to discover distinct customer groups and suggests a targeted business strategy (discount coupons, loyalty programs, digital engagement, premium services) for each group.

🎯 Objectives
Clean and prepare raw customer data for clustering.
Engineer useful features such as age, customer tenure, total spending and number of children.
Detect and remove outliers.
Reduce dimensionality with PCA and visualize customers in 2D and 3D.
Find the optimal number of clusters using the Elbow Method and Silhouette Score.
Compare K-Means and Agglomerative (Hierarchical) Clustering.
Profile each cluster and recommend a business action for it.
📁 Dataset Information
Item	Details
File	smartcart_customers.csv
Rows	2,240 customers
Columns	22
Missing values	24 values in Income
Rows after outlier removal	2,236

Main feature groups

Demographics: Year of birth, education, marital status, number of kids and teens at home
Income: Annual household income
Spending: Amount spent on wines, fruits, meat, fish, sweets and gold products
Purchase channels: Web, catalog and store purchases, deal purchases, website visits per month
Engagement: Recency, campaign response, complaints, customer join date
🛠️ Technologies Used
Technology	Purpose
Python 3.x	Programming language
Pandas	Data manipulation
Matplotlib	Data visualization (including 3D plots)
Seaborn	Statistical visualization
Scikit-learn	Encoding, scaling, PCA, K-Means, Agglomerative Clustering, Silhouette Score
kneed	Automatic elbow (knee) detection
Jupyter Notebook	Analysis and experimentation
🔍 Project Workflow
1. Data Understanding
Loaded the dataset and inspected it with head(), describe() and missing-value checks.
2. Data Preprocessing
Filled the 24 missing Income values with the mean income.
3. Feature Engineering
Age = 2026 − Year of Birth
Customer tenure (days) = days between the customer's join date and the latest join date in the data
Total spending = sum of spending across all six product categories
Total children = kids at home + teens at home
Education grouped into 3 levels: Undergraduate, Graduate, Postgraduate
Living with created from marital status: Partner (Married, Together) or Alone (all other values)
Dropped columns that were no longer needed (ID, birth year, marital status, kid/teen counts, join date and individual product spending columns).
4. Outlier Removal
Used a pair plot to detect unrealistic values (very high income and very high age).
Removed 4 outlier records (age ≥ 90, income ≥ 600,000), leaving 2,236 customers.
5. Correlation Analysis
Plotted a correlation heatmap. Income shows strong positive correlation with catalog purchases (0.69) and store purchases (0.63), and strong negative correlation with website visits per month (−0.65).
6. Encoding and Scaling
One-Hot Encoding for Education and Living_with.
StandardScaler applied to all features (18 features in total).
7. Dimensionality Reduction (PCA)
2 components explain about 34.5% of the variance.
3 components explain about 45% of the variance.
Customers were visualized in 2D and 3D PCA space.
8. Finding the Optimal Number of Clusters
Elbow Method with automatic knee detection (KneeLocator) gave K = 4.
Silhouette Score was computed for K = 2 to 10, and the elbow and silhouette curves were plotted together, which also pointed to K = 4.
9. Clustering
K-Means (K = 4)
Agglomerative Clustering (K = 4, Ward linkage)
Agglomerative Clustering produced visually cleaner, better separated clusters in the 3D PCA space, so its labels were used for the final customer profiles.
10. Cluster Profiling
Computed the mean of every feature per cluster and plotted income against total spending by cluster.
📊 Customer Segments and Business Strategy
Cluster	Segment	Profile	Recommended Strategy
0 🔴	Budget Families	Low to moderate income and spending, more children, living with a partner, poor campaign response, low purchases across all channels	Discount coupons
1 🔵	Affluent Loyal Shoppers	High income and spending, fewer children, slightly older, living with a partner, average campaign response, low website usage but high store, catalog and web purchases	Loyalty programs
2 🟡	Digital Browsers	Low income and spending, more children, living alone, average response, high website visits but low purchases	Digital / online engagement
3 🟢	Premium High-Value Customers	Moderate to high income, high spending, fewer children, slightly older, living alone, best campaign response, high purchases across channels	Premium services (best return on investment)

Average values per cluster (from the cluster summary)

Cluster	Avg. Income	Web Purchases	Catalog Purchases	Store Purchases
0	~39,690	~3.2	~1.0	~4.1
1	~72,815	~5.7	~5.5	~8.7
2	~36,974	~2.7	~0.8	~3.6
3	~70,730	~5.8	~5.0	~8.4
💡 Key Insights
Customers split mainly into high-income, high-spending groups (clusters 1 and 3) and low-income, low-spending groups (clusters 0 and 2).
High-income customers buy heavily through catalog and store, while low-income customers visit the website more often but buy less.
Customers with more children tend to have lower income and lower spending.
Cluster 3 responds best to marketing campaigns, so it is the best target for premium offers.
📂 Project Structure
SmartCart-Customer-Segmentation/
│
├── Smart_cart_clustering.ipynb
├── smartcart_customers.csv
├── requirements.txt
└── README.md
⚙️ Installation and Setup
Clone the repository
bash
git clone https://github.com/your-username/SmartCart-Customer-Segmentation.git
cd SmartCart-Customer-Segmentation
Create and activate a virtual environment
bash
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux
Install dependencies
bash
pip install pandas matplotlib seaborn scikit-learn kneed jupyter
Make sure smartcart_customers.csv is in the same folder as the notebook, then run
bash
jupyter notebook

Open Smart_cart_clustering.ipynb and run all cells.

⚠️ Limitations
Clustering was performed on the first 3 PCA components, which keep about 45% of the total variance, so some information is lost.
Choosing Agglomerative Clustering over K-Means was based mainly on visual separation; adding a numeric comparison (Silhouette or Davies-Bouldin score) would strengthen this choice.
Missing income values were filled with the mean, which can slightly understate income variation.
Clustering is unsupervised, so there is no ground-truth accuracy; the segments are validated through business interpretation.
🚀 Future Scope
Compare Agglomerative, K-Means, DBSCAN and Gaussian Mixture Models using numeric cluster-quality metrics.
Test the stability of clusters with different random seeds and PCA sizes.
Build a Streamlit app that assigns a new customer to a segment.
Combine clusters with campaign response data to build a targeted-marketing prediction model.