# bss: informational efficiency of cryptocurrencies vs. classical assets

Code and results for the paper **"The battle of informational efficiency: Cryptocurrencies vs. classical assets"**, *Physica A* (2025), [doi:10.1016/j.physa.2025.130427](https://doi.org/10.1016/j.physa.2025.130427).

The question: are cryptocurrency prices more or less "informationally efficient" (closer to a random walk) than traditional assets? To answer it, each daily price series is placed on the **Fisher information × permutation entropy plane** (the MFN analysis). Uncertainty comes from a **local block bootstrap (LBB)**, so each asset is a cloud of 100 points, not a single point.

## Data

Daily closing prices, **10 Apr 2020 to 25 Jul 2024**, from Yahoo Finance (`data/*.csv`). The series are aligned to business days and gaps are forward-filled (`utils/reader.py`).

| Group | Assets |
|---|---|
| Cryptocurrencies | BTC, ETH, BNB, SOL, XRP |
| Classical assets | EUR/USD, NYSE Composite (NYA), S&P 500, Gold (COMEX) |

## Results

Mean over the 100 bootstrap replicates (`statistics_summary.xlsx`). Higher permutation entropy and lower Fisher information mean dynamics closer to a random walk.

| Asset | Permutation entropy | Fisher information | MIEE |
|---|---:|---:|---:|
| XRP | 0.985 | 0.011 | 0.026 |
| BNB | 0.979 | 0.013 | 0.034 |
| ETH | 0.976 | 0.015 | 0.039 |
| BTC | 0.976 | 0.015 | 0.039 |
| SOL | 0.973 | 0.018 | 0.045 |
| EUR/USD | 0.897 | 0.071 | 0.175 |
| S&P 500 | 0.872 | 0.081 | 0.209 |
| NYA | 0.865 | 0.088 | 0.223 |
| Gold | 0.863 | 0.090 | 0.227 |

<p align="center">
  <img src="imgs/pca_means.png" width="48%" alt="Mean position of each asset after PCA on (PE, FIM)">
  <img src="imgs/boxplot.png" width="48%" alt="Price distribution per asset">
</p>

Per-asset figures are in [`imgs/`](imgs): price series (`*_series.png`), histograms (`*_hist.png`), bootstrap mean and 95% band (`*_lbb_mean.png`, `*_lbb_ci.png`) and MFN bars (`*_mfn.png`). All 900 bootstrap points are in [`combined_results.csv`](combined_results.csv).

## Repository layout

```
main.ipynb               full analysis: statistics, figures, PE × FIM plane, PCA
utils/reader.py          loads a Yahoo Finance CSV and aligns it to business days
utils/plotter.py         LBB and MFN plots, descriptive statistics
convert.py               converts Yahoo Finance JSON (json/) to CSV
data/                    input price series
imgs/                    generated figures
statistics_summary.xlsx  descriptive statistics + PE, FIM and MIEE per asset
combined_results.csv     PE and FIM for every bootstrap replicate
```

## How to run

Python 3.10+ with:

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn openpyxl jupyter
```

The analysis also needs the **`mfn`** package (`mfn.entropy.MFN` and `mfn.bootstrap.lbb`), which is not on PyPI. Install it from the research group's source before running.

Then run `main.ipynb` from the repository root. Figures are written to `imgs/` and the summary table to `statistics_summary.xlsx`.

MFN settings used: embedding dimension `dx=3`, block size `b=10`, block proportion `B=0.1`, `size=100` bootstrap replicates.

## Authors

Initial implementation by José R. A. Figueirôa. Analysis and paper by the authors listed in the publication.

## License

MIT, see [LICENSE](LICENSE).
