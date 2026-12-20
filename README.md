# pakistan-mineral-prospectivity (`pakprospect` 1.0.0)

Code and data for the article

> Ahmad F, Hilal S, Shah IU. *How Many Independent Deposit Clusters Are Enough? Detection Limits of
> Machine-Learning Mineral Prospectivity Mapping under Clustered Labels: Simulations and Case Studies from Pakistan.*

```
pakprospect/   simulation engine (simulation.py) and cluster-weighted test (cluster_weighted.py)
scripts/       simulations, Chagai test, sensitivity, bootstrap, sensor statistics
gee/           Google Earth Engine scripts (Sentinel-2, ASTER, EMIT, GLO-30)
data/          35 Chagai sites and the 14-layer evidence grid
results/       simulations/ (all simulated), chagai/, sensor/
tests/         unit tests of the statistical functions
examples/      a five-minute example on a simulated belt
docs/          workflow table (which script makes which table or figure) and the OpenAlex queries
```

## Quick start
```
conda env create -f environment.yml && conda activate pakprospect     # or: pip install -r requirements.txt
python -m pytest tests/
python examples/simulated_belt_example.py 1.0
python scripts/sensor_stats.py
```
To test your own deposits: `python pakprospect/cluster_weighted.py sites.csv domain.csv --n-null 999`
(`sites.csv`: x, y, cluster; `domain.csv`: x, y and evidence columns on a regular grid).

See `docs/workflow.md` for every table and figure. Seeds are fixed. Earth Engine scripts need a
(free) Earth Engine account; everything else runs offline.
