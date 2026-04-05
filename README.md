# customer-segmentation-mall-customers

Customer segmentation project using K-Means clustering on the Mall Customers dataset.

## Task Objective
Group customers into meaningful segments based on annual income and spending behavior, then propose practical marketing strategies for each segment.

## Dataset
- Source: [Mall Customers Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- Loaded in notebook using `kagglehub`
- Main features used for clustering:
	- `Annual Income (k$)`
	- `Spending Score (1-100)`

## Approach
1. Imported required libraries for data handling, visualization, and clustering.
2. Downloaded and loaded the dataset (`Mall_Customers.csv`).
3. Performed exploratory data analysis (summary statistics, missing-value checks, pair plots).
4. Selected clustering features and normalized data using `StandardScaler`.
5. Determined the optimal number of clusters with:
	 - Elbow method (inertia)
	 - Silhouette score
6. Trained `KMeans` with `k = 5` and assigned cluster labels.
7. Visualized cluster separation with:
	 - PCA (2D projection)
	 - t-SNE (2D projection)
8. Profiled clusters by average income, spending score, and age.
9. Proposed marketing strategies for each customer segment.

## Results and Findings
- The analysis identified **5 customer segments** as the most suitable grouping.
- Clusters showed clear behavioral patterns in income vs. spending.
- Key segment insights and actions:
	- High income, low spending: target with premium offers and loyalty incentives.
	- Average income, average spending: use bundles and cross-sell campaigns.
	- Low income, high spending: maintain engagement with discounts/installment options.
	- High income, high spending: prioritize VIP treatment and early-access campaigns.
	- Low income, low spending: focus on value deals and trust-building content.

## Notebook
Implementation is available in [Task2.ipynb](Task2.ipynb).