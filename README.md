# Burned Area Mapping Across Italy (2020–2025)

Automated wildfire burned area mapping across 18 Italian regions using *GeoTessera* 128-dimensional satellite embeddings (10 m resolution), historical regional fire perimeters, and *ESA WorldCover 10m v200* land cover data.

The project was developed for the **Intelligent Systems** course (M.Sc. in Computer Engineering, University of Pisa) and follows the end-to-end KDD process across four main steps:

1. **Data Acquisition:** Extraction of 200,000 non-overlapping $7 \times 7$ spatial patches ($70 \times 70\text{ m}$ footprint, 9.8M pixels) with a $\ge 72\text{ m}$ spatial deconfliction buffer, non-burnable land cover masking, and two healthy sampling strategies (`v1` with random background negatives and `v2` adding 25% border hard negatives within a 15–45 m perimeter ring).
2. **Data Exploration & PCA:** Data integrity checks, Pearson correlation and Mutual Information non-linearity analysis, *RobustScaler* standardization, and dimensionality reduction via *PCA* ($k = 47$ components capturing $\ge 95\%$ of total variance).
3. **Modeling & Spatial CV:** Evaluation of three pixel-level baselines (*BurnedAreaLinear*, *BurnedAreaMLP* as Model A, and *BurnedAreaMLP2Layers*) against three $7 \times 7$ *BurnedAreaCNN* variants (Models B–D) under *6-Fold Spatial Cross-Validation* across Italian macro-regions.
4. **Operational Inference & Demo:** Sliding-window 2D reconstruction and threshold tuning on unseen small, medium, and large wildfire scenes, showing that border hard-negative mining suppresses perimeter false-positive halos.

---

## Repository Contents

This repository currently hosts the documentation and presentation materials for the project:

```text
.
├── README.md                          # Project overview and summary of results
├── paper_Burned_Area_Mapping.pdf      # Full IEEE-format technical paper
└── presentation.pdf                   # Project presentation slides
```

---

## Key Results (6-Fold Spatial Cross-Validation)

| Dataset | Model | Params | Accuracy (%) | F1-Score | ROC-AUC |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **v1** (Random Neg.) | Model A — MLP 1-Layer (PCA 47 + 4 LC) | 3,521 | 84.96 ± 3.02 | 0.8395 | 0.9197 |
| **v1** (Random Neg.) | Model B — CNN 7×7 (PCA 47 + 4 LC) | 119,169 | 89.24 ± 2.32 | 0.8868 | 0.9469 |
| **v1** (Random Neg.) | Model C — CNN 7×7 (PCA 47 + Weighted) | 119,169 | 89.04 ± 2.25 | 0.8861 | 0.9454 |
| **v1** (Random Neg.) | **Model D — CNN 7×7 (All 128 Feat.)** | 121,761 | **90.26 ± 2.51** | **0.8985** | **0.9546** |
| **v2** (Hard Neg.) | Model A — MLP 1-Layer (PCA 47 + 4 LC) | 3,521 | 83.35 ± 3.16 | 0.8230 | 0.9018 |
| **v2** (Hard Neg.) | Model B — CNN 7×7 (PCA 47 + 4 LC) | 119,169 | 84.97 ± 2.54 | 0.8425 | 0.9156 |
| **v2** (Hard Neg.) | Model C — CNN 7×7 (PCA 47 + Weighted) | 119,169 | 84.06 ± 2.72 | 0.8356 | 0.9073 |
| **v2** (Hard Neg.) | **Model D — CNN 7×7 (All 128 Feat.)** | 121,761 | **85.54 ± 2.54** | **0.8521** | **0.9221** |

*For complete ablation studies, per-land-cover error analysis, and unseen wildfire scene metrics, please refer to the paper PDF.*

---

## Source Code Availability

The full source code (data extraction pipeline, Jupyter notebook, PyTorch training/evaluation scripts, and interactive inference demo) is **not publicly uploaded at this time**, but is **available upon request**.

If you would like access to the codebase or have questions about the methodology, feel free to reach out:

* **Omar Tomas Sfar** — `o.sfar@studenti.unipi.it`
* **Amedeo Meschini** — `a.meschini@studenti.unipi.it`

*(Dept. of Information Engineering, University of Pisa)*
