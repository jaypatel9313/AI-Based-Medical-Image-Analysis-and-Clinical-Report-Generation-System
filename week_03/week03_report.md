# Week 03 Report — Report Cleaning, Negation/Uncertainty Preservation & Patient-Disjoint Paired Splits

**Project:** AI-Based Medical Image Analysis and Clinical Report Generation System  
**Week:** Week 03 — *Clean report text, preserve negation and extract finding sections; build patient-disjoint paired splits.*  
**Dataset:** IU X-Ray (Indiana University Chest X-Ray), **Selected Modality:** `CXR - Frontal`  
**Aligned Valid Paired Cohort:** **483 unique studies / 483 unique patients / 483 frontal images** (186 Normal / 297 Abnormal; synced identically with Week 02 splits)

---

## 1. Executive Summary

All **483 valid paired `CXR - Frontal` clinical reports** were deterministically cleaned with strict section separation (`findings`, `impression`, `indication`, `comparison`), de-identification normalization (`XXXX` / `<XXXX>` → `[REDACTED]` without deleting context or fabricating clinical words), **100.0% retention of all negation and uncertainty cues**, structured canonical assertion extraction across **22 thoracic finding categories**, and multi-level patient-disjoint split verification.

| Key Metric | Result |
|---|---:|
| **Valid Aligned Image–Text Pairs** | **483** (`train=339`, `val=72`, `test=72`; 100% synced w/ Week 02) |
| **Excluded / Non-Frontal Reports Audited (of 500)** | **17** (`study_id=16` missing text + 16 Lateral-only studies) |
| **Formatting & Redaction Artifacts Remaining** | **0** across all 6 artifact categories (**100.0% reduction**) |
| **Negation Cue Retention (Raw → Cleaned)** | **483 / 483 studies (100.0%)** — `1,084 / 1,084` cue tokens retained |
| **Uncertainty Cue Retention (Raw → Cleaned)** | **483 / 483 studies (100.0%)** — `201 / 201` cue tokens retained |
| **Patient / Study / Image Overlap Across Splits** | **`0 / 0 / 0`** (all pairwise intersections verified zero) |
| **Cross-Split Abnormal Report Leakage** | **0** *(17 exact + 3 near-dup matches are all normal dictation templates; 1 flagged group is `No Indexing` normal template)* |
| **Automated Verification Suite (`verify_week03.py`)** | **12 / 12 PASS** |

---

## 2. Section Separation & Text Cleaning Results

### Strict Section Completeness (`n = 483`)
Sections are cleaned independently and **never silently merged** (and `indication` / `comparison` are excluded from the generation target):

| Section Status | Studies | % | Policy |
|---|---:|---:|---|
| **`BOTH_SECTIONS`** | **429** | 88.8% | `clean_findings` & `clean_impression` stored separately; `target_report_text` tagged `findings+impression` |
| **`IMPRESSION_ONLY`** | **53** | 11.0% | `clean_findings` remains strictly empty (`""`); `target_report_text` tagged `impression_only` |
| **`FINDINGS_ONLY`** | **1** | 0.2% | `clean_impression` remains strictly empty (`""`); `target_report_text` tagged `findings_only` |
| **`EMPTY_REPORT`** | **0** | 0.0% | `study_id=16` excluded per Week 01 integrity audit |

- **Cleaned Word Lengths (non-empty sections):** `FINDINGS` median **29 words**; `IMPRESSION` median **5 words**.
- **Design safeguard:** Replacing `XXXX` runs with `[REDACTED]` (rather than deleting them) prevents corrupting negation syntax (e.g., `"There are no XXXX of a pleural effusion."` becomes `"There are no [REDACTED] of a pleural effusion."`, preserving negation scope without hallucinating clinical words).

### Artifact Elimination Audit (`n = 483`, Findings + Impression)

| Artifact Class | Raw Count | Clean Count | Reduction |
|---|---:|---:|---:|
| Raw `XXXX` de-identification tokens | 441 | **0** | **100.0%** |
| Glued angle-bracket tags (`<XXXX>`) | 1 | **0** | **100.0%** |
| Missing space after period (`apex.There`) | 4 | **0** | **100.0%** |
| Duplicate / spaced periods (`..`, `. .`) | 66 | **0** | **100.0%** |
| Space before punctuation (` .`, ` ,`) | 46 | **0** | **100.0%** |
| Multiple consecutive spaces | 5 | **0** | **100.0%** |

See [`outputs/figures/section_and_artifact_audit.png`](outputs/figures/section_and_artifact_audit.png) and [`outputs/paired/cleaning_examples.md`](outputs/paired/cleaning_examples.md) (20 curated before/after real examples).

---

## 3. Negation & Uncertainty Preservation + Structured Finding Extraction

### Exact Multiset Cue Retention (`100.0%` Verified)
Every occurrence of every negation and uncertainty expression in the raw text was verified via exact multiset comparison to remain present in cleaned text:
- **Negation cues (`1,084 / 1,084` retained, `100.0%`):** `no` (965), `without` (63), `negative for` (22), `free of` (17), `not` (16), `absence of` (1).
- **Uncertainty / hedging cues (`201 / 201` retained, `100.0%`):** `appear` (38), `may` (29), `suggest` (18), `consistent with` (17), `recommend` (11), `could` (10), `borderline` (9), `appears` (9), `appearing` (9), `compatible with` (9), `possibly` (9), `age-indeterminate` (6), `recommended` (5), `probable` (4), `apparent` (3), `possible` (3), `probably` (2), `suspicious for` (2), `difficult to exclude` (1), `cannot exclude` (1), `differential considerations` (1), `suggestion` (1), `nonspecific` (1), `potential` (1), `presumably` (1), `questionable` (1).

*(Exact per-cue table: [`outputs/tables/cue_retention_summary.csv`](outputs/tables/cue_retention_summary.csv); visual chart: [`outputs/figures/negation_uncertainty_preservation.png`](outputs/figures/negation_uncertainty_preservation.png).)*

### Structured Canonical Finding Assertions (`22` Concepts, NegEx/CheXpert-Inspired)
Why naive keyword extraction fails on radiology text — **most mentions of major acute diseases are negated!**

| Canonical Finding Concept | Total Mentions | AFFIRMED | NEGATED | UNCERTAIN | MIXED |
|---|---:|---:|---:|---:|---:|
| `pleural_effusion` | 369 | 24 | **340** | 0 | 5 |
| `pneumothorax` | 329 | 6 | **322** | 0 | 1 |
| `acute_abnormality` | 320 | 0 | **320** | 0 | 0 |
| `consolidation` | 213 | 24 | **186** | 3 | 0 |
| `opacity` | 88 | 43 | 35 | 8 | 2 |
| `degenerative_spine_or_bone` | 82 | 79 | 2 | 0 | 1 |
| `infiltrate` | 52 | 8 | 38 | 5 | 1 |
| `calcified_granuloma` | 51 | 46 | 0 | 5 | 0 |
| `nodule_or_mass` | 44 | 15 | 22 | 7 | 0 |
| `atelectasis` | 41 | 31 | 0 | 10 | 0 |
| `medical_device_or_clips` | 41 | 40 | 0 | 0 | 1 |
| `fracture_or_deformity` | 37 | 13 | 15 | 7 | 2 |
| `pulmonary_edema` | 36 | 5 | 29 | 2 | 0 |
| `emphysema_or_hyperinflation` | 33 | 31 | 0 | 2 | 0 |
| `cardiomegaly` | 32 | 27 | 0 | 4 | 1 |
| `interstitial_markings` | 31 | 22 | 1 | 8 | 0 |
| `fibrosis_or_scarring` | 27 | 18 | 1 | 8 | 0 |
| `pneumonia` | 26 | 4 | 19 | 3 | 0 |
| `aorta_ectasia_atherosclerosis` | 24 | 23 | 1 | 0 | 0 |
| `pleural_thickening` | 8 | 7 | 0 | 1 | 0 |
| `pulmonary_congestion` | 4 | 4 | 0 | 0 | 0 |
| `costophrenic_blunting` | 4 | 4 | 0 | 0 | 0 |

**Key clinical polarity examples verified (from [`cleaning_examples.md`](outputs/paired/cleaning_examples.md)):**
- **Study `#4`:** `"Probably scarring in the left apex, although difficult to exclude a cavitary lesion."` → `fibrosis_or_scarring: UNCERTAIN`, `nodule_or_mass: UNCERTAIN` (NOT flattened to confirmed malignancy/lesion).
- **Study `#9`:** `"Dr. XXXX<XXXX>technologist"` → `"Dr. [REDACTED] technologist"`; `calcified_granuloma: AFFIRMED`, `consolidation/pleural_effusion/pneumothorax: NEGATED`, `nodule_or_mass: UNCERTAIN`.
- **Study `#2`:** `"Borderline cardiomegaly."` → `cardiomegaly: UNCERTAIN`, `acute_abnormality: NEGATED`.
- **Regression test (`"Stable cardiomegaly without overt edema."`):** Split cleanly on `without` → `cardiomegaly: AFFIRMED`, `pulmonary_edema: NEGATED` (zero backwards negation leakage!).

---

## 4. Patient-Disjoint Paired Splits & Multi-Level Leakage Audit

The Week 03 paired splits are **100% synchronized** with the Week 02 patient-level stratified image splits (`seed=42`):

| Split | Studies | Unique Patients | Unique Images | Normal | Abnormal (%) | Both Sections | Impression Only | Findings Only | Has Negation % | Has Uncertainty % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Train** | 339 | 339 | 339 | 130 | 209 (61.7%) | 301 | 37 | 1 | 94.1% | 28.6% |
| **Val** | 72 | 72 | 72 | 28 | 44 (61.1%) | 68 | 4 | 0 | 95.8% | 23.6% |
| **Test** | 72 | 72 | 72 | 28 | 44 (61.1%) | 60 | 12 | 0 | 93.1% | 18.1% |
| **Total** | **483** | **483** | **483** | **186** | **297 (61.5%)** | **429** | **53** | **1** | — | — |

### Multi-Level Leakage Checks ([`outputs/split_leakage_audit.json`](outputs/split_leakage_audit.json))
- **Patient ID overlap:** `train∩val = 0`, `train∩test = 0`, `val∩test = 0` (**ZERO**)
- **Study ID overlap:** `train∩val = 0`, `train∩test = 0`, `val∩test = 0` (**ZERO**)
- **Image filename overlap:** `train∩val = 0`, `train∩test = 0`, `val∩test = 0` (**ZERO**)
- **Cross-split normalized report text audit ([`cross_split_text_overlap_audit.csv`](outputs/tables/cross_split_text_overlap_audit.csv)):**
  - Found **17 exact** normalized matches and **3 near-duplicate** pairs (`4-gram Jaccard ≥ 0.85`).
  - Manual inspection verified **100% (20/20)** are generic **normal CXR dictation macros** (e.g., `"lungs are clear, no pneumothorax or pleural effusion, heart and mediastinum normal"`).
  - **Important data-quality finding for Week 04:** The 1 group flagged `any_abnormal=True` (`studies 39, 43, 151, 280, 402, 485`) actually uses the normal text `"the heart and lungs have [REDACTED] in the interval. Both lungs are clear and expanded. Heart and mediastinum normal. No active disease."`, but Week 1 assigned MeSH label **`No Indexing`** (which maps to `is_normal=False`). **Zero unique abnormal clinical reports leaked across splits.**
- **Excluded/non-frontal studies (17 of 500 reports, [`excluded_studies_audit.csv`](outputs/tables/excluded_studies_audit.csv)):** `study_id=16` (`REPORT_MISSING_CLINICAL_TEXT`) plus 16 studies with `Lateral` view only (`74, 81, 88, 104, 130, 137, 198, 214, 235, 263, 281, 305, 384, 424, 467, 500`).

---

## 5. Aligned Image–Text Exports & Schema

Exports inside `outputs/paired/` are ready for Week 04+ multimodal modeling:
- **`paired_all.{csv,jsonl}`** (483 rows), **`paired_train.{csv,jsonl}`** (339), **`paired_val.{csv,jsonl}`** (72), **`paired_test.{csv,jsonl}`** (72).
- JSONL preserves full nested structure: `study_id`, `patient_id`, `split`, `image_filename`, `image_rel_path`, `paired_lateral_filename`, `section_status`, `target_source`, `clean_indication`, `clean_comparison`, `raw_findings`, `clean_findings`, `raw_impression`, `clean_impression`, `target_report_text`, sentence arrays, negated/uncertainty span arrays (with exact cue + clause), `findings_assertions`, `impression_assertions`, `study_assertions`, and retention flags.
- **`finding_assertions.csv`** — 483 × 22 structured assertion matrix (`AFFIRMED` / `NEGATED` / `UNCERTAIN` / `MIXED` / `NOT_MENTIONED`) suitable for multi-label abnormality classification evaluation & hallucination checking!
- **`cleaning_examples.{csv,md}`** — 20 curated real before/after cleaning & polarity examples.

---

## 6. Automated Verification Summary (`12 / 12 PASS`)

From [`outputs/verification_results.json`](outputs/verification_results.json):
- `paired_counts_and_jsonl_sync` (`483 = 339 + 72 + 72`) — **PASS**
- `excluded_study_16_absent` — **PASS**
- `zero_leakage_across_splits` (`pat=0, study=0, img=0`) — **PASS**
- `week02_split_sync` (`exact_match_483=True`) — **PASS**
- `negation_100pct_retained` (`483/483`) — **PASS**
- `uncertainty_100pct_retained` (`483/483`) — **PASS**
- `redaction_and_period_artifacts_cleaned` (`XXXX=0, angle=0, dup_dots=0`) — **PASS**
- `section_separation_and_targets` (`empty_targets=0, IMPRESSION_ONLY keeps findings empty`) — **PASS**
- `aligned_images_exist_on_disk` (`483/483`) — **PASS**
- `valid_assertion_taxonomy` (`483 rows × 22 concepts`) — **PASS**
- `cleaning_examples_exported` (`n=20`) — **PASS**
- `unit_clinical_polarity_regression` (`cardiomegaly=AFFIRMED, edema=NEGATED, effusion=NEGATED, nodule=UNCERTAIN, scarring=UNCERTAIN`) — **PASS**

---

## 7. Limitations & Handoff to Week 04

- **Rule-based Assertion Extractor:** The NegEx/CheXpert-inspired regex extractor is deterministic and transparent, but complex cross-sentence coreference or implicit phrasing (e.g., `"changes of"` vs `"no interval change"`, or unmapped rare terms) can still produce edge-case differences versus board-certified radiologist labels.
- **`No Indexing` MeSH Label Noise:** Studies labeled `No Indexing` in IU X-Ray may actually contain normal report text (e.g., Study `#39`, `#43`); Week 04 classifiers should audit or remap `No Indexing` rows carefully rather than treating them blindly as abnormal.
- **Clinical Disclaimer:** This research prototype processes de-identified IU X-Ray reports and is **not** intended for clinical decision-making without qualified radiologist review.
- **Recommended Week 04 Next Step:** Combine `week2jay/preprocessing.py` (`512×512 letterbox + percentile p1–p99 + train z-score`) with `week3jay/outputs/paired/paired_{train,val,test}.jsonl` and `finding_assertions.csv` to train baseline visual encoders / multi-label classifiers and evaluate both visual recognition and draft report grounding (including unsupported/omitted findings).
