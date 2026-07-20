# MSCS 634 Lab 6: Association Rule Mining with Apriori and FP-Growth

## Project Overview

The current project involves analysis of the UCI Online Retail database using the method of association rule mining. The objective is to find items which are often bought together and assess the strength of the relations between them using association measures such as support, confidence, and lift.

The analysis compares two frequent itemset mining algorithms:

- Apriori
- FP-Growth

## Dataset

The project uses the Online Retail database from the UCI Machine Learning Repository. The dataset contains invoice-level information from an online retail company.

To make computation easier, the project uses data from Germany only. Furthermore, cancelled transactions, invalid quantities, and prices, duplicates, and missing product descriptions were removed during preprocessing.

## Project Workflow

The notebook includes the following steps:

1. Loading and inspecting the retail dataset
2. Cleaning invalid and incomplete transaction records
3. Creating invoice-level product baskets
4. Encoding transactions using one-hot representation
5. Visualizing frequent products and product co-occurrence
6. Discovering frequent itemsets with Apriori
7. Discovering frequent itemsets with FP-Growth
8. Generating association rules
9. Evaluating rules using support, confidence, and lift
10. Comparing algorithm runtime and output

## Key Insights

The analysis revealed product combinations that occurred together more frequently than expected. The rule’s confidence was higher than the chosen threshold and lift exceeding 1 was used to identify associations.

These patterns could be useful for:

- Product recommendations
- Cross-selling
- Promotional bundles
- Store or website product placement
- Customer purchasing analysis

The rules show association rather than causation. They identify products purchased together but do not establish why customers purchased them together.

## Algorithm Comparison

Apriori and FP-Growth algorithms were run with the same transaction matrix and min support. The frequent itemsets found by the algorithms were similar.

Apriori algorithm scans the database to find frequent itemsets while FP-Growth constructs a frequent pattern tree to mine the frequent itemsets. The time taken for each algorithm is provided in the notebook.

## Challenges

The primary challenges were:

- Processing a large transactional dataset
- Removing cancelled and invalid transactions
- Standardizing product descriptions
- Selecting an appropriate support threshold
- Managing a sparse transaction matrix
- Interpreting confidence together with lift

These challenges were addressed through data cleaning, country-level filtering, Boolean transaction encoding, and combined evaluation of association metrics.

## Repository Contents

- `MSCS_634_Lab_6.ipynb` – Complete Jupyter Notebook
- `README.md` – Project description and findings
- `apriori_frequent_itemsets.csv` – Apriori results
- `fpgrowth_frequent_itemsets.csv` – FP-Growth results
- `association_rules.csv` – Generated association rules
- `algorithm_runtime_comparison.csv` – Runtime results

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- MLxtend