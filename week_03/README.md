# Week 03 — Report Cleaning, Negation Preservation & Patient-Disjoint Paired Splits

- **Notebook:** [`Week_03_Report_Cleaning_and_Paired_Splits.ipynb`](Week_03_Report_Cleaning_and_Paired_Splits.ipynb) (self-contained, executed `.ipynb` — zero `.py` files)
- **Report:** [`week03_report.md`](week03_report.md) | **Config:** [`cleaning_config.json`](cleaning_config.json)
- **Key Result:** **100.0%** formatting/redaction artifact elimination (`XXXX/angle/dots/spaces → 0`), **100.0%** negation (`1,084/1,084`) and uncertainty (`201/201`) retention, strict `findings`/`impression` separation, `22`-concept assertion polarity table, and zero patient/study/image leakage across `train=339 / val=72 / test=72`.
- **Verification:** **12 / 12 PASS** (`outputs/verification_results.json`).
