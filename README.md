# Spotify Artist Collaboration Network Analysis

## Project Overview

This project explores the structure, influence, and collaboration patterns
within Spotify's artist network using exploratory data analysis, graph theory,
network science, and machine learning.

The original dataset consists of 153,327 artists and 300,386 collaboration
connections. To enable computationally efficient analysis, Breadth-First
Search (BFS) sampling was implemented to extract a connected network of
10,000 artists and 22,744 edges.

The project integrates structural network analysis, artist centrality,
community detection, feature engineering, and predictive modeling to
understand artist relationships and evaluate the effectiveness of machine
learning models in classifying artist collaborations.

## Project Highlights

| Metric | Result |
|---|---:|
| Original Network | 153,327 artists |
| Original Connections | 300,386 |
| Sampled Artists | 10,000 |
| Sampled Connections | 22,744 |
| Detected Communities | 26 |
| Artist Pairs for Classification | 45,488 |
| Machine Learning Models Evaluated | 3 |
| Best Test Accuracy | 94.77% |
| Best Test F1-Score | 94.76% |

## Project Objectives

- Analyze the structural characteristics of a large-scale artist
  collaboration network.
- Identify influential artists using multiple graph centrality measures.
- Discover artist communities and investigate collaboration patterns.
- Perform exploratory analysis of artist popularity, followers, and genres.
- Engineer network-based and artist-specific features for classification.
- Evaluate and compare machine learning models using cross-validation.
- Translate analytical findings into meaningful insights for the music
  and entertainment industry.

## Technologies and Tools

| Technology | Application |
|---|---|
| Python | Data processing and analytical workflows |
| Pandas | Data manipulation and exploratory analysis |
| NumPy | Numerical computations and transformations |
| NetworkX | Graph analysis and network feature engineering |
| PySpark | Data processing and machine learning pipelines |
| Matplotlib | Data visualization and statistical exploration |
| Jupyter Notebook | Interactive analysis and documentation |
| Apache Spark ML | Classification and model evaluation |
| GitHub | Version control and project documentation |

## Dataset

The project uses the Spotify Artist Feature Collaboration Network
dataset, published by Julian Freyberg on Kaggle.

Dataset source:
[Spotify Artist Feature Collaboration Network](https://www.kaggle.com/datasets/jfreyberg/spotify-artist-feature-collaboration-network)

| File | Description |
|---|---|
| `nodes.csv` | Artist IDs, names, popularity, followers, genres, and chart information |
| `edges.csv` | Collaboration relationships between artists |
| `network_features.csv` | Engineered network-based features |
| `part3_link_pairs.csv` | Labeled artist pairs for binary classification |

The network feature and artist-pair datasets were generated during
the analysis.

Original dataset credit: Julian Freyberg. Please refer to the original
Kaggle dataset listing for its license and usage conditions.

## Project Methodology

### Part 1: Exploratory Data Analysis and Network Structure

- Performed data inspection and validation.
- Constructed an undirected artist collaboration graph.
- Implemented BFS-based network sampling.
- Evaluated network connectivity, density, diameter, clustering
  coefficient, and shortest paths.
- Analyzed artist popularity, follower counts, and genre distributions.
- Created visualizations to understand network structure and
  artist characteristics.

[View Part 1 Notebook](Spotify_Collaboration_Part_1.ipynb)

### Part 2: Centrality Analysis and Community Detection

Evaluated artist influence and structural importance using five
network centrality measures:

- Degree Centrality
- Betweenness Centrality
- Closeness Centrality
- Eigenvector Centrality
- PageRank

Applied Louvain community detection, identifying 26 distinct
communities within the sampled network.

Compared communities based on artist popularity, followers, genre
composition, and collaboration patterns.

[View Part 2 Notebook](Spotify_Collaboration_Part_2.ipynb)

### Part 3: Feature Engineering and Machine Learning

Constructed a balanced binary classification dataset containing
45,488 artist pairs:

- 22,744 existing collaboration pairs.
- 22,744 sampled non-collaboration pairs.

Engineered four network-based features:

- Common Neighbors
- Jaccard Similarity
- Adamic-Adar Index
- Preferential Attachment

Enriched the modeling dataset with artist-specific attributes,
including popularity, genre indicators, and chart performance.

Implemented and compared three classification models:

- Logistic Regression
- Decision Tree
- Random Forest

Used an 80/20 training and testing split and five-fold cross-validation
on the training data to evaluate model performance.

[View Part 3 Notebook](Spotify_Collaboration_Part_3.ipynb)

## Machine Learning Results

Final test performance using combined network and artist-specific
features:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 81.07% | 86.30% | 74.41% | 79.92% |
| Decision Tree | 94.61% | 95.43% | 93.85% | 94.63% |
| **Random Forest** | **94.77%** | **96.13%** | **93.42%** | **94.76%** |

Random Forest achieved the highest test accuracy and F1-score among
the evaluated models.

The results demonstrate that combining network-based features with
artist-specific attributes improved classification performance
compared with using network features alone.

## Key Analytical Findings

- The sampled network is sparse but highly connected, with an
  average shortest path length of approximately 4.09.
- Different centrality measures identify different dimensions of
  artist influence and network importance.
- Louvain community detection revealed 26 distinct artist
  communities with varying collaboration characteristics.
- Tree-based models outperformed Logistic Regression in the
  evaluated classification experiments.
- Integrating artist-specific attributes improved the predictive
  performance of the evaluated models.

## Potential Business Applications

The analytical methods demonstrated in this project could support:

- Artist discovery and talent identification.
- Music partnership and collaboration recommendations.
- Audience and community segmentation.
- Influencer identification within music and entertainment networks.
- Data-driven marketing and partnership strategies.
- Graph-based recommendation system development.

These applications illustrate how network analytics and machine
learning can support business decision-making across industries
that rely on complex relationships and interconnected data.

## Repository Structure

```text
spotify-artist-collaboration-network-analysis/
├── Spotify_Collaboration_Part_1.ipynb
├── Spotify_Collaboration_Part_2.ipynb
├── Spotify_Collaboration_Part_3.ipynb
├── edges.csv
├── nodes.csv
├── network_features.csv
├── part3_link_pairs.csv
├── README.md
└── .gitignore
```

## Getting Started

1. Clone or download this repository.
2. Create a compatible Python environment.
3. Install the required libraries: Pandas, NumPy, NetworkX,
   Matplotlib, PySpark, and Jupyter Notebook or JupyterLab.
4. Configure a compatible Java runtime for PySpark.
5. Keep the CSV datasets in the same directory as the notebooks.
6. Open the notebooks in Jupyter and execute them in order.

## Limitations and Future Improvements

- BFS sampling may favor highly connected artists.
- Balanced negative sampling may not represent the real-world
  distribution of artist collaborations.
- Network features were derived from an existing graph before
  the model split, which may introduce information leakage.
- Reported model performance represents classification within
  the experimental dataset rather than independently validated
  future collaboration predictions.

Future improvements include training-graph-only feature engineering,
temporal validation, larger-scale network analysis, and the
development of graph-based recommendation systems.

## Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning and Validation
- Statistical Analysis
- Python Programming
- Graph and Network Analytics
- Data Visualization
- Feature Engineering
- Machine Learning
- Cross-Validation
- Model Evaluation
- Analytical Problem-Solving
- Technical Documentation

## Conclusion

This project demonstrates an end-to-end analytical workflow,
combining large-scale data exploration, network science, feature
engineering, and machine learning to extract meaningful insights
from complex artist collaboration relationships.

By integrating technical analysis with potential business
applications, the project highlights the value of data-driven
approaches to understanding interconnected systems and supporting
informed decision-making.

## Author

**Sai Mahesh Janapati**

Interests: Data Analytics, Data Science, Machine Learning,
Business Intelligence, and Data-Driven Decision-Making.

[GitHub Profile](https://github.com/saimaheshjanapati)
