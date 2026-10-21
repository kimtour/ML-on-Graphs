# Machine Learning on Graphs

## Project overview

A collection of Jupyter notebooks for learning graph analysis and machine learning on relational data. The material moves from network properties and visualization to embeddings, supervised learning, graph neural networks, link prediction and model interpretation.

### Purpose and users

Graphs describe entities and their relationships, such as web pages and links or researchers and collaborations. These notebooks help learners and practitioners explore methods that use those relationships instead of treating observations as independent rows. This repository establishes an educational collection, not a commercial application or a deployed prediction service.

### Inputs and outputs

Notebooks load public graph datasets, edge lists and tabular network data, or create illustrative graphs. Examples reference Stanford SNAP datasets and PyTorch Geometric datasets. Outputs include network statistics, plots, communities, embeddings, model predictions and evaluation metrics displayed in notebook cells. Dataset downloads, caches and any saved artifacts belong to the chosen notebook runtime or mounted Drive, not an application database.

### Logic and workflow

Choose a topic → inspect its dataset/setup cells → obtain or generate the graph → calculate properties or engineer features → train/analyze where applicable → inspect plots and metrics. Some examples split data for training/testing or cross-validation. Each notebook is a separate experiment; results and dependencies are not one uniform benchmark.

### Integrations

Examples use NetworkX, NumPy, pandas, Matplotlib, scikit-learn and, where relevant, PyTorch/PyTorch Geometric, node2vec, community detection and interpretation libraries. Several notebooks include Google Colab/Drive setup and external dataset downloads. Existing Colab badges point to `ryandale7/ML-on-Graphs`; preserve that provenance and review the target if you intend to run this account's copy. Inclusion here does not establish original authorship of all notebook material.

### Running, maintenance and boundaries

Open a notebook manually in Jupyter or Colab and review its installation/download cells before execution. Adapt Colab-specific Drive paths for local use. There is no scheduled job, deployed API, shared dependency lock or automated regression suite. Maintain dataset URLs, runtime/library compatibility, random seeds and reproducible train/test choices. Local runs use your machine; hosted notebook/GPU sessions and Drive storage are subject to account limits and possible charges. No fixed operating cost is established.

This collection does not provide production inference, a customer interface or validated business outcomes. Notebook outputs are examples rather than a fresh reproduction of every experiment. Before reusing a model, verify data provenance, licenses, evaluation leakage and reproducibility for that notebook.

## Notebooks

- [1 Introduction to Graphs and Networks](1_Introduction_to_Graphs_and_Networks.ipynb)
- [2 Basic Network Properties](2_Basic_Network_Properties.ipynb)
- [3 Advanced Network Properties](3_Advanced_Network_Properties.ipynb)
- [4 Visualization, Interpretation, and Communication of Results](4_Visualization%2C_Interpretation%2C_and_Communication_of_Results.ipynb)
- [5 Network Formation Models](5_Network_Formation_Models.ipynb)
- [6 Community Detection](6_Community_Detection.ipynb)
- [7 Introduction to Machine Learning on Graphs](7_Introduction_to_Machine_Learning_on_Graphs.ipynb)
- [8 Graph Representations and Embeddings](8_Graph_Representations_and_Embeddings.ipynb)
- [9 Supervised Learning for Graph Data](9_Supervised_Learning_for_Graph_Data.ipynb)
- [10 Introduction to Graph Neural Networks (GNNs)](10_Introduction_to_Graph_Neural_Networks_%28GNNs%29.ipynb)
- [11 Link Prediction and Edge Classification](11_Link_Prediction_and_Edge_Classification.ipynb)
- [12 Unsupervised and Semi Supervised Learning on Graphs](12_Unsupervised_and_Semi_Supervised_Learning_on_Graphs.ipynb)
- [13 Explaining and Interpreting Graph ML Models](13_Explaining_and_Interpreting_Graph_ML_Models.ipynb)
- [14 Graph Level Learning](14_Graph_Level_Learning.ipynb)
- [15 Graph Data Preprocessing and Feature Engineering](15_Graph_Data_Preprocessing_and_Feature_Engineering.ipynb)
- [ML on Graphs](ML_on_Graphs.ipynb)
- [Machine Learning on Graphs](Machine_Learning_on_Graphs.ipynb)
