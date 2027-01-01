# Data Directory

- `raw/indiana_projections.csv` and `raw/indiana_reports.csv` (small metadata CSVs, committed in Git) support running all Week 01 and Week 03 notebooks out of the box.
- **Raw radiograph JPEGs (`483` `CXR - Frontal` files, ~154.75 MB)** are intentionally excluded from Git via `.gitignore` to keep the repository lightweight.
- To re-run live pixel-level image loading in `week_02/Week_02_Image_Normalization_and_Comparison.ipynb`, place the normalized IU X-Ray frontal JPEGs from your source dataset inside `data/images_frontal/`.
- **Privacy note:** IU X-Ray is a de-identified public academic dataset.
