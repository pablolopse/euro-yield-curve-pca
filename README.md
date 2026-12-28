# PCA of the euro area yield curve

[Versión en español](es/README.md)

An analysis of the AAA euro area spot curve using daily ECB data from September 2004 to December 2026. PCA condenses the moves of eleven maturities into three factors, and k-means separates the regimes the curve has been through.

**[Open the notebook](euro_curve_pca.ipynb)**

![Curve regimes found by k-means](img/regimes.png)

## Results

| Sample | PC1 (level) | PC2 (slope) | PC3 (curvature) | Total |
|---|---:|---:|---:|---:|
| Full | 75.8% | 12.9% | 6.2% | 94.8% |
| 2004-2011 | 70.7% | 14.2% | 8.1% | 92.9% |
| 2012-2021 | 83.6% | 9.0% | 4.8% | 97.3% |
| 2022-2026 | 81.0% | 9.9% | 5.3% | 96.2% |

- The level is not a parallel shift. The 3-month rate barely moves with it (loading of 0.04) because it follows policy rates.
- The curve changed regime in February 2009, July 2014 and October 2022. Covid does not show up as a change.
- The silhouette prefers two regimes. We use three because they separate the post-crisis years from the negative rate years, and the notebook explains the trade-off.
- Computing a hedge for the 10-year only from days in the same regime does not improve it: it removes 71.5% of the risk out of sample, against 76.0% with the full history.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook euro_curve_pca.ipynb
```

The data are downloaded from the [ECB Data Portal](https://data.ecb.europa.eu/) when the notebook runs, series `YC.B.U2.EUR.4F.G_N_A.SV_C_YM.SR_*`.

## Credits

Team project (2 people) for the Master in Financial Engineering and Innovation (MEFI), December 2026. Sections 6.1, 6.3, 6.4, 6.6 and 7.1 were added after submission.
