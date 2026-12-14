# Market Basket Analysis with Apriori

**Goal:** find which grocery items are bought together, to inform product placement and cross-selling.

**Steps:** grouped items into baskets by member and date, one-hot encoded them, and mined frequent itemsets and association rules (support, confidence, lift) with mlxtend's Apriori. The original file had structural problems, so a sample dataset in the same format was built to run the analysis. A Gradio app lets you change minimum support and confidence and see the rules update.
