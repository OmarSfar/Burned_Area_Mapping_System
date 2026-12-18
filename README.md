# Burned Area Mapping

Automated wildfire burned area mapping in Italy (2020–2025) using *GeoTessera* 128-dimensional satellite embeddings (10 m resolution), regional fire perimeters across 18 Italian regions, and *ESA WorldCover 10m v200* land cover data.

The project follows the KDD process across four main steps:
1. **Data Acquisition:** Extraction of $7 \times 7$ spatial patches ($70 \times 70\text{ m}$) with geometric sanitization, non-burnable land cover filtering, and two healthy sampling strategies (*dataset_v1.csv* with uniform background and *dataset_v2.csv* adding border hard negatives and previous-year burn checks).
2. **Data Exploration & PCA:** Data integrity checks, geographic and feature distribution analysis, correlation inspection, and dimensionality reduction via *RobustScaler* + *PCA* (47 components capturing $\ge 95\%$ variance).
3. **Modeling & Spatial CV:** Training and evaluation of three pixel-level baselines (*BurnedAreaLinear*, *BurnedAreaMLP* selected as Model A, *BurnedAreaMLP2Layers*) and three 7×7 *BurnedAreaCNN* variants (Models B–D) using *6-Fold Spatial Cross-Validation* across Italian macro-regions.
4. **Model Comparison & Demo:** Performance comparison across models and 2D reconstruction on real wildfire scenes.

---

## Project Structure

```text
IS-Project/
├── main.ipynb                 # Main interactive notebook (explanations, training, and plots)
├── is.py                      # CLI script for 2D inference demo on real wildfire scenes
├── is_interactive.py          # Interactive Matplotlib UI for threshold & border exploration
├── environment.yml            # Conda environment configuration
├── requirements.txt           # Pip dependencies with pinned package versions
├── script/                    # Modular Python scripts
├── data/                      # Extracted CSV datasets (dataset_v1.csv, dataset_v2.csv) and demo scenes
├── models/                    # Saved final model weights (.pth) and preprocessing objects (.joblib)
└── results/                   # Generated plots
```

---

## 1. Environment Setup

Create and activate the Conda environment from the project root:

```bash
conda env create -f environment.yml
conda activate is_project
```

Alternatively, install the pinned dependencies into a Python 3.12 virtual environment using `pip`:

```bash
pip install -r requirements.txt
```

---

## 2. Step-by-Step Execution in *main.ipynb* (Recommended)

The project is specifically designed to be executed step-by-step inside **main.ipynb**. The notebook includes:
- **Methodological Motivations:** Detailed explanations for every design choice, preprocessing step, and model architecture.
- **Pipeline & Training Cells:** Code cells to run data extraction, Data Analysis, PCA, and the 6-Fold Spatial Cross-Validation for Models A, B, C, and D.
- **Result Visualization Cells:** Dedicated cells that display all plots saved in *results/* without needing to re-run data extraction or model training.

To launch the notebook:

```bash
jupyter notebook main.ipynb
```
(Or open *main.ipynb* in VS Code / JupyterLab and select the *is_project* kernel).

### Notebook Configuration Tips
- **Select Dataset Version:** In **Section 0**, set `DATASET = "dataset_v2.csv"` (or `"dataset_v1.csv"`).
- **Skip / Run Data Extraction:** In **Section 1**, `RUN_EXTRACTION = False` uses the existing CSV in `data/`. Set `RUN_EXTRACTION = True` only if you want to regenerate the dataset from scratch.
- **View Saved Plots Only:** After running the setup cell in **Section 0**, you can directly run the visualization cells to inspect all results immediately.
