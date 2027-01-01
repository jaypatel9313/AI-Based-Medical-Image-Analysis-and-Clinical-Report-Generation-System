# Week 01 — Image–Report Manifest & Data Integrity Audit

- **Notebook:** [`Week_01_Dataset_Audit.ipynb`](Week_01_Dataset_Audit.ipynb) (executed with inline outputs & charts)
- **Key Result:** Audited `937` projection rows / `500` clinical reports; zero corrupt images or duplicate IDs; excluded `study_id=16` (missing text); selected **`CXR - Frontal` (`483` valid paired studies)**.
- **Outputs:** `outputs/audit_summary.{json,md}`, `outputs/manifest_all.csv`, `outputs/manifest_selected_modality.csv`, `outputs/unmatched_records_audit.csv`, `outputs/top15_findings_frontal.csv`, `outputs/figures/modality_and_top_findings.png`.
