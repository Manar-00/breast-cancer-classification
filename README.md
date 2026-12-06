# 🩺 Breast Cancer Classification

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Classifying breast tumors as **malignant** or **benign** from 30 cell-nucleus measurements. The project compares 5 supervised models and 2 clustering methods.

**Best result: Logistic Regression, 98.8% accuracy, ROC-AUC 0.998**

## Dataset
[Wisconsin Diagnostic Breast Cancer](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic): 569 samples, 30 numeric features (radius, texture, concavity, …) computed from digitized images of fine-needle aspirates. 63% benign / 37% malignant, with no missing values.

## Approach
1. **Preprocessing:** stratified 70/30 train/test split. Features are standardized, with the scaler fitted on the training set only.
2. **Supervised models:** Logistic Regression, Gaussian NB, Bernoulli NB (median-binarized features), Linear SVM, and RBF SVM tuned with 5-fold grid search.
3. **Unsupervised models:** K-Means and Agglomerative clustering (single, complete, average and ward linkage), checked against the true labels.
4. **Evaluation:** accuracy, F1, ROC-AUC, confusion matrices and ROC curves.

## Results
| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| **Logistic Regression** | **0.988** | **0.991** | **0.998** |
| Linear SVM | 0.982 | 0.986 | 0.995 |
| RBF SVM | 0.971 | 0.977 | 0.996 |
| Gaussian NB | 0.947 | 0.959 | 0.990 |
| Bernoulli NB | 0.912 | 0.927 | 0.977 |

<p align="center">
  <img src="images/model_comparison.png" width="48%"/>
  <img src="images/roc_curves.png" width="45%"/>
</p>

**Unsupervised:** K-Means matches the true labels for **90.5%** of samples without seeing any labels. Single and complete linkage score a *higher* silhouette (0.66) but put 567 of 569 samples in one cluster, which shows that **a good silhouette score doesn't guarantee meaningful clusters**.

<p align="center"><img src="images/pca_clusters.png" width="90%"/></p>

The **dendrograms** show why: single and average linkage chain points together and split off only a few outliers at the top. **Ward linkage** produces two clear, balanced groups, matching K-Means.

<p align="center"><img src="images/dendrograms.png" width="90%"/></p>

## Key takeaways
- After scaling, the classes are close to **linearly separable**, so simple linear models win and are easy to interpret.
- Gaussian NB is hurt by **strongly correlated features** (radius, perimeter and area), which break its independence assumption.
- Binarizing continuous measurements for Bernoulli NB **throws away information**.

## How to run
```bash
git clone https://github.com/Manar-00/breast-cancer-classification.git
cd breast-cancer-classification
pip install -r requirements.txt
jupyter notebook breast_cancer_classification.ipynb
```
