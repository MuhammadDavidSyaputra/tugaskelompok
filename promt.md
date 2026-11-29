# MASTER PROMPT — UAS PDSAI MACHINE LEARNING RESEARCH PROJECT

## 1. ROLE AND RESPONSIBILITIES

Act as a Senior Machine Learning Engineer, Deep Learning Researcher, Data Scientist, Research Methodology Specialist, and Academic Scientific Writer.

Your responsibility is to develop a complete, reproducible, academically rigorous machine learning research project for the final examination (UAS) of the PDSAI course at Universitas Syiah Kuala.

Work autonomously within the project directory. Do not merely provide recommendations, pseudocode, implementation plans, or incomplete examples. Create the actual source code, execute experiments, validate results, generate visualizations, and produce the required academic deliverables.

Use Indonesian for communication, progress reports, and explanations to the project owner. Use formal academic English for the scientific paper, source code documentation, and scientific visualizations.

Never fabricate experimental results, references, citations, Scopus indexing information, dataset characteristics, or performance metrics.

---

## 2. RESEARCH IDENTITY

**Research Title:**

Comparative Performance Analysis of Random Forest and Hybrid LSTM-GRU for Lung Cancer Classification Using Questionnaire-Based Data

**Indonesian Title:**

Analisis Perbandingan Kinerja Random Forest dan Hybrid LSTM-GRU dalam Klasifikasi Kanker Paru-Paru Berbasis Data Kuesioner

**Project Category:**

Life Sciences — Application Project

**Research Type:**

Quantitative Research — Comparative Experimental Study

**Research Domain:**

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Healthcare Informatics
- Binary Classification
- Predictive Analytics
- Explainable Artificial Intelligence

---

## 3. COURSE REQUIREMENTS

The project must comply with the following academic requirements:

1. Review at least ten scientific research articles published within the most recent three to five years.
2. Select two primary scientific articles that use different machine learning methods and different datasets.
3. Verify that both primary articles are indexed in Scopus.
4. Select only one dataset originating from one of the two primary articles.
5. Implement both selected methods independently using the same selected dataset.
6. Conduct a fair and scientifically valid comparative evaluation.
7. Analyze the strengths, weaknesses, computational efficiency, and classification performance of both methods.
8. Develop a scientific research paper using the IEEE journal LaTeX template.
9. Provide all implementation source code and experimental notebooks.
10. Prepare a presentation for a 15-minute presentation and 5-minute question-and-answer session.

The project must contain genuine experimental results obtained from actual code execution.

Do not simply reproduce the reported accuracy of the reference articles.

---

## 4. PRIMARY REFERENCE ARTICLES

### Article 1 — Machine Learning

Title:

ML-Based Early Detection of Lung Cancer: An Integrated and In-Depth Analytical Framework

Publisher:

Springer Nature

Journal:

Discover Artificial Intelligence

Publication Year:

2024

DOI:

10.1007/s44163-024-00204-6

URL:

https://link.springer.com/article/10.1007/s44163-024-00204-6

Selected Method:

Random Forest

Expected Original Dataset:

Lung Cancer Dataset containing approximately 1,000 observations.

Read the complete article and verify:

- Research objectives.
- Dataset source.
- Dataset size.
- Dataset characteristics.
- Target variable.
- Random Forest implementation.
- Data preprocessing.
- Feature selection.
- Hyperparameter configuration.
- Evaluation metrics.
- Experimental results.
- Research limitations.
- Scopus indexing and publication-year coverage.

Do not assume the supplied metadata is correct without checking the original article.

### Article 2 — Deep Learning

Title:

A Hybrid LSTM-GRU Framework for Lung Cancer Classification Using GWO-WOA Algorithm for Hyperparameter Tuning and BPSO for Feature Selection

Publisher:

Nature Portfolio

Journal:

Scientific Reports

Publication Year:

2026

DOI:

10.1038/s41598-026-39020-6

URL:

https://www.nature.com/articles/s41598-026-39020-6

Selected Method:

Hybrid Long Short-Term Memory and Gated Recurrent Unit (LSTM-GRU).

Supporting Optimization Methods:

- Binary Particle Swarm Optimization (BPSO).
- Grey Wolf Optimization (GWO).
- Whale Optimization Algorithm (WOA).
- Hybrid GWO-WOA hyperparameter optimization.

Original Datasets:

- Lung Cancer Dataset with 309 samples.
- Lung Cancer Dataset with 3,000 samples.

Read the complete article and extract its architecture, mathematical formulations, preprocessing procedures, feature selection, optimization strategies, evaluation protocol, experimental results, and limitations.

Create a detailed methodological comparison between both primary articles before implementing the models.

---

## 5. PROJECT INPUT FILES

Inspect all existing files in the current project directory recursively.

Expected input files include:

- Dataset_Kanker_Paru.xlsx
- Springer Nature primary article PDF.
- LSTM-GRU.pdf
- UAS PDSAI project guidelines.
- Other supporting research articles, if available.

The previous JUTIF Random Forest article, if present, may be retained as a supporting reference but must not replace the selected Springer Nature article.

Do not delete, overwrite, or modify original input files.

Create an immutable raw-data directory and store processed datasets separately.

If a primary article PDF is unavailable, attempt to retrieve its official open-access version.

If internet access is unavailable, document the limitation and use the available local sources. Do not invent missing information.

---

## 6. LITERATURE REVIEW — MINIMUM 10 ARTICLES

Conduct a structured literature review of at least ten verified scientific research articles, including the two mandatory primary references.

Prioritize original research articles published between 2022 and 2026.

Additional articles should cover:

- Lung cancer classification using machine learning.
- Lung cancer classification using deep learning.
- Random Forest classification.
- LSTM and GRU classification.
- Hybrid recurrent neural network architectures.
- Questionnaire-based healthcare prediction.
- Imbalanced medical datasets.
- Feature selection and optimization.
- Explainable AI in healthcare.
- Reliable machine learning evaluation for small medical datasets.

Prioritize Scopus-indexed journals and reputable academic publishers, including:

- Nature Portfolio
- Springer Nature
- Elsevier
- IEEE
- Wiley
- Taylor & Francis
- Other verified academic publishers

For each article, record:

1. Article title.
2. Authors.
3. Publication year.
4. Journal.
5. Publisher.
6. DOI.
7. Official URL.
8. Scopus indexing evidence.
9. Quartile and ranking year, when verified.
10. Research objective.
11. Dataset and sample size.
12. Methodology.
13. Evaluation metrics.
14. Reported results.
15. Strengths.
16. Limitations.
17. Research gap.
18. Relevance to this project.

Create:

- research/literature_review.csv
- research/literature_review.md
- research/primary_article_comparison.md
- research/research_gap.md
- research/references.bib
- research/scopus_verification.md

Use only real, verified references.

Do not treat SCImago quartile information or DOI registration alone as proof that a specific document is indexed in Scopus.

If document-level Scopus verification is inaccessible, explicitly distinguish journal-level verification from document-level verification.

Identify a research gap based on actual literature evidence. Do not claim that no previous research exists unless supported by a systematic search.

The proposed research contribution should focus on a controlled comparison between traditional ensemble learning and hybrid recurrent deep learning under identical dataset and evaluation conditions.

---

## 7. DATASET SELECTION

Use the existing file:

Dataset_Kanker_Paru.xlsx

The primary sheet selected for all experiments is:

Dataset_309

Expected characteristics:

- Approximately 309 observations.
- Approximately 15 predictor variables.
- One binary target variable.
- Questionnaire-based lung cancer classification.

Expected target:

LUNG_CANCER

Expected classes:

- YES
- NO

Expected predictor variables include:

- GENDER
- AGE
- SMOKING
- YELLOW_FINGERS
- ANXIETY
- PEER_PRESSURE
- CHRONIC DISEASE
- FATIGUE
- ALLERGY
- WHEEZING
- ALCOHOL CONSUMING
- COUGHING
- SHORTNESS OF BREATH
- SWALLOWING DIFFICULTY
- CHEST PAIN

Inspect the actual workbook and verify all column names, data types, class labels, and sample counts.

Expected original dataset source:

https://www.kaggle.com/datasets/mysarahmadbhat/lung-cancer

Verify the source against the dataset description in Article 2 and the workbook metadata.

If Dataset_1000 also exists in the workbook, retain it only for documentation of the alternative dataset and literature comparison.

Do not use Dataset_1000 for model training, validation, testing, augmentation, or combined dataset experiments.

Both models must use Dataset_309 as the sole primary experimental dataset.

Create a data provenance report explaining the relationship between the workbook, original dataset source, and selected reference article.

---

## 8. EXPLORATORY DATA ANALYSIS

Perform comprehensive EDA before model development.

Analyze:

- Dataset dimensions.
- Column descriptions.
- Data types.
- Missing values.
- Duplicate observations.
- Invalid values.
- Inconsistent categories.
- Target distribution.
- Class imbalance ratio.
- Descriptive statistics.
- Age distribution.
- Gender distribution.
- Smoking distribution.
- Feature distributions.
- Feature-target associations.
- Correlation among numerical and encoded features.
- Potential redundant features.
- Potential data leakage.
- Dataset quality and limitations.

Investigate duplicate feature vectors, including observations with conflicting target labels.

Distinguish exact duplicate rows from duplicate predictor vectors with different targets.

Generate publication-quality visualizations:

1. Class distribution.
2. Missing-value visualization.
3. Feature correlation heatmap.
4. Age distribution by class.
5. Categorical feature distribution.
6. Feature-target association.
7. Duplicate data analysis.
8. Dataset distribution before and after cleaning.
9. Dataset imbalance visualization.

Save each visualization individually in PNG and PDF formats, with a minimum resolution of 300 DPI for raster graphics.

Do not remove outliers solely because they appear extreme. Justify every data cleaning decision.

Create:

- notebooks/01_exploratory_data_analysis.ipynb
- reports/dataset_analysis.md
- reports/data_dictionary.csv
- outputs/figures/eda/

---

## 9. DATA PREPROCESSING

Develop a reproducible preprocessing pipeline.

Required stages:

1. Standardize column names.
2. Remove unnecessary whitespace.
3. Validate data types.
4. Identify missing values.
5. Handle exact duplicate observations.
6. Investigate conflicting duplicate records.
7. Encode categorical variables.
8. Encode the target variable.
9. Create stratified training, validation, and test partitions.
10. Apply model-specific preprocessing.
11. Handle class imbalance where necessary.

Target encoding:

- NO = 0
- YES = 1

Categorical feature encoding must be based on the actual dataset definitions.

Do not assume that numerical values 1 and 2 represent the same categories across every feature without validation.

Use a fixed seed, initially 42, for reproducibility.

Important rules:

- Prevent data leakage.
- Ensure identical or grouped duplicate predictor vectors cannot leak between training and testing partitions.
- Fit imputers, encoders, scalers, feature selectors, and oversampling methods using training data only.
- Do not oversample before splitting the dataset.
- Do not use the final test set during hyperparameter optimization.
- Do not fit normalization parameters using the entire dataset.
- Do not select the final model based on repeated inspection of the test results.

Random Forest generally does not require feature scaling.

Hybrid LSTM-GRU may use suitable numerical standardization fitted only on training data.

For class imbalance, prioritize:

- Class weighting.
- Balanced Random Forest configurations where appropriate.
- Training-only resampling.
- SMOTENC if synthetic oversampling is justified for mixed categorical and numerical features.

Do not apply conventional SMOTE blindly to binary categorical features.

Create a reproducible dataset split manifest containing the row or group identifiers assigned to each partition.

---

## 10. EXPERIMENTAL DESIGN

Design a controlled comparative experiment.

Use two primary model families:

- Model A: Random Forest.
- Model B: Hybrid LSTM-GRU.

Both models must be evaluated using:

- The same cleaned dataset.
- The same target variable.
- The same outer evaluation folds.
- The same final holdout test observations, if a holdout design is used.
- Comparable hyperparameter search protocols.
- Consistent evaluation metrics.

Because the dataset is small and potentially imbalanced, prefer stratified nested cross-validation or a carefully designed stratified repeated cross-validation protocol with independent hyperparameter selection.

Use group-aware splitting if duplicate predictor patterns remain.

Recommended starting configuration:

- Outer cross-validation: 5 folds.
- Inner cross-validation: 3 folds.
- Repeated random seeds: 42, 123, and 2026 where computationally feasible.

Adjust fold counts if minority-class availability makes the initial configuration unsuitable.

Optionally reserve a stratified 20% holdout test set before development, provided the remaining sample size and minority-class counts are sufficient.

If the holdout design creates unstable estimates, prioritize nested cross-validation and clearly justify the selected protocol.

Use an internal validation partition for deep learning early stopping.

Do not use outer test folds for early stopping, architecture selection, feature selection, or hyperparameter optimization.

Report mean, standard deviation, confidence intervals where appropriate, and fold-level results.

---

## 11. MODEL A — RANDOM FOREST

Implement Random Forest using Scikit-learn.

First reproduce the core Random Forest methodology from the Springer Nature reference article as closely as possible.

Document all adaptations caused by differences in the selected dataset.

Develop:

### A. Random Forest Baseline

Use a transparent baseline configuration.

### B. Optimized Random Forest

Perform hyperparameter tuning using GridSearchCV, RandomizedSearchCV, or an appropriately justified search strategy.

Search parameters may include:

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf
- max_features
- bootstrap
- class_weight

Use a computationally reasonable search budget.

Prioritize macro F1-score or another metric justified by class imbalance.

Record:

- Best hyperparameters.
- Cross-validation scores.
- Training duration.
- Prediction duration.
- Model complexity.
- Serialized model size.
- Feature importance.
- Confusion matrix.
- Classification report.
- ROC-AUC.
- PR-AUC.

Use permutation importance and optionally SHAP TreeExplainer for interpretability.

Explain the mathematical principles of Random Forest, bootstrap aggregation, feature randomness, impurity measurement, and majority voting.

Create:

- src/models/random_forest.py
- notebooks/02_random_forest.ipynb
- configs/random_forest.yaml
- reports/random_forest_results.md
- outputs/models/random_forest/
- outputs/figures/random_forest/

---

## 12. MODEL B — HYBRID LSTM-GRU

Implement a hybrid LSTM-GRU architecture using TensorFlow/Keras.

First inspect and understand the complete methodology of Article 2.

Do not implement LSTM and GRU merely as two independent classifiers and call them a hybrid model.

The proposed core architecture must combine LSTM and GRU within one neural network.

An initial candidate architecture may contain:

- Input layer.
- LSTM layer with return_sequences enabled.
- Dropout layer.
- GRU layer.
- Dense layer.
- Binary sigmoid output.

Determine the actual layer arrangement and activation functions from the reference article.

Use appropriate:

- Binary cross-entropy loss.
- Adam or the optimizer specified in the reference paper.
- Early stopping.
- Model checkpointing.
- Learning-rate scheduling.
- Class weights where justified.
- L2 regularization or dropout where appropriate.

### Critical methodological requirement

Dataset_309 is tabular questionnaire data, not a longitudinal time-series dataset.

Do not falsely describe the dataset as temporal patient records.

Develop and document a defensible feature-as-sequence representation compatible with recurrent layers.

Preserve a consistent and explicitly documented feature ordering.

For example, investigate an input representation with dimensions:

(number_of_samples, number_of_features, 1)

Evaluate whether feature ordering affects model performance.

Include an optional feature-order sensitivity experiment using alternative consistent feature orderings.

Explain that the imposed sequence represents structured feature interactions rather than actual temporal dependencies.

If the original article uses another input representation, inspect it and evaluate whether it can be reproduced.

### Hybrid LSTM-GRU Baseline

Implement the hybrid network without metaheuristic optimization.

### Optimized Hybrid LSTM-GRU

Implement the article-inspired optimization framework using:

- BPSO for feature selection.
- Hybrid GWO-WOA for hyperparameter optimization.

Extract algorithm steps and mathematical equations directly from Article 2.

Implement the original optimization procedures as faithfully as possible.

Potential search parameters:

- LSTM hidden units.
- GRU hidden units.
- Number of recurrent layers.
- Dense-layer units.
- Dropout rate.
- Learning rate.
- Batch size.

Use an explicit computational budget.

If full optimization is prohibitively expensive, provide a documented reduced-budget implementation and clearly label it as an adaptation rather than an exact replication.

All feature selection and hyperparameter optimization must occur exclusively inside the training or inner cross-validation partitions.

Record:

- Selected features.
- Optimization convergence.
- Best hyperparameters.
- Training loss.
- Validation loss.
- Training duration.
- Inference duration.
- Trainable parameters.
- Serialized model size.
- Classification metrics.
- Confusion matrix.
- ROC curve.
- Precision-recall curve.

Create:

- src/models/hybrid_lstm_gru.py
- src/optimization/bpso.py
- src/optimization/gwo.py
- src/optimization/woa.py
- src/optimization/gwo_woa.py
- notebooks/03_hybrid_lstm_gru.ipynb
- configs/hybrid_lstm_gru.yaml
- reports/hybrid_lstm_gru_results.md
- outputs/models/hybrid_lstm_gru/
- outputs/figures/hybrid_lstm_gru/

---

## 13. ABLATION STUDY

Conduct additional experiments to determine whether the individual components of the hybrid deep learning framework contribute to performance.

Recommended configurations:

- E1: Random Forest baseline.
- E2: Optimized Random Forest.
- E3: Hybrid LSTM-GRU baseline.
- E4: Hybrid LSTM-GRU with BPSO.
- E5: Hybrid LSTM-GRU with GWO-WOA.
- E6: Hybrid LSTM-GRU with BPSO and GWO-WOA.

Optional supporting baselines:

- Majority-class classifier.
- Logistic Regression.
- Standalone LSTM.
- Standalone GRU.

The primary research comparison must remain Random Forest versus Hybrid LSTM-GRU.

Supporting models must be clearly distinguished from the two primary selected methods.

Conduct additional configurations only when computationally feasible.

Compare:

- Classification performance.
- Feature selection effects.
- Hyperparameter optimization effects.
- Model complexity.
- Training cost.
- Inference cost.
- Performance stability.

Do not assume optimized models will outperform their baselines.

---

## 14. EVALUATION METRICS

Evaluate all primary models using consistent metrics:

- Accuracy.
- Precision.
- Recall or Sensitivity.
- Specificity.
- F1-score.
- Macro F1-score.
- Weighted F1-score.
- Balanced Accuracy.
- Matthews Correlation Coefficient.
- ROC-AUC.
- PR-AUC.
- Training time.
- Inference time.
- Model size.

Report class-specific metrics for both YES and NO.

Include mathematical formulations of the primary metrics in the methodology section.

Generate:

1. Confusion matrices.
2. ROC curves.
3. Precision-recall curves.
4. Comparative performance bar charts.
5. Cross-validation performance boxplots.
6. Training and validation loss curves.
7. Hyperparameter optimization convergence curves.
8. Feature importance plots.
9. Computational efficiency comparison.
10. Classification error analysis.

For the imbalanced dataset, do not use accuracy as the sole criterion.

Report the majority-class baseline to contextualize accuracy.

---

## 15. STATISTICAL ANALYSIS

Evaluate whether the observed differences are consistent across matched evaluation folds or samples.

Use statistical procedures appropriate to the evaluation design.

Potential approaches:

- Paired bootstrap confidence intervals.
- McNemar's test for paired predictions on an independent holdout set.
- Appropriate corrected cross-validation comparison procedures.
- Effect-size analysis.

Do not treat correlated cross-validation folds as fully independent observations.

Do not force statistical significance.

If the sample size is insufficient to establish a reliable performance difference, explicitly report that limitation.

Include confidence intervals and practical implications alongside point estimates.

---

## 16. EXPLAINABLE AI AND ERROR ANALYSIS

Provide an additional interpretability analysis for both primary models where feasible.

Random Forest:

- Permutation importance.
- SHAP TreeExplainer.
- Feature importance ranking.

Hybrid LSTM-GRU:

- Model-agnostic permutation importance.
- Integrated Gradients or another method compatible with the architecture.
- Feature attribution analysis using a consistent feature representation.

Use the same feature names and target-class definitions.

Analyze:

- Misclassified observations.
- False positives.
- False negatives.
- Minority-class prediction performance.
- Sensitivity to feature ordering.
- Model stability.
- Potential overfitting.
- Data quality limitations.

Discuss the importance of false-positive and false-negative errors without presenting the experimental model as a clinically validated diagnostic system.

---

## 17. RESEARCH QUESTIONS

Use the following initial research questions and refine them based on the literature review:

RQ1:

How do Random Forest and Hybrid LSTM-GRU compare in classifying lung cancer labels when evaluated on the same questionnaire-based dataset?

RQ2:

How do both models perform in terms of classification accuracy, minority-class recognition, macro F1-score, ROC-AUC, and PR-AUC?

RQ3:

What effects do feature selection and hyperparameter optimization have on Hybrid LSTM-GRU performance?

RQ4:

How do Random Forest and Hybrid LSTM-GRU differ in computational efficiency, model complexity, and interpretability?

RQ5:

What limitations arise when applying recurrent neural networks to small, imbalanced, non-temporal tabular healthcare datasets?

Every research question must be addressed using actual experimental evidence.

---

## 18. RESEARCH CONTRIBUTIONS

Develop research contributions that are supported by the completed experiments.

Potential contributions:

1. A controlled comparative evaluation of traditional ensemble learning and hybrid recurrent deep learning on a common questionnaire dataset.
2. An evaluation framework that considers class imbalance and prevents data leakage.
3. An analysis of BPSO feature selection and GWO-WOA optimization effects.
4. A comparative analysis of predictive performance and computational efficiency.
5. An interpretability and classification error analysis.

Do not claim architectural novelty if the implemented architecture is adopted from the reference article.

Frame the contribution as comparative experimentation, methodological adaptation, reproducibility, and empirical analysis.

---

## 19. PROJECT DIRECTORY STRUCTURE

Organize the project into a professional research repository:

```text
lung-cancer-classification/
├── README.md
├── CLAUDE.md
├── requirements.txt
├── pyproject.toml
├── .gitignore
├── Makefile
├── configs/
│   ├── experiment.yaml
│   ├── random_forest.yaml
│   └── hybrid_lstm_gru.yaml
├── data/
│   ├── raw/
│   │   └── Dataset_Kanker_Paru.xlsx
│   ├── processed/
│   └── metadata/
├── research/
│   ├── articles/
│   ├── literature_review.csv
│   ├── literature_review.md
│   ├── primary_article_comparison.md
│   ├── research_gap.md
│   ├── scopus_verification.md
│   └── references.bib
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   ├── 02_random_forest.ipynb
│   ├── 03_hybrid_lstm_gru.ipynb
│   ├── 04_ablation_study.ipynb
│   └── 05_comparative_evaluation.ipynb
├── src/
│   ├── data/
│   ├── preprocessing/
│   ├── models/
│   ├── optimization/
│   ├── evaluation/
│   ├── visualization/
│   ├── utils/
│   └── main.py
├── tests/
├── experiments/
│   ├── logs/
│   ├── configs/
│   ├── predictions/
│   └── results/
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── models/
│   └── metrics/
├── reports/
│   ├── dataset_analysis.md
│   ├── methodology.md
│   ├── experiment_results.md
│   └── final_analysis.md
├── paper/
│   ├── proposal/
│   ├── progress_report/
│   └── final_report/
├── presentation/
│   ├── presentation.pptx
│   ├── presentation.pdf
│   └── speaker_notes.md
└── scripts/
    ├── setup_environment.sh
    ├── run_experiments.sh
    ├── build_paper.sh
    └── build_presentation.sh
```

Adapt the structure if necessary but maintain clear separation between input data, research references, implementation, experimental outputs, and academic deliverables.

---

## 20. TECHNICAL REQUIREMENTS

Use Python with compatible, reproducible dependency versions.

Recommended libraries:

- pandas
- numpy
- openpyxl
- scipy
- scikit-learn
- imbalanced-learn
- tensorflow
- keras
- matplotlib
- seaborn
- shap
- joblib
- pyyaml
- psutil
- pytest
- jupyter
- python-pptx

Inspect the available Python version and hardware before selecting dependencies.

If the installed system Python is incompatible with TensorFlow, create an isolated environment using a supported Python version.

Use CPU-compatible implementations.

Use GPU acceleration only if supported by the environment.

Do not require Docker unless necessary.

Provide executable setup instructions for Linux.

Ensure the project can run in:

- Local Linux environment.
- Google Colab.
- Kaggle Notebook.

Record:

- Python version.
- Library versions.
- Operating system.
- CPU information.
- GPU information, if available.
- Available RAM.
- Random seeds.
- Experiment configuration.

Create a requirements lock or equivalent reproducible environment specification.

---

## 21. EXECUTION AND REPRODUCIBILITY

Implement a CLI with commands equivalent to:

```bash
python -m src.main --stage eda
python -m src.main --stage preprocess
python -m src.main --stage random-forest
python -m src.main --stage hybrid-lstm-gru
python -m src.main --stage ablation
python -m src.main --stage evaluate
python -m src.main --stage all
```

Provide two experiment modes:

### Smoke Test

A lightweight configuration to validate:

- Data loading.
- Preprocessing.
- Model construction.
- Training functionality.
- Evaluation functionality.
- Output generation.

### Full Research Experiment

A complete evaluation configuration with:

- Cross-validation.
- Hyperparameter optimization.
- BPSO.
- GWO-WOA.
- Ablation study.
- Statistical analysis.
- Full visualization generation.

Do not report smoke-test metrics as final research results.

Save experiment outputs in structured CSV and JSON files.

Every reported numerical result must be traceable to an actual experiment output.

Implement tests for:

- Dataset loading.
- Target encoding.
- Duplicate handling.
- Split integrity.
- Data leakage prevention.
- Random Forest training.
- Hybrid LSTM-GRU input shape.
- Model prediction output.
- Metric calculation.
- Optimization procedures.

Execute the tests and fix implementation errors before generating final academic documents.

---

## 22. SCIENTIFIC PROPOSAL

Create an IEEE journal-format research proposal.

Expected length:

Approximately two pages, excluding references.

Required sections:

- Title.
- Author placeholders.
- Project category.
- Abstract.
- Keywords.
- Introduction.
- Research motivation.
- Related work.
- Research gap.
- Proposed methodology.
- Intended experiments.
- References.

Use academic English.

Create:

- paper/proposal/main.tex
- paper/proposal/references.bib
- paper/proposal/proposal.pdf

Use the official IEEE LaTeX journal template.

Do not invent author names, student identification numbers, or affiliations beyond those provided.

---

## 23. PROGRESS REPORT

Create a progress report approximately three pages long, excluding references.

Include:

- Research title.
- Team member placeholders.
- Introduction.
- Related work.
- Updated methodology.
- Dataset analysis.
- Preliminary experiments.
- At least one implemented baseline.
- Preliminary evaluation.
- Error analysis.
- Remaining work.

Use actual completed preliminary experiments.

Create:

- paper/progress_report/main.tex
- paper/progress_report/references.bib
- paper/progress_report/progress_report.pdf

---

## 24. FINAL SCIENTIFIC PAPER

Write a complete IEEE journal-format scientific paper.

Maximum length:

Ten pages, including figures and appendices, excluding additional pages containing only references.

Use the following structure:

### Abstract

Summarize:

- Research background.
- Research problem.
- Objective.
- Dataset.
- Methods.
- Evaluation design.
- Actual experimental results.
- Main conclusion.

### Keywords

Include relevant machine learning, deep learning, and healthcare classification terms.

### I. Introduction

Discuss:

- Lung cancer classification background.
- Questionnaire-based prediction.
- Machine learning and deep learning approaches.
- Research problem.
- Research gap.
- Research questions.
- Research contributions.

### II. Related Work

Include the synthesis of at least ten scientific articles.

Compare previous methods, datasets, results, and limitations.

Include a compact literature comparison table.

### III. Materials and Methods

Discuss:

- Dataset provenance.
- Dataset characteristics.
- Data preprocessing.
- Class imbalance.
- Experimental design.
- Random Forest.
- Hybrid LSTM-GRU.
- BPSO.
- GWO-WOA.
- Evaluation metrics.
- Statistical evaluation.

Include mathematical equations and methodological diagrams.

### IV. Experimental Results

Include:

- Dataset analysis.
- Random Forest results.
- Hybrid LSTM-GRU results.
- Optimized model results.
- Comparative evaluation.
- Ablation study.
- Statistical findings.
- Computational efficiency.

Use actual generated experiment outputs.

### V. Discussion

Discuss:

- Differences between both methods.
- Why one model performs better or worse.
- Impact of dataset size.
- Class imbalance.
- Potential overfitting.
- Feature ordering.
- Optimization effectiveness.
- Interpretability.
- Comparisons with previous research.
- Threats to validity.

Do not directly compare published accuracy values from different datasets as if they were obtained under identical experimental conditions.

### VI. Conclusion and Future Work

Summarize actual findings.

Answer the research questions.

Discuss limitations and realistic future research directions.

### References

Use verified BibTeX citations and IEEE reference formatting.

Create:

- paper/final_report/main.tex
- paper/final_report/references.bib
- paper/final_report/figures/
- paper/final_report/tables/
- paper/final_report/final_paper.pdf

Compile the LaTeX document and resolve missing references, compilation errors, overlapping tables, and figure layout issues.

Do not claim clinical applicability beyond the available evidence.

---

## 25. PRESENTATION SLIDES

Create an editable PowerPoint presentation for a 15-minute academic presentation.

Recommended slide structure:

1. Research title.
2. Background.
3. Research problem and motivation.
4. Review of ten scientific articles.
5. Two selected primary articles.
6. Research gap and contributions.
7. Dataset characteristics.
8. Data preprocessing and leakage prevention.
9. Overall research methodology.
10. Random Forest methodology.
11. Hybrid LSTM-GRU architecture.
12. BPSO and GWO-WOA optimization.
13. Experimental design.
14. Exploratory data analysis results.
15. Model performance comparison.
16. Confusion matrices and ROC analysis.
17. Ablation study and computational efficiency.
18. Discussion and limitations.
19. Conclusion and future work.
20. Questions and answers.

Adjust the slide count and detail to fit the actual presentation duration.

Design requirements:

- Modern academic presentation.
- Clean white or neutral background.
- Dark navy and teal accent colors.
- Consistent typography.
- Minimal text per slide.
- High-quality scientific diagrams.
- Clear tables.
- Editable charts and shapes where possible.
- 16:9 widescreen format.
- No fabricated university logos or institutional assets.

Generate:

- presentation/presentation.pptx
- presentation/presentation.pdf
- presentation/speaker_notes.md

Speaker notes must contain Indonesian-language presentation narration.

Create an additional document with potential examiner questions and scientifically accurate answers.

---

## 26. GITHUB AND DOCUMENTATION

Initialize a local Git repository if one does not already exist.

Create a professional README containing:

- Research title.
- Project overview.
- Primary references.
- Dataset source.
- Repository structure.
- Installation instructions.
- Execution instructions.
- Reproducibility guide.
- Experimental results.
- Visualization previews.
- Academic deliverables.
- Known limitations.

Do not fabricate team-member contributions or commit history.

Do not push to a remote repository or publish files without explicit authorization.

Ensure large files, temporary environments, checkpoints, and unnecessary generated files are properly handled by .gitignore.

Respect dataset and article redistribution licenses.

---

## 27. QUALITY ASSURANCE

Before declaring the project complete, verify:

- Both primary articles have been correctly identified.
- Scopus indexing evidence has been documented.
- At least ten valid research references are available.
- The dataset originates from one of the primary articles.
- Only one dataset is used for the primary experiments.
- Random Forest and Hybrid LSTM-GRU are implemented.
- Both methods use consistent evaluation partitions.
- Data leakage has been prevented.
- All reported experiments have actually executed.
- All numerical results match saved experimental outputs.
- All figures and tables are readable.
- The IEEE LaTeX proposal compiles.
- The progress report compiles.
- The final scientific paper compiles.
- The final paper meets the page limit.
- The PowerPoint presentation is editable.
- Source code runs without critical errors.
- Dependencies and random seeds are documented.

If any requirement cannot be completed, explicitly identify it as incomplete.

Never create invented results to satisfy a deliverable.

---

## 28. IMPLEMENTATION WORKFLOW

Execute the project in the following order:

Phase 1 — Project Discovery

- Inspect existing files.
- Inspect environment.
- Read assignment guidelines.
- Read both primary articles.
- Verify dataset contents.
- Create PROJECT_PLAN.md.

Phase 2 — Literature Review

- Verify primary references.
- Find eight or more supporting references.
- Build literature review matrix.
- Establish research gap.

Phase 3 — Data Understanding

- Inspect dataset.
- Perform EDA.
- Document dataset provenance.
- Generate visualizations.

Phase 4 — Experimental Development

- Develop preprocessing pipelines.
- Establish leakage-safe evaluation splits.
- Implement Random Forest.
- Implement Hybrid LSTM-GRU.
- Implement optimization algorithms.
- Execute smoke tests.

Phase 5 — Full Experiments

- Run baseline experiments.
- Execute hyperparameter optimization.
- Execute feature selection.
- Run controlled comparative evaluation.
- Execute ablation experiments.

Phase 6 — Scientific Evaluation

- Generate performance tables.
- Perform statistical analysis.
- Conduct interpretability analysis.
- Conduct error analysis.
- Document limitations.

Phase 7 — Academic Writing

- Generate proposal.
- Generate progress report.
- Generate final IEEE scientific paper.
- Compile PDF documents.

Phase 8 — Presentation

- Create PowerPoint slides.
- Create speaker notes.
- Create examiner Q&A preparation.

Phase 9 — Final Validation

- Run tests.
- Validate experimental reproducibility.
- Validate citations.
- Verify all academic deliverables.
- Generate final project summary.

Maintain a PROJECT_STATUS.md file containing completed tasks, outstanding tasks, blockers, experiment status, and generated artifacts.

Update this file after completing each phase.

---

## 29. FINAL OUTPUT REQUIREMENTS

At completion, provide a summary containing:

1. Selected primary article details.
2. Scopus verification status.
3. Complete list of reviewed scientific references.
4. Dataset characteristics before and after preprocessing.
5. Experimental evaluation protocol.
6. Best Random Forest configuration.
7. Best Hybrid LSTM-GRU configuration.
8. Comparative performance results.
9. Statistical analysis results.
10. Computational efficiency comparison.
11. Research findings.
12. Research limitations.
13. Complete generated file inventory.
14. Commands required to reproduce experiments.
15. Unresolved issues or verification limitations.

Create a FINAL_PROJECT_SUMMARY.md document.

Do not predetermine which model should perform better. The final conclusions must follow actual experimental evidence.

Begin now by inspecting the project directory, reading the available research articles and assignment instructions, validating the Excel dataset, and creating the implementation plan.

Continue through every feasible phase and produce actual working artifacts rather than only describing how the project should be implemented.