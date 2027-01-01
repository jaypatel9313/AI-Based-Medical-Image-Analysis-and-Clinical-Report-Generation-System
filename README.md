# AI-Based Medical Image Analysis and Clinical Report Generation System

A structured, reproducible **Data Science & Machine Learning** project built on the **IU X-Ray (Indiana University Chest X-Ray)** dataset (`CXR - Frontal`, **483 valid paired studies**). All code is organized as self-contained, executed **Jupyter Notebooks (`.ipynb`)** inside a single GitHub-ready repository (no loose `.py` files).

> **Clinical Disclaimer:** This is an educational and research prototype trained on de-identified public chest radiographs. Outputs are **not** cleared for clinical diagnosis or patient care and require review by a qualified radiologist.

---

## Progress Summary (Weeks 01 – 03)

| Week | Focus | Primary Notebook | Key Verified Results | Verification |
|---|---|---|---|---|
| **Week 01** | Manifest & Data Integrity Audit | [`week_01/Week_01_Dataset_Audit.ipynb`](week_01/Week_01_Dataset_Audit.ipynb) | `937` images, `500` reports, `0` corrupt, `study_id=16` excluded → **`CXR - Frontal` (`n=483`)** selected | Audited |
| **Week 02** | Normalization, Resolution & Augmentation Comparison | [`week_02/Week_02_Image_Normalization_and_Comparison.ipynb`](week_02/Week_02_Image_Normalization_and_Comparison.ipynb) | **`512×512 letterbox`** (`SSIM 0.9680`, `PSNR 40.91 dB`, `1.000×` distortion) + **`p1–p99`** (`ρ=1.0000`) + train-only Z-score (`μ=0.5987, σ=0.2703`); flips blocked (`33.7%` L/R reports) | **11 / 11 PASS** |
| **Week 03** | Report Cleaning, Negation & Patient-Disjoint Paired Splits | [`week_03/Week_03_Report_Cleaning_and_Paired_Splits.ipynb`](week_03/Week_03_Report_Cleaning_and_Paired_Splits.ipynb) | **`0`** leftover redaction/period artifacts (`100%` cleanup), **`100%`** negation (`1,084/1,084`) & uncertainty (`201/201`) retained, `22` concept assertions, **`0/0/0`** split leakage | **12 / 12 PASS** |

---

## Repository Structure

```text
AI-Based Medical Image Analysis and Clinical Report Generation System/
├── .gitignore
├── README.md
├── requirements.txt
├── data/
│   ├── README.md
│   └── raw/
│       ├── indiana_projections.csv
│       └── indiana_reports.csv
├── week_01/
│   ├── Week_01_Dataset_Audit.ipynb
│   ├── README.md
│   └── outputs/
│       ├── audit_summary.{json,md}
│       ├── manifest_all.csv
│       ├── manifest_selected_modality.csv
│       ├── unmatched_records_audit.csv
│       ├── top15_findings_frontal.csv
│       └── figures/modality_and_top_findings.png
├── week_02/
│   ├── Week_02_Image_Normalization_and_Comparison.ipynb
│   ├── README.md
│   ├── week02_report.md
│   ├── preprocessing_config.json
│   └── outputs/
│       ├── normalization_stats.json
│       ├── verification_results.json
│       ├── grids/ (6 visual comparison grids)
│       ├── splits/ (train=339, val=72, test=72, full_split)
│       └── tables/ (orientation, resolution & intensity CSVs)
└── week_03/
    ├── Week_03_Report_Cleaning_and_Paired_Splits.ipynb
    ├── README.md
    ├── week03_report.md
    ├── cleaning_config.json
    └── outputs/
        ├── split_leakage_audit.json
        ├── verification_results.json
        ├── figures/ (3 audit charts)
        ├── paired/ (paired_{all,train,val,test}.{csv,jsonl}, finding_assertions.csv, cleaning_examples.{csv,md})
        └── tables/ (artifact, cue, concept, split, overlap & excluded audits)
```

---

## Quick Start

```bash
git clone <your-github-repo-url>
cd "AI-Based Medical Image Analysis and Clinical Report Generation System"
pip install -r requirements.txt
jupyter notebook
```

- **Weeks 01 & 03** run completely out of the box using the committed CSVs in `data/raw/`.
- **Week 02** renders all saved comparison tables, charts, and verification summaries out of the box; to execute live image loading assertions, place the 483 `CXR - Frontal` JPEGs in `data/images_frontal/` (see [`data/README.md`](data/README.md)).

---

## Key Reviewer Corrections Applied
- Converted **all** code from `.py` scripts to **executed, self-contained Jupyter Notebooks (`.ipynb`)** with inline tables, embedded plots, and Markdown analysis cells after every code cell.
- Consolidated **Weeks 01, 02, and 03** into one cleanly organized GitHub-ready repository with `.gitignore`, `requirements.txt`, and per-week READMEs.
- Polished the bottom report panel in `week_02/outputs/grids/orientation_safety_grid.png` so all text sits cleanly inside its frame.
- Documented the `No Indexing` MeSH label finding discovered in Week 03's cross-split duplicate text audit for Week 04 cleanup.

## Next Step — Week 04 Preview
Combine Week 02's `512×512 letterbox + p1–p99 + train Z-score` preprocessing with Week 03's `paired_{train,val,test}.jsonl` and `finding_assertions.csv` to train baseline abnormality classifiers, visual evidence overlays (Grad-CAM), and grounded draft report generators.
