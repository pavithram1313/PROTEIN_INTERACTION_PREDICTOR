# AI-Powered Protein-Protein Interaction (PPI) Predictor

## Project Overview

This project explores the use of machine learning to predict protein-protein interactions (PPIs) using protein sequence-derived features.

The project uses Python, Biopython and Scikit-learn to preprocess protein sequences, extract numerical features, train classification models and evaluate their performance.

**Current status:** Logistic Regression baseline trained and evaluated. Further model comparisons and improvements are in progress.

## Objectives

- Explore and preprocess protein interaction data.
- Normalize protein sequences containing post-translational modification annotations.
- Extract physicochemical and amino acid composition features.
- Train machine-learning classification models.
- Evaluate models using appropriate classification metrics.
- Compare different algorithms for PPI prediction.

## Dataset

**Dataset:** SNOOPPI — Sequence-Normalized Database of On- and Off-Target Protein-Protein Interactions.

**Source:** [ChatterjeeLab/SNOOPPI on Hugging Face](https://huggingface.co/datasets/ChatterjeeLab/SNOOPPI)

The current baseline uses the positive and negative splits.

- Original records: 39,003
- Positive records: 33,625
- Negative records: 5,378
- Records after preprocessing: 38,601

The unknown split was not used.

Dataset citation and usage information should be checked against the original dataset documentation before redistribution.

## Data Preprocessing

The preprocessing workflow includes:

1. Checking missing and empty sequences.
2. Examining sequence lengths.
3. Identifying post-translational modification annotations.
4. Normalizing annotated sequences.
5. Checking duplicate protein pairs.
6. Identifying conflicting labels after normalization.
7. Constructing a sequence-only baseline dataset.

The final baseline dataset contains 38,601 records.

## Feature Extraction

Features extracted for each protein include:

- Protein length
- Amino acid composition
- Molecular weight
- Isoelectric point
- Aromaticity
- Instability index
- GRAVY score
- Selenocysteine indicator

Pair-level features are constructed using the mean and absolute difference between the two proteins' features.

This produces 54 numerical input features.

## Exploratory Data Analysis

Exploratory analysis includes:

- Class distribution
- Protein length distributions
- Molecular weight distributions
- GRAVY score distributions
- Feature correlation analysis

## Machine Learning

### Logistic Regression

The first baseline model uses:

- 80% training data
- 20% testing data
- Stratified train-test splitting
- Median imputation
- Standard scaling
- Balanced class weights

### Initial Evaluation Results

| Metric | Result |
|---|---:|
| Accuracy | 0.6209 |
| Precision | 0.8972 |
| Recall | 0.6325 |
| F1-score | 0.7420 |
| ROC-AUC | 0.6392 |
| PR-AUC | 0.9112 |

These are preliminary results from the current pair-level test split. Further evaluation is required before drawing conclusions about generalization to unseen proteins.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Biopython
- Scikit-learn
- PyTorch (imported for planned development)

## Project Roadmap

- [x] Dataset acquisition
- [x] Data exploration and preprocessing
- [x] Protein feature extraction
- [x] Exploratory data analysis
- [x] Logistic Regression baseline
- [ ] Random Forest model
- [ ] Model comparison
- [ ] Model optimization
- [ ] Prediction interface
- [ ] Final documentation

## Disclaimer

This is an educational computational biology and machine-learning project. Its predictions are computational estimates and should not be treated as experimentally validated biological interactions or medical conclusions.
