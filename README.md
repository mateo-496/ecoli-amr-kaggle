# INF8245 – Predicting Antimicrobial Resistance from Genomes

Our team's work for the **INF8245 (Fall 2025)** Kaggle competition at Polytechnique Montréal.

The goal is to **predict bacterial resistance to antimicrobial drugs** from genomic data, focusing on *Escherichia coli* and the antibiotic **Cefepime**.

**Result: 3rd of 39**, with a macro F1 of **0.752** on the private test set.

---

## Problem Overview

Antimicrobial resistance (AMR) is a major challenge in modern medicine. Through mutations in their genome, bacteria can acquire resistance mechanisms that make antibiotics ineffective. Being able to predict resistance directly from genomic sequences is an important step toward better diagnostics and treatment strategies.

In this competition, the task is a **binary classification problem**:

- **1** → resistant
- **0** → susceptible

Each sample corresponds to one *E. coli* genome.

---

## Data Representation

Each genome is provided as a DNA sequence (A, C, G, T), millions of bases long. To make this usable for machine learning, the genomes are represented using **k-mers**.

- A **k-mer** is a DNA substring of length *k*
- Here, **k = 31**
- A sliding window of length 31 moves along the genome, one base at a time
- All observed 31-mers form a vocabulary

Each genome is then represented as a **bag-of-k-mers**:

- Rows → individual genomes
- Columns → the **1 million most frequent 31-mers**
- Values → raw counts of each k-mer in the genome

This results in an **ultra-high-dimensional and sparse** feature matrix.

---

## Dataset

- 1,939 *E. coli* genomes for training, each with 1 million features
- Tested against **Cefepime**
- Strong class imbalance: 1,666 susceptible against 273 resistant, more than 6 to 1
- Metadata per sample: organism group, isolation type and source, location, typing platform, testing standard, collection date

The private test set is split into:
- A **random split**, similar to the training distribution
- A **phylogenetic split**, representing a different evolutionary branch and requiring strong generalization

Evaluation metric: **macro F1 score**

---

## Approach

1. **Feature selection.** Keep the 100,000 k-mers with the highest variance, apply a TF–IDF transformation, then reduce to 1,000 components with a truncated SVD.
2. **Metadata.** One-hot encode the categorical fields and standardize the collection date, giving 1,105 features in total.
3. **Models.** XGBoost, LightGBM, CatBoost, random forest and regularized logistic regression, each tuned with `RandomizedSearchCV` (50 trials, 4-fold stratified cross-validation) and weighted for the class imbalance.
4. **Ensemble.** A weighted average of the predicted probabilities. The weights minimize the log loss on out-of-fold predictions, which kept LightGBM (0.47), CatBoost (0.46) and logistic regression (0.07), and dropped XGBoost and the random forest.

---

## Results

| Submission | Public macro F1 | Private macro F1 | Gap |
|---|:-:|:-:|:-:|
| First model (XGBoost alone) | **0.808** | 0.695 | 0.113 |
| Final ensemble | 0.776 | **0.752** | 0.025 |

Only the public score was visible during the competition. Our first model led the public leaderboard but we expected it to overfit the phylogenetic split, so we deliberately traded public score for robustness: more regularization, more diverse models, and weights fitted on out-of-fold predictions rather than by hand. The private score rose by 5.7 points and the gap between the two leaderboards fell from 0.113 to 0.025.

---

## Repository Structure

- [**`code/main.ipynb`**](code/main.ipynb)
  Main notebook: preprocessing, modeling, training and evaluation.

- [**`code/data_exploration.ipynb`**](code/data_exploration.ipynb)
  Exploratory data analysis: class imbalance, feature inspection, metadata.

- [**`report.pdf`**](report.pdf)
  Written report describing the methodology, experiments, results and discussion.

---

## Contributors

- [Adrien Saouma](https://github.com/saoumadr) — feature selection
- [Matéo Mangialomini](https://github.com/mateo-496) — metadata, data loading and exploration, running the experiments
- Maxime Tran — meta-model

Models and tuning were chosen together.
