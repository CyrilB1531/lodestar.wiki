> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **1.0.0** — read [its documentation](Preprocessing-1.0.0-Lodestar.Preprocessing).

# Preprocessing

## Start here

- [Lodestar.Preprocessing](Preprocessing-Lodestar.Preprocessing)
- [Performance — Lodestar.Preprocessing](Preprocessing-performance)

## Namespaces

- [Feature scaling — `Lodestar.Preprocessing`](Preprocessing-scaling) — Four scalers, at `sklearn.preprocessing` parity: [`StandardScaler`](Preprocessing-standardscaler) centres on the mean and scales to unit variance, [`MinMaxScaler`](Preprocessing-minmaxscaler) maps onto a fixed range, [`MaxAbsScaler`](Preprocessing-maxabsscaler) divides by the largest absolute value without ever subtracting, and [`RobustScaler`](Preprocessing-robustscaler) centres on the median and scales by an interpercentile range.
- [Splitting — `Lodestar.Preprocessing`](Preprocessing-splitting) — One entry point, [`Splitters`](Preprocessing-splitters): it cuts the rows into cross-validation folds or into a single train and test split, at `sklearn.model_selection` parity wherever the reference is deterministic.
- [Encoding and imputation — `Lodestar.Preprocessing`](Preprocessing-encoding) — Three encoders and two imputers, at `sklearn.preprocessing` and `sklearn.impute` parity, over row-major spans rather than an `IDataView`: [`Encoders.OneHot`](Preprocessing-encoders-onehot) gives each category a column, [`Encoders.Ordinal`](Preprocessing-encoders-ordinal) gives it a code, [`Encoders.Label`](Preprocessing-encoders-label) does the same for a target column, [`SimpleImputer`](Preprocessing-simpleimputer) fills what is missing from the column's own statistic, and [`KnnImputer`](Preprocessing-knnimputer) fills it from the rows that resemble the one with the gap.
- [Feature transforming — `Lodestar.Preprocessing`](Preprocessing-transforming) — Five transformers that change the shape of a feature rather than its scale, at `sklearn.preprocessing` parity: [`Normalizer`](Preprocessing-normalizer) scales each *row* to unit norm, [`PolynomialFeatures`](Preprocessing-polynomialfeatures) expands a row into its products, [`KBinsDiscretizer`](Preprocessing-kbinsdiscretizer) cuts a feature into bins, [`QuantileTransformer`](Preprocessing-quantiletransformer) maps a feature onto a uniform or normal distribution by its ranks, and [`PowerTransformer`](Preprocessing-powertransformer) raises it to the power that makes it most nearly symmetric.

