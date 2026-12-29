# Project Title: Clustering Analysis & Pattern Discovery

## Project Overview
This project performs an end-to-end **Unsupervised Machine Learning (Clustering)** analysis to uncover hidden patterns, group similar observations, and derive actionable insights from the processed dataset. The workflow covers data loading, exploratory analysis, feature preprocessing, model training and hyperparameter tuning (determining the optimal number of clusters), evaluation using internal validation metrics, and comprehensive visualization of the resulting clusters.

The repository is structured to ensure full reproducibility, separating raw/processed data from generated tables, statistical summaries, and visual plots.

---

## Objectives
* **Data Exploration & Preparation:** Load and inspect the preprocessed dataset, verify data types, handle any remaining anomalies, and scale features appropriately for distance-based clustering algorithms.
* **Optimal Cluster Selection:** Apply statistical heuristics (e.g., Elbow Method, Silhouette Analysis) to objectively determine the best number of clusters ($k$).
* **Pattern Discovery & Segmentation:** Apply clustering algorithms to segment the data into distinct, meaningful groups.
* **Evaluation & Profiling:** Evaluate cluster quality and compactness, and generate statistical profiles for each cluster to interpret their real-world characteristics.
* **Reproducible Reporting:** Automatically export all summary tables and high-resolution visualizations into structured output directories.

---

## Repository Structure

```text
├── Data/
│   └── Processed/              # Cleaned and preprocessed input dataset(s) used by the notebook, but Meta data and scrapped HTML pages are not pushed here but they are in the google drive folder
│
├── Outputs/
│   ├── Tables/                 # Exported CSV/Excel summary tables, cluster profiles, and metrics
│   └── Clustering_Plots/       # Saved visualizations (Elbow curve, Silhouette plots, 2D/3D cluster scatters, etc.)
│   └── EDA_Plots               # # Exploratory data analysis charts (price distribution, price changes, stock turnover, and depletion by category)
│
├── Notebooks/                  # Main Jupyter Notebooks containing the complete analysis pipeline
└── README.md                   # Project documentation
└── Docs/                       # Some Documents about the project 
```

---

## Methodology & Pipeline

The analysis inside the Jupyter Notebooks follows a systematic workflow:

1. **Environment Setup & Path Configuration**
* Imports essential data science, visualization, and machine learning libraries.
* Configures dynamic directory paths pointing to `Data/Processed` for input reading and `Outputs/Tables` & `Outputs/Clustering_Plots` for automated saving of artifacts (creating directories if they do not exist).


2. **Data Loading & Inspection**
* Loads the processed dataset from `Data/Processed/`.
* Inspects dataset dimensions, feature distributions, missing values, and descriptive statistics.


3. **Feature Preprocessing & Scaling**
* Selects relevant numerical/encoded features for clustering.
* Applies feature scaling (e.g., `StandardScaler` / `MinMaxScaler`) to ensure all features contribute equally to distance calculations.


4. **Determining the Optimal Number of Clusters ($k$)**
* Evaluates a range of cluster counts using:
* **Inertia / Within-Cluster Sum of Squares (Elbow Method)**
* **Silhouette Score Analysis**


5. **Model Training & Clustering**
* Fits the chosen clustering model(s) (e.g., K-Means, Hierarchical Clustering, DBSCAN) using the optimal parameters.
* Assigns cluster labels back to the original dataset for interpretation.


6. **Dimensionality Reduction & Visualization**
* Projects high-dimensional data into 2D/3D space (e.g., using PCA / t-SNE) for clear visual inspection of cluster separation.
* Saves all generated figures directly to `Outputs/Clustering_Plots/`.


7. **Cluster Profiling & Export**
* Computes mean, median, and count summaries per cluster to describe what differentiates each group.
* Exports the final clustered dataset and summary tables to `Outputs/Tables/`.

---

## Prerequisites & Installation

To run this project locally, make sure you have **Python 3.8+** installed along with the required libraries.

1. **Clone the repository:**
```bash
git clone <repository-url>
cd <repository-folder>

```


2. **Create a virtual environment (optional but recommended):**
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

```


3. **Install dependencies:**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

```

---

## Author & Contact

* **Author:** [Your Name]
* **Project Context:** [Course Name / Research Project / Portfolio]
* **Contact:** [Your Email / GitHub / LinkedIn]

```

**ملاحظة سريعة:** فقط استبدلي `[your_notebook_name].ipynb` باسم ملف الدفتر الفعلي لديكِ، وعدّلي قسم **Author & Contact** في النهاية بمعلوماتك. إذا أردتِ تخصيص قسم معين باسم الخوارزمية المحددة التي استخدمتِها أو عدد الـ Clusters النهائي ونتائجها، أخبريني بالتفاصيل لأدمجها لكِ مباشرة في الملف.

```
