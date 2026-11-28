# Systematic Literature Search Record — Google Scholar Search Wave

| Field | Value |
|---|---|
| TemplateID | T04 (search.md) |
| template_version | v1.0.0 |
| entity_id | SEARCH-SCHOLAR-20261125 |
| owner | Mohammad Nafis Sadiq (`232-15-895`), Rayan Ahmed (`232-15-847`) |
| date | 2026-11-25 |
| status | Executed (Registered in `papers.csv` & `screening.csv`) |
| source_inputs | `02_Literature/searches/protocol.md`, Google Scholar 5-Theme Query Suite |
| governing_section | OS §3.1, §3.2; Blueprint STEP-005 |
| phi_sensitivity | Tier 1 (Public / Git-safe) |
| reviewer | Rayan Ahmed, Md. Mizanur Rahman |

---

## 1. Search Identification & Database Coverage
- **Database Engine:** Google Scholar
- **Execution Date:** 2026-11-25 (`f19ebb2` intake wave)
- **Language Filter:** English full-text PDFs retrieved (`2022–2026` publication years across the 42 included studies)
- **Queries Executed (per `screening.csv` `SearchRecord` tags and local query folders):**
  - `SEARCH-SCHOLAR-Q1`: Core Multimodal CVD Prediction (ECG + Clinical/EHR Fusion)
  - `SEARCH-SCHOLAR-Q2`: Transformer & Deep Cross-Modal Fusion Architecture
  - `SEARCH-SCHOLAR-Q3`: 4-Modality Focus — Laboratory (Biomarkers) & Lifestyle Factors (`PG4`)
  - `SEARCH-SCHOLAR-Q4`: Multimodal Explainability / XAI (SHAP & Interpretability)
  - `SEARCH-SCHOLAR-Q5`: Missing Modality & Real-World Clinical Data

### 1.1 Verbatim Google Scholar Query Strings (`SEARCH-SCHOLAR-Q1` to `Q5`)

#### 1. `SEARCH-SCHOLAR-Q1` — Core Multimodal CVD Prediction
- **Goal:** Papers predicting cardiovascular disease risk by fusing ECG and Clinical/EHR data.
```text
"multimodal" ("ECG" OR "electrocardiogram") ("clinical" OR "EHR") "cardiovascular disease" ("risk prediction" OR "early detection")
```

#### 2. `SEARCH-SCHOLAR-Q2` — Transformer & Deep Cross-Modal Fusion
- **Goal:** Papers focusing on Transformer, Cross-Modal Attention, and Deep Data Fusion architectures.
```text
("multimodal" OR "data fusion") ("ECG" OR "electrocardiogram") ("transformer" OR "cross-modal attention") "cardiovascular" "prediction"
```

#### 3. `SEARCH-SCHOLAR-Q3` — 4-Modality Focus (Laboratory & Lifestyle Factors)
- **Goal:** Multimodal ECG studies incorporating laboratory biomarkers and lifestyle risk factors (`PG4`).
```text
"multimodal" "ECG" ("laboratory" OR "lifestyle" OR "biomarkers") "cardiovascular" ("risk prediction" OR "diagnosis")
```

#### 4. `SEARCH-SCHOLAR-Q4` — Multimodal Explainability / XAI
- **Goal:** Studies applying SHAP, Explainable AI (XAI), or faithfulness/interpretability evaluation on multimodal CVD/ECG models (`PG3`).
```text
"multimodal" ("ECG" OR "electrocardiogram") ("SHAP" OR "explainable AI" OR "interpretability") "cardiovascular"
```

#### 5. `SEARCH-SCHOLAR-Q5` — Missing Modality & Real-World Clinical Data
- **Goal:** Real-world clinical validation and handling missing modalities or incomplete hospital data (`PG5`).
```text
"multimodal" "cardiovascular disease" "ECG" ("missing modality" OR "missing data" OR "imputation") "risk prediction"
```

---

## 2. Quantitative Yield & Deduplication Reconciliation

| Query Identifier | Registered Candidate Matches | Included Portfolio Matches | Excluded Matches |
|---|---|---|---|
| `SEARCH-SCHOLAR-Q1` | 49 | 25 | 24 |
| `SEARCH-SCHOLAR-Q2` | 21 | 13 | 8 |
| `SEARCH-SCHOLAR-Q3` | 20 | 9 | 11 |
| `SEARCH-SCHOLAR-Q4` | 21 | 12 | 9 |
| `SEARCH-SCHOLAR-Q5` | 17 | 11 | 6 |
| **Total Query-Paper Tags** | **128** | **70** | **58** |
| **Multi-Query Deduplication Overlap** | **-45** | **-28** | **-17** |
| **Unique Candidate Papers Registered** | **83** (`P0001–P0083`) | **42** (`P0001–P0042`) | **41** (`P0043–P0083`) |

> [!NOTE]
> Raw unexported search-engine hit-counter totals prior to local PDF download were `not reported` at intake (`f19ebb2`). All 83 registered candidates underwent full-text PDF retrieval verification (`MetadataVerified = Verified (Full-Text PDF)`), with zero duplicate DOIs and zero duplicate normalized titles confirmed.

---

## 3. Storage & Coverage Limitations
1. **Local PDF Custody (`.gitignore` Compliance):** Downloaded PDF binaries (`papers/01_Core_Multimodal_CVD/` through `papers/05_Missing_Modality_RealWorld_Clinical/`) are stored locally outside public Git under the `.gitignore` rule `papers/`.
2. **Database Coverage Note:** This primary retrieval wave relied on Google Scholar multi-query retrieval. Standalone structured exports from PubMed/MEDLINE, IEEE Xplore, and Scopus (`protocol.md`) remain available as supplementary verification checks prior to `G03` if broader database sensitivity is required.
3. **DOI Availability:** 41 of 42 included studies carry verified DOIs; `P0001` (`Botros2024_P0001`) lists `DOI = not reported` in `papers.csv` and is tracked via its verified ScienceDirect URL in [references.bib](file:///e:/FYDP/02_Literature/references.bib).
