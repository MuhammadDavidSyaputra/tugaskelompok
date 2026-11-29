# Project Plan — RF vs Hybrid LSTM-GRU on Questionnaire Lung Cancer Data

**Title:** Comparative Performance Analysis of Random Forest and Hybrid LSTM-GRU for Lung Cancer Classification Using Questionnaire-Based Data
**Course:** UAS PDSAI, Universitas Syiah Kuala — Life Sciences, Application Project
**Plan created:** 2026-11-29 (Phase 1)

---

## 1. Phase 1 discovery findings (verified from local files)

### 1.1 Input files
| File | Content | Action |
|---|---|---|
| `Dataset_Kanker_Paru.xlsx` | Sheets `Dataset_309`, `Dataset_1000`, `Sumber_dan_Catatan` | Copied read-only to `data/raw/` (SHA-256 identical, see `data/metadata/raw_checksums.sha256`) |
| `s44163-024-00204-6.pdf` | Article 1 (18 pp.) | Copied to `research/articles/` |
| `LSTM-GRU.pdf` | Article 2 (30 pp.) | Copied to `research/articles/` |
| `promt.md` | Master prompt / assignment brief | Kept as-is |

No separate UAS PDSAI guideline document exists in the directory; the requirements in `promt.md` §3 are used as the guideline. No JUTIF PDF is present (only its DOI is cited in the workbook notes sheet).

### 1.2 Article 1 — verified against the PDF
- Sinjanka Y., Kaur V., Musa U.I., Kaur K. "ML-based early detection of lung cancer: an integrated and in-depth analytical framework." *Discover Artificial Intelligence* 4:92 (2024). DOI 10.1007/s44163-024-00204-6. Springer Nature, CC BY 4.0. Metadata in the prompt is correct.
- **Dataset:** Kaggle "Cancer Patients and Air Pollution" (thedevastator), 1,000 patients, 26 columns, target `Level` (Low/Medium/High) — this is the workbook's `Dataset_1000`, **not** Dataset_309.
- **Method:** described as *Random Forest Regressor*; hyperparameters in Table 7: `n_estimators=100`, `max_depth=20` (and a second, contradictory "max_depth = 2" row), `max_features='sqrt'`.
- **Preprocessing:** "No data processing was conducted"; also states both "80% testing / 20% training" (§3.1, §3.8) — internally inconsistent split description.
- **Results:** reported "97.9% accuracy" is actually R² (Table 6, MAE = MSE = 0.03); precision/recall/F1 ≈ 98% shown only in a bar chart. No CV, no confusion matrix, no class-wise metrics.
- **Limitations section** discusses nutrition/neurodevelopment — unrelated to the study (apparent copy error).
- Implication: the RF *method* is adopted (classifier, 100 trees, sqrt features, depth 20 as the article baseline), but its numbers are not comparable to ours and are not reproduced.

### 1.3 Article 2 — verified against the PDF
- Amrir M.M.Sh., Ayid Y.M., Elshewey A.M., Fouad Y. "A hybrid LSTM-GRU framework for lung cancer classification using GWO-WOA algorithm for hyperparameter tuning and BPSO for feature selection." *Scientific Reports* 16:8600 (2026). DOI 10.1038/s41598-026-39020-6. CC BY-NC-ND 4.0. Received 5 Nov 2025, accepted 2 Feb 2026.
- **Datasets:** D1 = Kaggle mysarahmadbhat/lung-cancer, 309 samples, 15 predictors, `LUNG_CANCER` (87.4% positive) — **matches workbook `Dataset_309`** (count, mean age 62.67, SD 8.21, min 21, max 87 all identical to Table 2 of the article). D2 = akashnath29, 3,000 samples (not available, not used).
- **Preprocessing:** median imputation, label encoding (1=No, 2=Yes), IQR outlier check (Age outliers retained), z-score, duplicate removal, SMOTE on D1, stratified 70/20/10 split, stratified 5-fold CV on training part. Order of SMOTE vs. split is not stated.
- **BPSO:** swarm 30, w = 0.7, c1 = c2 = 1.5, 100 iterations, sigmoid transfer, fitness = 10-fold CV accuracy of "the classifier" (classifier not named). Selected 7 features.
- **GWO-WOA:** θ = {η, B, H_LSTM, H_GRU, d}; GWO update Eqs. 4–6, WOA spiral Eq. 7, random switch p < 0.5 → GWO else WOA. Population size, iterations and search bounds **not reported**.
- **Architecture:** input → stacked LSTM → GRU (ReLU activation) → dropout → dense sigmoid; Adam, BCE, 50 epochs, early stopping. Input tensor shape not reported.
- **Results D1:** 100% accuracy/precision/recall/F1 (test set ≈ 31 samples); CV 99.12 ± 0.61%; GWO-WOA-RF 97.10%.
- **Weaknesses to discuss:** unspecified search bounds/population; tiny test set; SMOTE/split order unclear; inconsistent claims (“temporal dependencies” on non-temporal data); BPSO fitness classifier unnamed.

### 1.4 Dataset_309 — verified
- 309 × 16, no missing values. `GENDER` ∈ {M, F}; `LUNG_CANCER` ∈ {YES, NO}; 13 binary symptom/behaviour items coded {1, 2} (notes sheet: 1 = No, 2 = Yes); `AGE` int 21–87.
- Column names contain trailing spaces (`'FATIGUE '`, `'ALLERGY '`) → must be stripped.
- Class balance: YES 270 / NO 39 (ratio 6.92 : 1; majority baseline accuracy 87.4%).
- **33 exact duplicate rows** → 276 unique rows (YES 238 / NO 38).
- **275 unique predictor vectors; 1 vector appears with both YES and NO** (conflicting label).
- Provenance: workbook copy downloaded from a GitHub mirror of the Kaggle file; byte-level equality with Kaggle not verified (noted in workbook). Statistics match Article 2 Table 2 exactly.

### 1.5 Requirement mapping
- "Two primary articles with different methods and different datasets": RF on Dataset_1000 (Art. 1) vs. LSTM-GRU on D1/D2 (Art. 2). ✔
- "One dataset originating from one of the two primary articles": Dataset_309 = Art. 2 D1. ✔
- Dataset_1000 is documented only; never used for training/testing.

### 1.6 Environment
- Linux (Arch, kernel 7.2), Intel i5-1135G7 (4C/8T), 19 GiB RAM, no NVIDIA GPU → CPU only.
- System Python 3.14 is unsupported by TensorFlow → isolated `.venv` with Python 3.11 via `uv`; pinned `requirements.txt`, `tensorflow-cpu 2.17.1`.
- TeX Live with `pdflatex`/`latexmk` present, but **IEEEtran.cls is not installed** → will be fetched from CTAN (official IEEE template) in the writing phase.
- LibreOffice available (PPTX → PDF conversion).

---

## 2. Methodological decisions

| Decision | Choice | Justification |
|---|---|---|
| Exact duplicates | Remove (309 → 276) | Duplicates over-weight patterns and can leak identical rows across train/test. Article 2 also removed duplicates. |
| Conflicting predictor vector | Keep both rows, same group | No basis to choose a label; grouping guarantees both rows stay in one partition. |
| Grouping | `group_id` = hash of the predictor vector | Group-aware splitting prevents identical predictors in train and test. |
| Encoding | GENDER M=1/F=0; binary items 1→0 (No), 2→1 (Yes); target NO=0/YES=1 | Coding verified from the workbook notes; 0/1 is equivalent for RF and cleaner for NN. |
| Evaluation protocol | **Repeated nested CV**: outer `StratifiedGroupKFold(5)`, inner `StratifiedGroupKFold(3)`, seeds 42, 123, 2026 → 15 outer test folds | Only 38 NO samples; a 20% holdout would contain ≈ 8 NO cases → unstable. Every observation is tested once per repeat. |
| Shared folds | Fold manifest saved once (`data/processed/split_manifest.csv`) and loaded by both models | Ensures identical outer test observations. |
| Imbalance | Class weights (primary) for both models; SMOTENC inside training folds as an ablation only | SMOTE on binary items creates non-binary values; SMOTENC respects categorical features. |
| Scaling | None for RF; z-score on AGE (fit on training fold) for NN | RF is scale-invariant; prevents leakage. |
| Model selection metric | Macro F1 (inner CV) | Accuracy is uninformative with an 87% majority class. |
| DL early stopping | Internal 15% stratified validation split of the outer *training* fold | Outer test fold never used. |
| Sequence representation | `(n, n_features, 1)` — each feature is one time step | Documented as an imposed feature-as-sequence ordering, not temporal data; feature-order sensitivity experiment planned. |
| Threshold | 0.5 for all models | Avoids test-set threshold tuning. |

## 3. Experiments

| ID | Configuration | Role |
|---|---|---|
| B0 | Majority-class classifier | Accuracy context |
| B1 | Logistic Regression (balanced) | Supporting baseline |
| E1 | RF baseline (Art. 1 config: 100 trees, depth 20, sqrt, class_weight balanced) | Primary A |
| E2 | RF optimized (inner-CV randomized search, macro F1) | Primary A |
| E3 | Hybrid LSTM-GRU baseline (fixed θ) | Primary B |
| E4 | E3 + BPSO feature selection | Ablation |
| E5 | E3 + GWO-WOA hyperparameter optimization | Ablation |
| E6 | E3 + BPSO + GWO-WOA (Art. 2 full pipeline) | Primary B |
| S1 | Standalone LSTM, standalone GRU | Supporting |
| S2 | Feature-order sensitivity (original, reversed, random ×N, importance-ranked from training fold) | Analysis |

**Compute budget (CPU):** BPSO and GWO-WOA with a neural fitness function inside nested CV is expensive. Planned reduced budget (to be confirmed by timing in the smoke test): BPSO swarm 10–15 × 15–20 iterations, GWO-WOA population 8 × 8–10 iterations, inner 3-fold, max 30 epochs with early stopping. Any reduction from Article 2's 30 × 100 BPSO setting is labelled an **adaptation**, not a replication. If needed, E4–E6 run on seed 42 only (5 outer folds) while E1–E3 run on all 3 seeds; this will be stated explicitly.

## 4. Statistics
- Fold-level mean ± SD and 95% CI per metric.
- Corrected resampled t-test (Nadeau & Bengio) on matched outer folds for RF vs. LSTM-GRU.
- Pooled out-of-fold predictions per repeat: paired bootstrap CI of metric differences, McNemar test (reported with the caveat that folds share training data).
- Effect sizes (mean difference, Cohen's d on folds).

## 5. Phases and sessions

| Session | Phase | Main outputs |
|---|---|---|
| 1 | Discovery (this session) | PROJECT_PLAN.md, PROJECT_STATUS.md, repo skeleton, venv |
| 2 | Literature review | `research/*` (≥10 verified articles, Scopus evidence, gap, comparison, BibTeX) |
| 3 | Data understanding | EDA notebook, figures, data dictionary, provenance report |
| 4 | Implementation + smoke test | `src/`, configs, tests, split manifest |
| 5 | Full experiments | E1–E6, B0/B1, S1/S2 outputs |
| 6 | Evaluation | stats, XAI, error analysis, reports |
| 7 | Writing | proposal, progress report, final IEEE paper (PDFs) |
| 8 | Presentation | PPTX/PDF, speaker notes (ID), examiner Q&A |
| 9 | Validation | tests, number traceability check, FINAL_PROJECT_SUMMARY.md |
