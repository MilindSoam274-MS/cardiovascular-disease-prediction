# Cardiovascular Disease Patient Clustering

## Project Overview

This project applies unsupervised machine learning techniques to a clinical dataset to identify distinct patient groups based on their medical attributes. Instead of predicting a known outcome, the goal is to discover hidden patterns and natural clusters within the data. These insights can help practitioners understand different patient profiles related to cardiovascular health without prior labels.

## Dataset

The analysis is based on the "Heart Disease UCI" dataset, a widely used benchmark for this type of problem. The dataset contains 14 attributes from patients.

**Source:** [UCI Machine Learning Repository: Heart Disease Data Set](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)

**Key Features:**
* `age`: The person’s age in years
* `sex`: (1 = male, 0 = female)
* `cp`: Chest pain type (0-3)
* `trestbps`: Resting blood pressure (mm Hg)
* `chol`: Cholesterol measurement (mg/dl)
* `fbs`: Fasting blood sugar > 120 mg/dl (1 = true; 0 = false)
* `restecg`: Resting electrocardiographic results (0-2)
* `thalach`: Maximum heart rate achieved
* `exang`: Exercise induced angina (1 = yes; 0 = no)
* `oldpeak`: ST depression induced by exercise relative to rest
* `slope`: The slope of the peak exercise ST segment (0-2)
* `ca`: The number of major vessels (0–3)
* `thal`: A blood disorder called thalassemia (1-3)
* `target`: Heart disease (0 = yes; 1 = no) - *Note: This is used for interpreting clusters, not for training.*

## Project Workflow

1.  **Exploratory Data Analysis (EDA):**
    * Performed a thorough analysis of the dataset to understand the distributions of different features.
    * Used visualizations like histograms and heatmaps to uncover insights.

2.  **Data Preprocessing:**
    * Handled any missing or inconsistent data.
    * Scaled numerical features to ensure they are on a comparable range, which is crucial for clustering algorithms.

3.  **Unsupervised Model Building:**
    * Implemented clustering algorithms (like K-Means) to group patients into distinct clusters based on their features.
    * May also include dimensionality reduction techniques like PCA to visualize the clusters.

4.  **Cluster Interpretation & Evaluation:**
    * Analyzed the characteristics of each cluster to understand what defines them (e.g., "high-risk," "low-risk").
    * Used metrics like the Silhouette Score to evaluate the quality and distinctness of the formed clusters.

## Tools and Libraries

* **Python**
* **Pandas** for data manipulation.
* **NumPy** for numerical operations.
* **Matplotlib & Seaborn** for data visualization.
* **Scikit-learn** for clustering algorithms (KMeans), PCA, and evaluation.
* **Jupyter Notebook** for interactive development.