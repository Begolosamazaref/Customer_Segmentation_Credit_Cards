# Customer Segmentation Using Credit Card Data

A machine learning project that applies unsupervised learning techniques to segment credit card customers based on their financial behavior and transaction patterns.

## Overview

This project analyzes customer spending behavior using clustering techniques to identify distinct customer groups. The workflow includes data preprocessing, missing value handling, feature transformation, dimensionality reduction, clustering, and visualization.

## Features

- Data cleaning and missing value imputation
- Exploratory Data Analysis (EDA)
- Log transformation for skewed distributions
- Customer segmentation using Gaussian Mixture Models (GMM)
- t-SNE visualization for cluster exploration
- Cluster behavior analysis and feature comparison

## Workflow

```
Data Preprocessing
       ↓
Missing Value Handling
       ↓
Feature Transformation (log1p)
       ↓
Dimensionality Reduction (t-SNE)
       ↓
Customer Clustering (GMM)
       ↓
Cluster Visualization & Analysis
```

## Techniques Used

- Gaussian Mixture Models (GMM)
- t-SNE Dimensionality Reduction
- Feature Scaling & Transformation
- Exploratory Data Analysis
- Cluster Visualization

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The project uses the CC GENERAL credit card dataset containing customer transaction and account behavior features such as:

- Balance
- Purchases
- Cash Advance
- Credit Limit
- Payment Frequency
- Installment Purchases

## Results

- Successfully identified multiple customer segments with distinct financial behaviors.
- Visualized customer groups using t-SNE for better cluster interpretation.
- Analyzed cluster characteristics to understand spending and payment patterns.

## Installation

Clone the repository:

```bash
git clone <your-repository-link>
cd <repository-name>
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Run the notebook:

```bash
jupyter notebook
```
