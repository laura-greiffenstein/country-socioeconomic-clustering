# Country Socioeconomic Segmentation with Clustering

This project applies unsupervised machine learning to segment countries based on socioeconomic, demographic, health, and trade indicators.

The objective is to compare different clustering methods and identify which approach produces the most useful and interpretable segmentation of countries.

## Project Context

Countries differ across multiple dimensions: income, GDP per capita, life expectancy, child mortality, fertility, inflation, imports, exports, and health expenditure.

Instead of predicting a predefined label, this project uses clustering to discover groups of countries with similar profiles. The analysis is designed to support comparative socioeconomic analysis and make country-level patterns easier to interpret.

## Analytical Objective

The main question addressed in this project is:

**Which clustering method provides the most useful segmentation of countries based on socioeconomic indicators?**

The project evaluates both quantitative performance and interpretability. A clustering solution is considered useful when it has reasonable metric performance, balanced cluster sizes, and a clear analytical interpretation.

## Dataset

The project uses the `Country-data` dataset and its data dictionary.

Expected files:

```text
data/raw/Country-data.csv
data/raw/data-dictionary.csv
```

The dataset includes indicators related to:

- Child mortality
- Exports
- Health expenditure
- Imports
- Income
- Inflation
- Life expectancy
- Total fertility
- GDP per capita

## Methodology

The workflow includes:

1. Data loading and quality checks  
2. Exploratory data analysis  
3. Feature scaling using `StandardScaler`  
4. PCA visualization  
5. Clustering model evaluation  
6. Final comparison and segmentation recommendation  

The following clustering methods are compared:

- K-Means
- Agglomerative Clustering
- DBSCAN
- Spectral Clustering

The models are evaluated using:

- Silhouette score
- Davies-Bouldin index
- Cluster size distribution
- PCA visualization
- Interpretability of the resulting groups

## Main Findings

Agglomerative Clustering achieved the highest valid silhouette score, but produced only two broad country groups.

K-Means and Spectral Clustering produced slightly lower silhouette scores but more interpretable multi-group segmentations.

DBSCAN was useful for identifying atypical countries, but it classified many observations as noise, making it less suitable for assigning all countries to socioeconomic groups.

## Final Recommendation

The recommended segmentation is:

**K-Means with `k = 4`**

This configuration provides a practical balance between metric performance, cluster coverage, and interpretability.

## Project Structure

```text
country-socioeconomic-clustering/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   │   ├── Country-data.csv
│   │   └── data-dictionary.csv
│   └── processed/
│
├── notebooks/
│   └── 01_country_socioeconomic_clustering.ipynb
│
├── outputs/
│   ├── clustering_results/
│   │   └── country_cluster_assignments.csv
│   └── model_comparison/
│       └── clustering_model_comparison.csv
│
└── reports/
    └── figures/
        ├── preliminary_pca_country_visualization.png
        ├── model_silhouette_comparison.png
        └── cluster_comparison_pca.png
```

## Outputs

The notebook generates:

- Final country cluster assignments
- Clustering method comparison table
- PCA visualizations
- Silhouette score comparison figure

## Technologies Used

- Python
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone the repository.
2. Place the dataset files in `data/raw/`.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open and run the notebook:

```text
notebooks/01_country_socioeconomic_clustering.ipynb
```

## Limitations

This project is exploratory and uses unsupervised learning. Since there is no predefined target variable, the final solution cannot be evaluated as a traditional prediction problem.

Cluster quality is assessed through a combination of metrics and interpretability. The selected solution should be understood as an analytical segmentation, not as a definitive classification of countries.

## Author

Laura Greiffenstein Moreno  
Economist and Data Analytics Specialist  
Focused on applied analytics, machine learning, operations, and data-driven decision-making.
