# Credit Card Customer Segmentation Using Machine Learning

## Project Overview
This project focuses on segmenting credit card customers based on their spending behaviour and transaction patterns.

K-Means Clustering is used to divide customers into four different groups. These groups help businesses understand customer behaviour and create personalized marketing strategies.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Dataset
**Dataset Name:** Credit Card Customer Data

The project uses the following customer features:

- BALANCE
- PURCHASES
- CASH_ADVANCE
- CASH_ADVANCE_FREQUENCY
- PURCHASES_FREQUENCY
- CASH_ADVANCE_TRX
- CREDIT_LIMIT
- PAYMENTS
- TENURE

## Machine Learning Algorithm
**K-Means Clustering**

K-Means is an unsupervised Machine Learning algorithm that groups customers with similar characteristics into clusters.

## Project Workflow

1. Import the required Python libraries.
2. Load the credit card customer dataset.
3. Select important customer features.
4. Handle missing values.
5. Apply Standard Scaling to the selected features.
6. Use the Elbow Method to understand the optimal number of clusters.
7. Apply K-Means Clustering with four clusters.
8. Analyze the average characteristics of each cluster.
9. Create personalized marketing strategies for each customer group.

## Customer Segmentation

### Cluster 0: High Spenders / Premium
- High balance and high credit limit.
- High overall purchases.
- Strategy: Offer premium credit cards and lifestyle benefits.

### Cluster 1: Cash Advance Users
- High cash advance amounts and transactions.
- Mainly use credit cards for cash advances.
- Strategy: Offer personal loans or debt consolidation options.

### Cluster 2: Inactive / Minimalists
- Low balance and low purchase activity.
- Strategy: Run re-engagement campaigns and provide small credit offers.

### Cluster 3: Active Transactors
- Low balances but high purchase frequency.
- Regularly use credit cards for transactions.
- Strategy: Offer cashback and reward credit cards.

## Conclusion
This project demonstrates how K-Means Clustering can help businesses understand credit card customer behaviour.

By dividing customers into four groups, businesses can develop better marketing campaigns, personalized offers, and customer engagement strategies.

## Author
**Drashti Peshivadiya**

MBA (FinTech)
