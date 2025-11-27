# Customer-Segmentation-ML-Marketing-Analytics
Customer segmentation using K-Means, PCA, and clustering visualization for marketing personalization and offer optimization. Includes business insights, persona mapping, and personalized offer recommendation system.
Customer Segmentation Using Machine Learning (Marketing Analytics | Unsupervised Learning)

This project demonstrates real-world customer segmentation similar to how American Express, banks, e-commerce and fintech companies classify customers to:

Target personalized offers
Predict spending patterns
Improve engagement and retention
Optimize marketing strategy

Using K-Means Clustering, PCA visualization, and business-driven profiling, the customers are divided into actionable personas with marketing recommendations.

**Project Workflow**
Step	Process	Techniques Used
1	Data Loading & Cleaning	Pandas, Missing Handling
2	Feature Scaling	StandardScaler
3	Dimensionality Reduction	PCA (2 Components)
4	Clustering	K-Means, DBSCAN (experimental)
5	Cluster Validation	Elbow Method, Silhouette Score
6	Visualization	PCA + 2D Charts
7	Business Mapping	Personas + Offer Logic
8	Deployment Logic	Predict Segment for New Customer

**📂 Dataset**
Dataset used: Wholesale Customers Dataset
Source: Kaggle (Mirror Download)
Rows: 440 customers
Features: 6 continuous spending attributes

**Clustering Results (Final Clusters = 4)**
Cluster	Persona Name	Characteristics	% of Customers
0	🛒 Bulk Grocery Buyers	High spend on Grocery, Milk, Detergents	~25%
1	🍽 Hospitality / Restaurant Buyers	High Fresh, Frozen, Delicassen	~22%
2	🧴 Detergent & Paper Dominant*	Strong category bias, commercial use	~31%
3	🧊 Low-Volume Household Buyers	Low across all features	~22%

**Personalized Offer Strategy**
Persona	Offer Recommendations
Bulk Grocery Buyers	Grocery bundle discounts, subscription delivery
Hospitality Buyers	Bulk frozen supply plans, loyalty discounts
Detergent & Paper Dominant	B2B corporate contract pricing
Low-Volume Households	Starter packs, onboarding coupons, trial offers

**Technical Highlights**
K-Means Clustering
PCA dimensionality reduction
Silhouette Score & Elbow Plot
DBSCAN clustering experiment
Persona & Strategy Mapping
New Customer Prediction Function

**Model Prediction Example:**
predict_new_customer({
    'Fresh': 12000,
    'Milk': 5000,
    'Grocery': 8000,
    'Frozen': 2000,
    'Detergents_Paper': 3000,
    'Delicassen': 1500
})
**OUTPUT:**
{
  "Assigned Cluster": 0,
  "Customer Persona": "Bulk Grocery Buyer",
  "Recommended Offer Strategy": "Grocery subscription + volume-based savings"
}

