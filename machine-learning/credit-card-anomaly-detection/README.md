# Credit Card Fraud: Clustering and Anomaly Detection

**Goal:** flag likely fraudulent transactions without using the fraud labels to train, the way many real fraud systems must start.

**Data:** the public Kaggle credit card transactions dataset (`creditcard.csv`, upload it to Colab).

**Steps:** scaled the amount and time features, explored fraud vs. normal distributions, grouped transactions with K-Means and hierarchical clustering, then flagged outliers with Isolation Forest and a Z-score rule on a sample. Compared both with confusion matrices and classification reports, and plotted them in 2D with PCA.

**Findings:** Isolation Forest made few false alarms but caught only a small share of fraud. The Z-score rule caught nearly all fraud but flagged many normal transactions. The project shows the precision and recall trade-off a fraud team has to choose.
