# Data Mining & Knowledge Discovery Projects
### Amirkabir University of Technology (Tehran Polytechnic)

This repository contains the implementation of projects for the Data Mining course, supervised by Dr. Fatemeh Shakeri. The projects cover a range of advanced topics including predictive modeling in healthcare, NLP-based topic modeling, and representation learning on graphs.

## Projects Overview

### [Project 01: Predictive Modeling for Cancer Drug Efficacy](./Project01)
This project focuses on predicting the effective dosage of anti-cancer drugs based on laboratory features:

* **Data Preprocessing:** Handling missing values and feature encoding for a large-scale dataset of 240,000 samples.
* **Advanced Modeling:** Implementation of **CatBoost** and other boosting algorithms to determine the IC50 (effective dosage).
* **Pipeline Integrity:** Ensuring the absence of **Data Leakage** and analyzing the impact of different data splitting strategies.

### [Project 02: Topic Modeling and NLP on News Articles](./Project02)
Focuses on extracting meaningful themes and categories from a collection of BBC news articles:

* **Text Preprocessing:** Implementing a complete NLP pipeline including tokenization, cleaning, and text feature extraction.
* **Unsupervised Learning:** Applying non-linear dimensionality reduction and clustering algorithms for topic discovery.
* **Keyword Extraction:** Identifying and visualizing dominant keywords and themes across different news categories.

### [Project 03: Graph Machine Learning](./Project03)
An exploration into representation learning and link prediction using graph-structured data:

* **Exploratory Graph Analysis:** Analyzing the topological properties (nodes, edges, average degree) of the **Zachary’s Karate Club** graph.
* **Node Embeddings:** Implementing the **Node2Vec** algorithm to map graph nodes into high-dimensional vector spaces.
* **Link Prediction:** Predicting future or missing connections using the **Adamic-Adar** index and evaluating performance with Precision-Recall curves.

## Technologies Used
- **Programming Language:** Python
- **Key Libraries:** `CatBoost`, `scikit-learn`, `networkx`, `node2vec`, `pandas`, `matplotlib`, `seaborn`.

## Repository Structure
The repository is organized as follows:
- **Project01/**: Implementation of predictive models for drug efficacy.
- **Project02/**: NLP pipeline and topic modeling for BBC news articles.
- **Project03/**: Graph ML and Node2Vec implementation.
