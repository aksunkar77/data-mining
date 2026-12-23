# Content coverage audit

Scope is restricted to the 12 supplied lecture PDFs. Lectures 13–15 are not included.

| Lecture | Source topic | Covered in the site |
|---|---|---|
| 1 | Data Mining | Definition, KDD, architecture, predictive/descriptive tasks, applications, data types, target attributes, distributions, data quality, privacy, governance, ethics, scalability and interpretability. |
| 2 | Data Preprocessing | Missingness mechanisms, noise/outliers/duplicates/inconsistency, aggregation, Simpson's paradox, sampling designs and bias, sample size, bootstrap/reservoir/progressive sampling, dimensionality reduction, feature creation, discretization, binarization and scaling. |
| 3 | Data Exploration | Univariate/bivariate/multivariate EDA, plots, variable transformations, normalization, distance/dissimilarity, Euclidean/Manhattan/Minkowski/Hamming/Jaccard/cosine, correlation, confounding and mutual information. |
| 4 | Feature Selection | Filter/wrapper/embedded selection, entropy/information gain, chi-square, PCA and explained variance, kernel functions, SVM kernels, global/contextual/collective outliers and missing-value treatment. |
| 5 | Types of Learning Methods | Supervised/unsupervised/reinforcement/semi-supervised/self-supervised learning, classification types, regression types and metrics, clustering membership and clustering families including DBSCAN. |
| 6 | Core Algorithms | Logistic regression assumptions, sigmoid, odds/log-odds, confusion matrix and metrics, ROC-AUC/PR-AUC, SVM margin/kernels, KNN and distances, decision-tree nodes, split criteria and pruning. |
| 7 | Imbalanced Data, Overfitting and Model Selection | Imbalance, precision/recall/F1/specificity, undersampling/oversampling/SMOTE/SMOTENC, class weights, thresholds, bias-variance, learning/validation curves, regularization, leakage, train/validation/test, cross-validation, nested CV, grid/random search and hyperparameters. |
| 8 | ANOVA | Hypotheses, one-way/two-way/repeated-measures designs, sums of squares, degrees of freedom, F-statistic, p-value, assumptions/diagnostics, effect size, post-hoc/Tukey, Welch, Kruskal-Wallis and Python functions. |
| 9 | Clustering Techniques and K-Means | Clustering families, hard/soft assignments, preprocessing, distance, cohesion/separation, silhouette, internal/external/stability evaluation, K-Means objective, Lloyd iterations, K-Means++, choosing K and limitations. |
| 10 | Ensemble Learning | Bias/variance and diversity, bootstrap/OOB, bagging, Random Forest, feature importance, imbalance, AdaBoost, Gradient Boosting, XGBoost/histogram boosting, tuning, early stopping, voting and stacking. |
| 11 | Data Visualization | Anscombe/Datasaurus, exploratory/explanatory charts, grammar of graphics, visual channels, scales/baselines/color, bar/histogram/KDE/box/violin/ECDF/scatter/hexbin, correlation heatmaps, PCA/cluster/model plots, uncertainty, dashboards and misleading charts. |
| 12 | Time Series, Text Mining and NLP | Time index/frequency/horizon, trend/seasonality/stationarity/ACF, differencing/decomposition, baselines/smoothing/ARIMA/SARIMA, temporal leakage/walk-forward, forecast metrics/intervals, text cleaning/tokenization/stemming/lemmatization, BoW/n-grams/TF-IDF, cosine retrieval, embeddings/transformers and responsible NLP. |

## Official sample question audit

The site preserves the 16 English question wordings from `Sample Questions(1).pdf` across all four variants. The original structure is unchanged:

- Variant 1: preprocessing, Decision Tree, Pandas missing-value imputation, Decision Tree implementation.
- Variant 2: ensemble learning, K-Means, Random Forest implementation, K-Means implementation.
- Variant 3: classification vs regression, ANOVA, Logistic Regression implementation, normalization vs standardization.
- Variant 4: overfitting vs underfitting, dimensionality reduction/PCA, Linear Regression implementation, PCA implementation.

Each variant has two theory and two coding questions; each question is worth five points.

## Scope note

The website is a structured study guide derived from the supplied lecture material, not a slide-for-slide reproduction of the PDFs. It covers the major slide headings and examinable concepts, with added explanations and examples. Always use the original PDFs as the authority for instructor-specific diagrams, wording or emphasis.
