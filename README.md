# Cryptocurrency Market Performance | K-means and PCA

I used Python to explore whether cryptocurrencies with similar historical percentage-change profiles group together and whether a smaller set of features preserves those groups.

## What I found

Three principal components retained **89.5%** of the variance in seven standardized features. In a reproducible four-cluster comparison on **41 assets**, the original features and the three components produced the same grouping after accounting for label order (adjusted Rand index **1.00**).

| Principal component | Share of standardized variance |
| --- | ---: |
| PC1 | 37.2% |
| PC2 | 34.7% |
| PC3 | 17.6% |

## Results chart

![Variance retained by principal component](charts/verified-summary.svg)

The three components together retained 89.5% of the standardized variance.

## How I verified it

I recomputed the result from the checked-in market data using StandardScaler, three-component PCA, and K-means with four clusters, ten initializations, and seed 0. The [original notebook](Starter_Code/crypto_investments.ipynb) contains elbow plots and cluster visualizations. The verified comparison uses a fixed configuration and this historical sample.

## What it supports

Use the groups to compare historical performance profiles and identify assets for further research. Testing whether the grouping holds would require additional time periods and sensitivity checks.

[Original notebook](Starter_Code/crypto_investments.ipynb) · [Market data](Starter_Code/Resources/crypto_market_data.csv)
