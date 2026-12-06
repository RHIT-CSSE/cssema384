# Lab03 data dictionary

Source: [UCI Breast Cancer Wisconsin (Original)](https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original).
Wolberg, W. (1992). Breast Cancer Wisconsin (Original). UCI Machine Learning Repository. https://doi.org/10.24432/C5HP4Z. License: CC BY 4.0.

This is real historical data, not synthetic data. Each of the 699 rows is a recorded breast-cell sample. Do not assume each row is a different person. The nine measurements are ordered integer scores from 1 to 10, not physical units. Higher scores indicate higher recorded ratings of that feature, not a probability of cancer. This lab studies data preparation, not diagnosis.

| Column | Meaning | Values / units |
|---|---|---|
| `sample_code` | Source sample identifier; may repeat | ID, not a measurement |
| `clump_thickness` | Rating of cell-clump thickness | Integer score 1–10 |
| `cell_size_uniformity` | Rating of variation in cell size | Integer score 1–10 |
| `cell_shape_uniformity` | Rating of variation in cell shape | Integer score 1–10 |
| `marginal_adhesion` | Rating of adhesion at cell margins | Integer score 1–10 |
| `epithelial_cell_size` | Rating of single epithelial cell size | Integer score 1–10 |
| `bare_nuclei` | Rating of bare nuclei | Integer score 1–10, or `?` |
| `bland_chromatin` | Rating of chromatin appearance | Integer score 1–10 |
| `normal_nucleoli` | Rating of nucleoli appearance | Integer score 1–10 |
| `mitoses` | Rating of cell division | Integer score 1–10 |
| `class` | Recorded diagnosis category | 2 = benign, 4 = malignant; category, not a measurement |

`?` means missing, not zero. The source does not tell us why those entries are missing. Read it with `na_values="?"`; pandas then stores missing entries as NaN. No records or values were removed or changed: the course CSV adds the headers above to the source rows in their original order. Identical scores and repeated IDs alone do not justify deleting samples.

Source file: https://archive.ics.uci.edu/ml/machine-learning-databases/breast-cancer-wisconsin/breast-cancer-wisconsin.data

Source file SHA-256: `402c585309c399237740f635ef9919dc512cca12cbeb20de5e563a4593f22b64`

The notebook keeps the raw table unchanged. Its separate imputed copy records which values were filled. Do not use `sample_code` or `class` to calculate outlier bounds.
