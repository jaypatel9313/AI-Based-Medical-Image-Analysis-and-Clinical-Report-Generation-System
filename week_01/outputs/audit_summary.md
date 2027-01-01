# Image-Report Manifest & Data Integrity Audit

- **Dataset Root**: `C:\Users\Acer\.gemini\antigravity\scratch\cxr_manifest_audit\sample_500_iu_xray`
- **Selected Supported Modality**: `CXR - Frontal`
- **Minimum Paired Threshold**: `300`

## Record Completeness & Unmatched Audit

| Metric | Count |
|---|---:|
| Total images on disk | 937 |
| Total projection rows | 937 |
| Total report rows | 500 |
| Valid paired image-report records | 935 |
| Unmatched / flagged records total | 2 |
| Images on disk without projection row | 0 |
| Projection rows missing image file | 0 |
| Corrupt or unreadable images | 0 |
| Projection rows without report | 0 |
| Reports without matching images | 0 |
| Paired records missing clinical text | 2 |
| Paired records missing finding labels | 0 |
| Duplicate projection filenames | 0 |
| Duplicate report study IDs | 0 |

## Modality Adequacy Breakdown

| Modality | Total Rows | Valid Paired | Unique Studies | Label Coverage | Normal / Abnormal | Status |
|---|---:|---:|---:|---:|---:|---|
| CXR - Frontal | 484 | 483 | 483 | 100.0% | 186 / 297 | `SELECTED_SUPPORTED_MODALITY` |
| CXR - Lateral | 453 | 452 | 452 | 100.0% | 175 / 277 | `ELIGIBLE` |

## Top Clinical Finding Labels (Selected Modality)

| Finding Label | Count |
|---|---:|
| normal | 186 |
| lung | 56 |
| opacity | 52 |
| calcinosis | 37 |
| pulmonary atelectasis | 33 |
| calcified granuloma | 32 |
| cardiomegaly | 31 |
| thoracic vertebrae | 29 |
| spine | 26 |
| markings | 25 |
| pleural effusion | 23 |
| diaphragm | 20 |
| cicatrix | 17 |
| aorta | 17 |
| density | 16 |
