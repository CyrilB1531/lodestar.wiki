> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **0.1.0** — read [its documentation](Preprocessing-0.1.0-scaling).

# Preprocessing

## Namespaces

- [Feature scaling — `Lodestar.Preprocessing`](Preprocessing-scaling) — Four scalers, at `sklearn.preprocessing` parity: [`StandardScaler`](Preprocessing-standardscaler) centres on the mean and scales to unit variance, [`MinMaxScaler`](Preprocessing-minmaxscaler) maps onto a fixed range, [`MaxAbsScaler`](Preprocessing-maxabsscaler) divides by the largest absolute value without ever subtracting, and [`RobustScaler`](Preprocessing-robustscaler) centres on the median and scales by an interpercentile range.
- [Splitting — `Lodestar.Preprocessing`](Preprocessing-splitting) — One entry point, [`Splitters`](Preprocessing-splitters): it cuts the rows into cross-validation folds or into a single train and test split, at `sklearn.model_selection` parity wherever the reference is deterministic.
- [Encoding and imputation — `Lodestar.Preprocessing`](Preprocessing-encoding) — Two encoders and an imputer, at `sklearn.preprocessing` and `sklearn.impute` parity, over row-major spans rather than an `IDataView`: [`Encoders.OneHot`](Preprocessing-encoders-onehot) gives each category a column, [`Encoders.Ordinal`](Preprocessing-encoders-ordinal) gives it a code, and [`SimpleImputer`](Preprocessing-simpleimputer) fills what is missing.

