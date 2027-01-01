# Week 02 — Image Normalization, Resolution Comparison & Conservative Augmentation

- **Notebook:** [`Week_02_Image_Normalization_and_Comparison.ipynb`](Week_02_Image_Normalization_and_Comparison.ipynb) (self-contained, executed `.ipynb` — zero `.py` files)
- **Report:** [`week02_report.md`](week02_report.md) | **Config:** [`preprocessing_config.json`](preprocessing_config.json)
- **Key Result:** Recommended **`512×512 letterbox`** (`SSIM 0.9680`, `PSNR 40.91 dB`, `1.000×` distortion) + content-masked **`percentile p1–p99`** (`ρ=1.0000`) + **train-only Z-score** (`μ=0.598660, σ=0.270283`); runtime safety guard blocks flips (`163/483 = 33.7%` paired reports cite explicit `left`/`right`).
- **Verification:** **11 / 11 PASS** (`outputs/verification_results.json`).
