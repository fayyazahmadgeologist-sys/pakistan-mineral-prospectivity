# pakistan-mineral-prospectivity (`pakprospect`)

Open-source code for the paper

> Ahmad, F., Hilal, S., Shah, I.U. *Does satellite evidence add predictive value to mineral prospectivity mapping?
> A spatially benchmarked comparison of porphyry copper and chromite-host ultramafic rocks in Pakistan.*
> Submitted to *Computers & Geosciences*.

The repository contains (i) a small, reusable Python package, **`pakprospect`**, that implements the spatial
benchmarks proposed in the paper, and (ii) the scripts that rebuild every number, table and figure of the paper
from open data. Nothing requires a login, API key or commercial software.

| Item | Value |
|---|---|
| Name of the code/library | `pakprospect` (repository `pakistan-mineral-prospectivity`), version 1.0.0 |
| Developers / contact | Fayyaz Ahmad, Shah Hilal, Ikram Ullah Shah — Department of Chemical Engineering, PIEAS, Nilore, Islamabad 45650, Pakistan — fayyazahmadgeologist@gmail.com |
| Year first available | 2026 |
| Hardware | any 64-bit PC; tested on 4 CPU cores, 16 GB RAM, no GPU; ~6 GB free disk for the full reproduction |
| Operating systems | Windows 10/11, Linux, macOS |
| Program language | Python 3.11 (Google Earth Engine JavaScript for the optional cloud version in `gee/`) |
| Software required | open-source Python packages listed in `requirements.txt` / `environment.yml` |
| Program size | ~190 kB of source code and documentation (31 files) plus 0.28 MB of example data |
| License | MIT |

## 1. What the package does

`pakprospect.validation` provides model-agnostic tools for presence–background prospectivity models:

| Function | Purpose |
|---|---|
| `cluster_sites` | groups known deposits/prospects by single linkage (the cluster is the unit of independent information) |
| `block_folds`, `spatial_cv` | repeated random-origin spatial block cross-validation (ROC AUC, average precision, balanced accuracy, F1) |
| `translate_clusters`, `empirical_p` | **clustered random-site null**: real deposit clusters are rigidly translated to random valid locations, the whole modelling pipeline is re-run, and an empirical p-value is computed |
| `location_baseline` | spatial-CV skill of a model that only knows a coarse location code (e.g. satellite tile); exposes location leakage |
| `loco_prediction_rates`, `capture_at` | leave-one-cluster-out prediction-rate (capture) analysis |
| `area_of_applicability` | dissimilarity index and threshold of Meyer & Pebesma (2021) |

`pakprospect.features` (terrain and Sentinel-2 evidence layers), `pakprospect.sentinel2` (cloud-optimised
Sentinel-2 L2A compositing with overlap-based radiometric normalisation), `pakprospect.models` (the exact learners),
`pakprospect.data` (downloaders) and `pakprospect.cartography` (graticule, scale bar, true-north arrow) support the
case studies.

## 2. Installation

```bash
git clone https://github.com/[username]/pakistan-mineral-prospectivity.git
cd pakistan-mineral-prospectivity
conda env create -f environment.yml        # or:  python -m venv .venv && pip install -r requirements.txt
conda activate pakprospect
```

## 3. Quick test (no internet, ~1.5 min)

```bash
python examples/quick_test.py      # synthetic landscape + real Chagai example (examples/data), ~1.5 min
python -m pytest -q tests          # 9 unit tests
```

Part 1 builds a synthetic, spatially autocorrelated landscape with clustered "deposits" and runs every tool
(spatial CV, clustered random-site null, location-only baseline, leave-one-cluster-out capture, area of applicability)
and checks that informative layers beat noise and the null. Part 2 runs spatial CV, the location-only baseline and
leave-one-cluster-out capture on real data from the Chagai arc (`examples/data/chagai_terrain_example.csv`: 35 USGS
Tethys porphyry sites in 16 clusters, 3,000 background cells, seven Copernicus GLO-90 terrain layers; rebuilt by
`examples/make_example_data.py`). The expected console output is in `examples/expected_output.txt`.

Using the toolkit on your own data takes a few lines:

```python
import numpy as np
from pakprospect import validation as V
from pakprospect.models import factory

# X: (n, p) predictors at sites + background; y: 1/0; px, py: projected coordinates (m)
auc_ap = V.spatial_cv(X, y, px, py, cols=list(range(X.shape[1])), make_model=factory('XGB'),
                      reps=20, k=5, size=25_000, seed=1)
rng = np.random.default_rng(42)
rows, cols = V.translate_clusters(valid_mask, site_rows, site_cols, V.cluster_sites(site_xy, 5_000), rng)
```

## 4. Full reproduction of the paper

Run the scripts in order from the repository root (times for a 4-core laptop, 50 Mbit/s connection):

| Step | Script | Output | Time |
|---|---|---|---|
| 0 | `scripts/00_download_data.py` | Copernicus DEM tiles, USGS records and maps, boundaries (~3 GB in `data/`) | 20–40 min |
| 1 | `scripts/01_dem_mosaics_provinces.py` | national 90 m and regional 270 m DEM mosaics, province polygons | 3 min |
| 2 | `scripts/02_sentinel2_composites.py` | Sentinel-2 composites for windows A and B (raw + normalised), seam ratio | 15–25 min |
| 3 | `scripts/03_terrain_statistics.py` | national/provincial elevation and slope histograms | 3 min |
| 4 | `scripts/04_case_A_chagai.py` | case A: spatial CV, clustered null, LOCO, SHAP, maps, location-only baseline | 30–35 min |
| 5 | `scripts/05_case_B_muslimbagh.py` | case B: spatial CV, univariate AUC, SHAP, ultramafic probability map | 12–13 min |
| 6 | `scripts/06_summary_statistics.py` | p-values, capture rates, Wilcoxon tests, seam ratio, OSM check → `results/summary_statistics.txt` | 1 min |
| 7 | `scripts/07_maps_national_provincial.py` | Fig. 1 and Figs S1–S7 (national and provincial DEM maps) | 25 min |
| 8 | `scripts/08_figures.py` | Figs 2–10 | 5 min |

Optional sensitivity test (un-normalised Sentinel-2): `python scripts/04_case_A_chagai.py --raw` and
`python scripts/05_case_B_muslimbagh.py --raw`, then re-run step 6.

All random operations use fixed seeds (`numpy.random.default_rng`) with the same seeds, sampling order and parameters as
the analyses reported in the paper, so repeated runs give identical results; small differences (typically < 0.01 AUC)
can occur with other library versions. Sentinel-2 scenes are selected
deterministically (lowest no-data, then lowest cloud cover, 15 Sep–30 Nov 2023); the scene IDs used are written
to `data/S2_*_norm.json`. OpenStreetMap is continuously edited, so the paper uses the dated snapshot in
`examples/data/osm_quarries_snapshot.csv` (`--live-osm` in step 0 queries the current database instead).

## 5. Repository structure

```
pakprospect/          reusable package (validation, models, features, sentinel2, data, cartography)
scripts/              00–08 pipeline; scripts/figures/ figure modules
examples/             quick_test.py, expected_output.txt, make_example_data.py,
                      data/ (chagai_terrain_example.csv: real Chagai sites + GLO-90 terrain; OSM snapshot)
tests/                pytest unit tests
gee/                  equivalent Google Earth Engine script (evidence layers only)
docs/WORKFLOW.md      algorithm description with pseudo-code
```

## 6. Data sources (all open)

Copernicus DEM GLO-90/GLO-30 (ESA, doi:10.5270/ESA-c5d3d65); Sentinel-2 L2A Collection 1 via Earth Search (Element 84/AWS);
USGS Mineral Resources Data System; USGS Tethys porphyry copper assessment GIS (SIR 2010-5090-V, doi:10.3133/sir20105090v);
USGS podiform chromite database (SIR 2012-5157); USGS–GSP geology of west-central Pakistan (OFR 2011-1093); geoBoundaries;
Natural Earth; OpenStreetMap contributors (ODbL). Data are downloaded from the original providers and are not redistributed
here, except the small derived example files in `examples/data/`.

## 7. Citation and license

Please cite the paper (see `CITATION.cff`). Code released under the MIT License (`LICENSE`).
