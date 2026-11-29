# PROJECT STATUS

Last updated: 2026-11-29 — end of Session 1 (Phase 1)

## Phase status
| Phase | Status |
|---|---|
| 1 Discovery | ✅ Done |
| 2 Literature review | ⏳ Next |
| 3 Data understanding (EDA) | ⬜ |
| 4 Implementation + smoke test | ⬜ |
| 5 Full experiments | ⬜ |
| 6 Scientific evaluation | ⬜ |
| 7 Academic writing | ⬜ |
| 8 Presentation | ⬜ |
| 9 Final validation | ⬜ |

## Completed (Phase 1)
- Read both primary articles in full (text extracted from local PDFs).
- Validated workbook: Dataset_309 (309×16, YES 270/NO 39, 33 exact duplicates, 1 conflicting predictor vector, trailing spaces in 2 column names); Dataset_1000 documented only.
- Confirmed Dataset_309 = Article 2 D1 (descriptive statistics identical to Article 2 Table 2).
- Repo skeleton created; raw data copied read-only with SHA-256 checksum.
- Python 3.11.16 venv + pinned `requirements.txt` + full `requirements-lock.txt`; verified: TensorFlow 2.17.1 (CPU), scikit-learn 1.5.2, imbalanced-learn 0.12.4, SHAP 0.46.0; LSTM→GRU test model builds.
- `PROJECT_PLAN.md` with protocol and design decisions.

## Blockers / open issues
- `IEEEtran.cls` not installed locally → download from CTAN in Phase 7.
- Scopus document-level verification requires Scopus access (likely unavailable) → will distinguish journal-level vs document-level evidence in Phase 2.
- Article 2 does not report GWO-WOA population, iterations, search bounds, or BPSO fitness classifier → implementation will document assumptions.
- Byte-level equality of Dataset_309 with the Kaggle original is not verified (workbook copy from GitHub mirror).
- No team member names/NIM provided → placeholders in all documents.

## Generated artifacts
- `PROJECT_PLAN.md`, `PROJECT_STATUS.md`, `.gitignore`, `requirements.txt`
- `data/raw/Dataset_Kanker_Paru.xlsx` (read-only), `data/metadata/raw_checksums.sha256`
- `research/articles/` (local copies of both PDFs, git-ignored)
