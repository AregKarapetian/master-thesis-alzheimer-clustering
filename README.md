# Master Thesis — Clustering Alzheimer's patients from brain MRI and clinical data

Unsupervised clustering of the [OASIS-1 cross-sectional dataset](https://www.oasis-brains.org/).
Each patient is described by HOG features of five MRI images (reduced with PCA) and by clinical
variables. Patients are clustered with robust mixed-type distances (robust Mahalanobis, Generalised
Gower and Related Metric Scaling, combined by blocks) and k-medoids, and with k-means as a
comparison.

---

## Main questions

What structure does each clustering method recover in the same patients, and do the images add clinical
information? Every configuration is evaluated with the Pairwise Separability Index (PSI): how clearly the clusters
differ on the interpretation variables (|Cliff's δ| for Age, MMSE, nWBV, eTIV, Education, SES and CDR; the Total
Variation Distance for sex). The PSI is computed on three validation sets: all eight variables, severity (Age,
MMSE, nWBV, CDR) and sociodemographic (Education, SES).

All configurations use the same 216 patients (complete clinical data and all five image types, no imputation)
and are fitted for k = 2 to 5. There are 23 configurations: three feature spaces (clinical, images, images +
clinical, with or without CDR), each fitted with G-Gower, RelMS and k-means. In the k-medoids configurations the
clinical quantitative block (Age, MMSE, eTIV, nWBV, plus CDR where indicated) uses robust Mahalanobis distance, or
Euclidean distance on median/MAD-standardised variables in the `-z` versions; Education, SES and sex form a
multiclass block (Hamming), and each image type is its own block (Euclidean).

For each validation set a fixed rule chooses one final configuration and its k: the highest PSI over all
configurations and all k, where values less than 0.02 apart count as tied and the smaller k is then taken.

| Validation set | Final configuration | PSI | 95% interval | Stability (mean ARI) |
|---|---|---|---|---|
| all eight variables | C1-b (clinical, k-means), k = 5 | 0.54 | [0.49, 0.56] | 0.67 |
| severity | C2-b (clinical + CDR, k-means), k = 2 | 0.72 | [0.70, 0.77] | 0.79 |
| sociodemographic | C1-R (clinical, RelMS), k = 5 | 0.78 | [0.68, 0.80] | 0.48 |

Intervals and stability come from 30 subsamples of 80% of the patients, refitted for every configuration.

In short: different methods show different views of the same patients. k-means separates them mainly by severity
(age, cognition, brain atrophy), RelMS and G-Gower by education and socioeconomic status. On their own the images
contain the ageing/atrophy axis, which G-Gower recovers and k-means does not; added to the clinical variables
they change little.

---

## Repository structure

```
├── requirements.txt        package versions
├── src/                    shared code, used by every analysis notebook
│   ├── setup.ipynb             loads the notebooks below, in this order
│   ├── config.ipynb            settings, validation sets and the 23 configurations
│   ├── data_utils.ipynb        the 216 patients; matrix and blocks of each configuration
│   ├── psi.ipynb               Pairwise Separability Index
│   ├── clustering_utils.ipynb  fitting a configuration; refits on subsamples
│   ├── evaluation_utils.ipynb  PSI tables, the selection rule, profile tables
│   └── plot_utils.ipynb        figures
├── analysis/               the analysis, one notebook per question
│   ├── 00_project_guide           how the code is organised, with small examples
│   ├── 01_choose_k                PSI of every configuration and k; selection of the final configurations
│   ├── 02_compare_configurations  per-variable PSI and profiles of every configuration
│   ├── 03_final_configurations    the final configurations in detail, and compared
│   ├── 04_stability               stability and PSI intervals from subsamples
│   ├── 05_secondary_results       silhouette and agreement with CDR
│   ├── 06_images                  what the image features add; number of components
│   ├── 07_before_after            comparison with the previous method
│   └── 09_results                 summary of all results, including 2-D and 3-D cluster maps
├── results/                figures and tables, one folder per analysis notebook
├── results_v1/             backup of the first revised version (Education and SES as quantitative,
│                           sex not used to build the clusters)
└── notebooks/              data pipeline (HOG features, PCA) and the earlier experiments
```

The best place to start is `analysis/09_results.ipynb`, which collects the main tables and figures.

The code is written as notebooks. The `src/` notebooks only define settings and functions; every
analysis notebook loads them with its first line, `%run -i ../src/setup.ipynb`, so all analyses use
the same code and the same settings.

### Earlier work

`notebooks/` contains the data pipeline (`01_data_pipeline/`: HOG extraction, PCA per image type)
and the experiments that came before the current analysis (`02_final_results/`,
`03_other_experiments/`, `04_alternative_approaches/`). Those earlier experiments compared the
clusters with CDR (ARI/NMI) and used an unscaled clinical block in which head size (eTIV) dominated
the distance; notebook `analysis/07_before_after` compares that method with the current one.

---

## How to run

1. Create a virtual environment with Python 3.12 and install the packages:
   ```
   python -m venv .venv
   .venv\Scripts\activate          (Windows)    or    source .venv/bin/activate
   pip install --no-deps -r requirements.txt
   python -m ipykernel install --user --name thesis-venv --display-name "Python (thesis .venv)"
   ```
   `--no-deps` is needed because `db-robust-clust` declares `scikit-learn-extra` as a dependency,
   which it never imports and which does not build on Windows without C++ Build Tools.
2. Put the clinical spreadsheet in `notebooks/01_data_pipeline/` (see **Data** below).
3. Open the notebooks in `analysis/` with the kernel *Python (thesis .venv)* and run them in order.
   Notebook 01 fits every configuration for every k and chooses the final configurations; notebook
   04 computes the stability and the PSI intervals, which notebook 03 reads. Notebook 09 collects the
   results of 01–07 (and redraws the cluster maps), so run it last.

---

## Data

Raw MRI images are from the [OASIS-1 dataset](https://www.oasis-brains.org/) and are **not
included** in this repository, as required by the OASIS Data Use Agreement. The clinical
spreadsheet (`oasis_cross-sectional*.xlsx`) is also excluded, because it contains patient-level data,
and so is the raw HOG feature file (`raw_hog_features_per_image.csv`, over 150 MB), which is only
needed for notebook 06.

The derived PCA features (`notebooks/01_data_pipeline/pca_*.csv`) are included. To rebuild everything
from the raw data, download OASIS-1, put the `OAS1_xxxx/` patient folders in the project root and the
clinical spreadsheet in `notebooks/01_data_pipeline/`, and run the notebooks of
`notebooks/01_data_pipeline/` in order.

---

## References

Pairwise Separability Index and clustering approach: https://hdl.handle.net/10016/51001

Marcus, D.S., Wang, T.H., Parker, J., Csernansky, J.G., Morris, J.C., Buckner, R.L. (2007).
*Open Access Series of Imaging Studies (OASIS): Cross-sectional MRI data in young, middle aged,
nondemented, and demented older adults.* Journal of Cognitive Neuroscience, 19(9), 1498–1507.
