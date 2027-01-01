# Week 02 Report — Image Normalization, Resolution & Augmentation Comparison

**Project:** AI-Based Medical Image Analysis and Clinical Report Generation System  
**Week:** Week 02 — *Normalize images and compare resolution and augmentation settings without altering diagnostic features*  
**Dataset:** IU X-Ray (Indiana University Chest X-Ray), **Week 01 Selected Modality:** `CXR - Frontal`  
**Valid Paired Cohort:** **483 unique studies / 483 unique patients** (186 Normal / 297 Abnormal; `study_id=16` excluded per Week 01 audit: `REPORT_MISSING_CLINICAL_TEXT`)

---

## 1. Executive Summary & Recommended Pipeline

Based on quantitative benchmarking across all **483 real `CXR - Frontal` radiographs** (~5 MP native resolution, mixed landscape/square/portrait aspect ratios) and visual inspection of six diagnostic sample grids, the recommended Week 03+ preprocessing configuration is:

| Parameter | Recommended Setting | Rationale |
|---|---|---|
| **Target Resolution** | **`512 × 512`** | +0.039 SSIM, +4.68 dB PSNR, +43% edge retention, +27% high-frequency FFT energy retention vs `224 × 224` |
| **Geometric Resize Mode** | **Aspect-ratio-preserving `letterbox`** (`bicubic`, black pad `0.0`) | Zero cardiac/thoracic distortion (`1.00×` vs up to `1.41×` distortion with `stretch`) |
| **Intensity Transform** | **Content-masked Percentile Windowing (`p1–p99`)** | Suppresses extreme lead-marker/border outliers while preserving `0.999998` Spearman radiodensity rank correlation |
| **Standardization** | **Train-only Z-score** (`μ = 0.598660`, `σ = 0.270283`) | Fit strictly on the 339 training images (79.5M content pixels); zero val/test leakage |
| **Output Channels** | `3` (replicated grayscale RGB, `float32`, shape `(3, 512, 512)`) | Drop-in compatibility with pretrained CNN/ViT/CheXNet encoders |
| **Anatomical Orientation** | **EXIF-safe, NO horizontal flip, NO vertical flip** | Preserves cardiac/lung laterality; `163/483 (33.7%)` reports explicitly cite `left`/`right` |
| **Train-Only Augmentation** | Conservative affine (`±3°`, scale `0.97–1.03`, shift `±2%`) + mild gamma/BC (`γ ∈ [0.90, 1.10]`, `±8%` BC) | Seeded & deterministic per epoch; strictly disabled on `val` and `test` |

---

## 2. Dataset Audit & Patient-Level Stratified Splits

### Native Image Characteristics (`n = 483`)
- **Color Mode:** 100% single-channel grayscale (`L`, 483/483).
- **EXIF Orientation Tag (274):** Absent (`None`) on all 483 files; safe `ImageOps.exif_transpose()` remains enabled in the loader for future external uploads.
- **Exact Duplicate Check (SHA-256):** **0** exact duplicate image files.
- **Top Native Resolutions:** `2496×2048` (132), `2048×2048` (100), `2048×2496` (56), `2494×2048` (31), `2051×2048` (18), `2474×2048` (10).
- **Aspect Ratio (`W / H`):** min `0.7668`, median `1.0015`, max `1.4116`.
  - Landscape (`> 1.05`): **205 images (42.4%)**
  - Square (`0.95–1.05`): **188 images (38.9%)**
  - Portrait (`< 0.95`): **90 images (18.6%)**
  - *Clinical implication:* **61.1% of frontal CXRs are non-square**, so direct `stretch` resizing visibly distorts the cardiothoracic ratio (up to **1.41×**!). Aspect-ratio-preserving `letterbox` padding keeps distortion at exactly **1.000×**.

### Stratified Patient-Level Splits (`seed = 42`, Zero Leakage)
Each patient appears in **exactly one split**, stratified on `(is_normal, primary_finding_bucket)` to balance rare and critical pathologies across splits:

| Split | Total Studies | Normal | Abnormal | Abnormal % | Cardiomegaly | Pleural Effusion | Opacity | Atelectasis | Calc. Granuloma |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Train** | 339 | 130 | 209 | 61.7% | 18 | 16 | 21 | 17 | 16 |
| **Val** | 72 | 28 | 44 | 61.1% | 4 | 3 | 4 | 4 | 3 |
| **Test** | 72 | 28 | 44 | 61.1% | 4 | 4 | 5 | 3 | 4 |
| **Total** | **483** | **186** | **297** | **61.5%** | **26** | **23** | **30** | **24** | **23** |

*Note:* The top-bucket table assigns each abnormal study to one primary priority bucket for stratification; multi-label counts remain higher (e.g., 31 total cardiomegaly mentions).

---

## 3. Resolution Comparison: `224 × 224` vs `512 × 512`

All 483 images were benchmarked against an aspect-ratio-preserving 1024 px `LANCZOS` canonical reference (to measure diagnostic detail retention fairly across native aspect ratios):

| Setting | Mean SSIM | SSIM Std | Mean PSNR (dB) | Mean MAE | Aspect Distortion (mean / max) | Sobel Edge Retention | Laplacian Var Retention | High-Freq FFT Energy | Batch-16 RGB FP32 Mem |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `224×224 stretch` | 0.9323 | 0.0193 | 36.49 | 0.00831 | 1.130 / **1.412** | 0.413 | 0.424 | 0.548 | 9.19 MB |
| `224×224 letterbox` | 0.9289 | 0.0199 | 36.23 | 0.00855 | **1.000 / 1.000** | 0.404 | 0.422 | 0.545 | 9.19 MB |
| `512×512 stretch` | 0.9704 | 0.0103 | 41.33 | 0.00511 | 1.130 / **1.412** | 0.600 | 0.499 | 0.711 | 48.00 MB |
| **`512×512 letterbox` ✓** | **0.9680** | **0.0110** | **40.91** | **0.00535** | **1.000 / 1.000** | **0.580** | **0.488** | **0.692** | 48.00 MB |

**Key Findings:**
- Upgrading from `224×224` to `512×512` (letterbox) improves **SSIM by +0.0391** (`0.9289 → 0.9680`), **PSNR by +4.68 dB** (`36.23 → 40.91 dB`), reduces **MAE by 37.4%**, boosts **Sobel edge retention by +43.5%**, and retains **+27.1% more high-frequency lung texture energy**.
- Visually (see [`resolution_comparison_grid.png`](outputs/grids/resolution_comparison_grid.png)), `224×224` blurs fine interstitial markings, vascular lines, and small calcified granulomas, while `512×512` keeps costophrenic angles, pleural margins, and cardiomediastinal borders crisp.
- **Why `letterbox` over `stretch`?** The slight nominal SSIM gap (`0.0024`) comes purely from reduced active pixel area due to padding, whereas `stretch` introduces up to **41.2% aspect-ratio distortion**, artificially widening or narrowing the cardiac silhouette (directly impacting *cardiomegaly* assessment).
- **Trade-off note:** Batch-16 RGB `float32` memory rises from `9.19 MB` to `48.00 MB` (5.2×), easily manageable on modern GPUs and mitigable with mixed precision (`fp16` / `bf16`). `224×224` remains available in the loader strictly for fast smoke tests / ablation baselines.

---

## 4. Conservative Intensity Transform Comparison

Evaluated on **content pixels only** (excluding letterbox padding) across all **483 images** at `512×512`:

| Transform | Policy Status | Mean | Std | Entropy (bits) | SSIM vs Raw | Pearson `r` | Spearman `ρ` | Edge Amp Ratio | Clipped 0% | Clipped 1% |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `raw_unit` `[0, 1]` | `ALLOW_BASELINE` | 0.6204 | 0.2301 | 7.516 | 1.0000 | 1.0000 | 1.0000 | 1.000× | 0.78% | 0.11% |
| **`percentile_p1_p99` ✓** | **`RECOMMENDED`** | **0.6010** | **0.2581** | **7.468** | **0.9606** | **0.9999** | **1.0000** | **1.131×** | 2.67% | 1.17% |
| `clahe_conservative_1.5` | `ALLOW_OPTIONAL` | 0.5763 | 0.2584 | 7.736 | 0.8719 | 0.9724 | 0.9706 | 1.732× | 0.00% | 1.17% |
| `gamma0.92_bc_conservative` | `ALLOW_TRAIN_AUG` | 0.6608 | 0.2644 | 7.073 | 0.9559 | 0.9980 | 0.9993 | 1.109× | 0.07% | **9.45%** |
| `clahe_aggressive_5.0` | **`REJECTED`** | 0.5361 | 0.2561 | 7.811 | **0.6703** | **0.8712** | **0.8684** | **2.659×** | 0.00% | 1.17% |

**Key Findings:**
- **`percentile_p1_p99` (Recommended)** keeps **SSIM = 0.9606**, **Pearson `r` = 0.9999**, and **Spearman `ρ` = 0.999998**, guaranteeing virtually exact radiodensity monotonicity (air < soft tissue < bone ordering preserved) while gently normalizing exposure contrast (`+12%` dynamic std) and suppressing burned-in border/lead-marker extremes.
- **Conservative CLAHE (`clipLimit=1.5, 8×8`)** can be tested as a controlled Week 03 ablation (`SSIM=0.872`, `ρ=0.971`), though its `1.73×` edge amplification warrants checking against false-positive interstitial opacity predictions.
- **Aggressive CLAHE (`clipLimit=5.0`, REJECTED counter-example)** severely degrades structural fidelity (`SSIM=0.670`, `ρ=0.868`) and amplifies edges/noise by **`2.66×`**, visually creating fake reticular/interstitial lung markings (see [`intensity_transforms_grid.png`](outputs/grids/intensity_transforms_grid.png)).
- **Highlight Clipping Observation on `gamma=0.92 + BC`:** Stacking `gamma=0.92` *plus* `+0.04` brightness *plus* `1.06` contrast clips **`9.45%`** of bright pixels at `1.0` (visible as a spike in [`intensity_histograms_grid.png`](outputs/grids/intensity_histograms_grid.png)). Accordingly, our loader applies train-time jitter with symmetric zero-centered bounds (`±0.08` brightness, `±0.08` contrast, `γ ∈ [0.90, 1.10]`), and we recommend testing an even tighter `±4%` / `γ ∈ [0.95, 1.05]` range if bright soft-tissue/bone details matter during Week 03 training.
- **Train-Only Standardization Stats (`outputs/normalization_stats.json`):**
  - Raw `512×512` (content pixels, `n=339` train): `mean = 0.618359`, `std = 0.246169`, `p01 = 0.003922`, `p50 = 0.658824`, `p99 = 0.980392`.
  - Percentile `p1–p99` at `512×512` (content pixels, `n=339` train): **`mean = 0.598660`, `std = 0.270283`**, `p50 = 0.643243`.
  - Percentile `p1–p99` at `224×224` (content pixels, `n=339` train): `mean = 0.599505`, `std = 0.270293`.

---

## 5. Anatomical Orientation Preservation & Clinical Report Laterality Audit

Scanning all **483 paired IU X-Ray clinical reports** (`findings` + `impression`) proves why naive computer-vision augmentations are clinically unsafe for chest radiographs:

| Anatomical Reference in Paired Report | Studies Mentioning | % of Cohort | Impact of Forbidden Transform |
|---|---:|---:|---|
| Explicit **`left`** | 98 | 20.3% | **Horizontal flip contradicts report** |
| Explicit **`right`** | 110 | 22.8% | **Horizontal flip contradicts report** |
| **Either `left` or `right`** | **163** | **33.7%** | **1 in 3 reports corrupted by h-flip!** |
| **`bilateral`** | 29 | 6.0% | Orientation-sensitive context |
| **`apex` / `apical`** | 27 | 5.6% | **Vertical flip / top crop hides apical scarring/lesions** |
| **`costophrenic`** | 15 | 3.1% | **Aggressive crop hides pleural effusion blunting** |
| **`cardiac` / `heart`** | 455 | 94.2% | **Horizontal flip mimics dextrocardia!** |

Additionally, our pixel asymmetry check (`imgRight − imgLeft` mean intensity) is centered near `0.0012 ± 0.0542`, and `EXIF orientation` tags are absent across all 483 files. The loader enforces a **runtime safety guard**: setting `allow_horizontal_flip=True` or `allow_vertical_flip=True` immediately raises a `ValueError`.

---

## 6. Reproducible Loader & Automated Verification

All preprocessing parameters are frozen in [`preprocessing_config.json`](preprocessing_config.json) and consumed by [`preprocessing.py`](preprocessing.py) (`PreprocessingConfig`, `CXRPreprocessor`, `IUxRayFrontalLoader`). Portable filename resolution maps legacy Week 01 Windows paths (`C:\Users\Acer\...`) to any local `images_dir`.

[`verify_loader.py`](verify_loader.py) passed **11 / 11 automated checks** ([`verification_results.json`](outputs/verification_results.json)):

| Check | Result | Detail |
|---|---|---|
| `config_and_orientation_policy` | **PASS** | `seed=42`, resolutions `(224, 512)`, `hflip=False`, `vflip=False` |
| `split_zero_patient_leakage` | **PASS** | `train=339, val=72, test=72`, all pairwise overlaps = `0` |
| `excluded_flagged_study_absent` | **PASS** | `study_id=16` (`REPORT_MISSING_CLINICAL_TEXT`) absent from all splits |
| `loader_determinism_res_224` | **PASS** | `shape=(3, 224, 224)`, `float32`, finite, `max_abs_diff=0.0` |
| `loader_determinism_res_512` | **PASS** | `shape=(3, 512, 512)`, `float32`, finite, `max_abs_diff=0.0` |
| `all_images_resolve_on_disk` | **PASS** | `483 / 483` resolved, `0` missing |
| `seeded_augmentation_reproducibility` | **PASS** | Identical for same `(seed, epoch)`; varied across epochs |
| `orientation_safety_guard_blocks_flip` | **PASS** | Raises `ValueError` when flips are enabled |
| `batch_iterator_check` | **PASS** | `batch_shape=(8, 3, 512, 512)`, `float32`, all finite |
| `train_only_normalization_stats_synced` | **PASS** | `mean=0.59866, std=0.27028` matched `train_only` stats |
| `val_test_augmentation_strictly_disabled` | **PASS** | Val loader ignored `enable_augmentation=True` |

---

## 7. Generated Visual Evidence Grids

1. [`outputs/grids/resolution_comparison_grid.png`](outputs/grids/resolution_comparison_grid.png) — 6 clinical cases (`Normal`, `Cardiomegaly`, `Opacity`, `Pleural Effusion`, `Calcified Granuloma`, `Atelectasis`): Native vs `224×224` vs `512×512` letterbox, zoomed diagnostic ROI insets, and reconstruction absolute error heatmaps.
2. [`outputs/grids/intensity_transforms_grid.png`](outputs/grids/intensity_transforms_grid.png) — Raw vs Percentile `p1–p99` vs Train Z-Score vs Conservative CLAHE `1.5` vs Gamma/BC vs Rejected Aggressive CLAHE `5.0`.
3. [`outputs/grids/intensity_histograms_grid.png`](outputs/grids/intensity_histograms_grid.png) — Pooled transform histograms, train-only Z-score density vs `N(0,1)`, and Train/Val/Test raw distribution alignment check.
4. [`outputs/grids/orientation_safety_grid.png`](outputs/grids/orientation_safety_grid.png) — `ALLOWED` vs `FORBIDDEN` transforms on Study `#4` with explicit paired clinical report laterality counts across all 483 studies.
5. [`outputs/grids/train_augmentation_samples_grid.png`](outputs/grids/train_augmentation_samples_grid.png) — Deterministic eval view vs 4 seeded conservative train augmentation epochs with exact parameter overlays.
6. [`outputs/grids/dataset_overview_and_metrics.png`](outputs/grids/dataset_overview_and_metrics.png) — Native resolution counts, split class balance, SSIM/PSNR bar charts, and edge/high-frequency detail retention.

---

## 8. Limitations & Handoff to Week 03

- **Scope & Clinical Safety:** This is a research/educational preprocessing prototype using de-identified IU X-Ray JPEG images (8-bit lossy compressed, not raw 12–16-bit DICOM). Outputs are **not** cleared for clinical diagnosis and require qualified radiologist review.
- **No Pre-computed Hard-Inverted Check:** While EXIF tags are checked and `lr_intensity_diff` is audited, extreme cardiac dextrocardia cases or rare mislabeled PA/AP views still require model/visual QA rather than simple pixel heuristics alone.
- **Pure-NumPy CLAHE Note:** OpenCV (`cv2`) was not installed in this environment, so `preprocessing.py` implements authentic Zuiderveld (1994) tile-based bilinear CLAHE in pure NumPy (automatically delegates to `cv2.createCLAHE` if OpenCV is installed).
- **Recommended Week 03 Next Step:** Train baseline multi-label abnormality classifiers (e.g., `DenseNet-121` / `ResNet-50`) using `IUxRayFrontalLoader` at `512×512 letterbox + percentile_p1_p99 + train_zscore`, and run a controlled ablation comparing `224×224` vs `512×512` and `no-CLAHE` vs `CLAHE 1.5`.
