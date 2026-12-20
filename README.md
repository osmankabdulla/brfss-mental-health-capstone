# Socioeconomic and Health-Behavior Drivers of Mental Health

Graduate capstone on BRFSS 2024; tuned random forest recorded 0.840 test ROC-AUC and 0.514 PR-AUC in its weekly experiment.

## Integrated graduate research paper

[Read the full integrated capstone report (technical and non-technical sections)](integrated_capstone_report.pdf).

> **Academic and research-use notice:** This is a graduate-level, multi-semester academic research paper prepared for a degree program, not presented as formally certified, peer-reviewed, institutionally endorsed, or independently validated research. It is shared solely for educational and professional portfolio purposes. Do not use it as a basis for funded research, real-world experiments, clinical decisions, or other consequential applications. Independent expert review and validation are required before any research or practical use.

The PDF retains the submitted report's original findings, references, limitations, and AI-use disclosures. The original report references earlier notebook repository names; the current portfolio notebooks are linked below.

## Approach
- Prepared CDC BRFSS fixed-width data; frequent mental distress defined as ≥14 mentally unhealthy days in the prior 30 days.
- Explored regularization, feature selection, PCR/PLSR, logistic regression, SVM, random forest, KNN, gradient boosting and K-means.
- Evaluated model thresholds, generalization gaps and interpretable group profiles, with NHANES and published AJMC screening research as separate context.

## Recorded results
- Week 4 logistic regression: test ROC-AUC 0.831; recall 0.277 at threshold 0.50 and 0.607 at threshold 0.24 (F1 0.514).
- Week 6 tuned random forest: test ROC-AUC 0.840, PR-AUC 0.514, recall 0.737, F1 0.488.
- Week 8 tuned KNN: test ROC-AUC 0.803, PR-AUC 0.456.
- Week 9 tuned gradient boosting: test ROC-AUC 0.827, recall 0.258, F1 0.365.
- Week 10 K-means: 10,000 observations, clusters of 8,361 and 1,639, Euclidean silhouette 0.256.

## Limitations
Weekly samples and splits differ, so metrics are not a controlled head-to-head comparison. Association is not causation; no diagnosis or clinical deployment. Survey weighting, calibration, common held-out splits and external validation remain future work. Week 11 supplied notebook was unexecuted, so DBSCAN/hierarchical results are not featured.

## Files and reproduction
- [.gitignore](.gitignore)
- [01_regression_eda.ipynb](01_regression_eda.ipynb)
- [02_regularization.ipynb](02_regularization.ipynb)
- [03_feature_selection.ipynb](03_feature_selection.ipynb)
- [04_logistic_thresholds.ipynb](04_logistic_thresholds.ipynb)
- [05_svm.ipynb](05_svm.ipynb)
- [06_tree_ensembles.ipynb](06_tree_ensembles.ipynb)
- [08_knn.ipynb](08_knn.ipynb)
- [09_gradient_boosting.ipynb](09_gradient_boosting.ipynb)
- [10_kmeans.ipynb](10_kmeans.ipynb)
- [README.md](README.md)
- [requirements.txt](requirements.txt)
- [research_context.md](research_context.md)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


CDC BRFSS 2024: https://www.cdc.gov/brfss/annual_data/annual_2024.html. Download LLCP2024ASC.zip/LLCP2024.zip as required by each notebook. Some notebooks download CDC data directly. Raw survey files are excluded.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.
