> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **1.0.0** — read [its documentation](Preprocessing-1.0.0-Lodestar.Preprocessing).

[Home](Home) › [Preprocessing](Preprocessing)

# Encoding and imputation — `Lodestar.Preprocessing`

Three encoders and two imputers, at `sklearn.preprocessing` and `sklearn.impute` parity, over
row-major spans rather than an `IDataView`: [`Encoders.OneHot`](Preprocessing-encoders-onehot) gives
each category a column, [`Encoders.Ordinal`](Preprocessing-encoders-ordinal) gives it a code,
[`Encoders.Label`](Preprocessing-encoders-label) does the same for a target column,
[`SimpleImputer`](Preprocessing-simpleimputer) fills what is missing from the column's own statistic,
and [`KnnImputer`](Preprocessing-knnimputer) fills it from the rows that resemble the one with the
gap.

**One element type per call.** A 2-D array carries one dtype in the reference too, so the encoders
are generic over the category type and a caller with a string column and an integer column makes two
calls. The type decides the order — **strings sort by code point** as numpy's do, integers as
numbers — and that order decides the columns.

## Why this exists when ML.NET has most of it

ML.NET has `OneHotEncoding`, `MapValueToKey` and `ReplaceMissingValues`; SharpLearning has
`OneHotTransformer` and `ReplaceMissingValuesTransformer`. **Almost nothing here is absent from
.NET.** Each one of them is reached through an `IDataView` or through a catalog naming columns, or
works on that library's own matrix type — and what is absent is a call that takes an array and
returns one. That is the whole argument, and
[decision 0004](0004-what-is-written-here-and-what-is-delegated) says so rather
than claiming a capability gap.

The one member with no counterpart at all is [`KnnImputer`](Preprocessing-knnimputer): ML.NET's
`ReplaceMissingValues` fills from a column statistic — its mean, minimum, maximum or the type's
default — and offers nothing that reads the row being filled.

## Types

| Type | What it is |
| --- | --- |
| [`Encoders`](Preprocessing-encoders) | Fits the three encoders. |
| [`OneHotEncoder`](Preprocessing-onehotencoder) | One column per category. |
| [`OneHotEncoderOptions`](Preprocessing-onehotencoderoptions) | Which category to drop, and what an unseen value becomes. |
| [`CategoryDrop`](Preprocessing-categorydrop) | None, the first, or the first of a binary feature. |
| [`UnknownCategory`](Preprocessing-unknowncategory) | Refuse an unseen value, or encode it as zeros. |
| [`OrdinalEncoder`](Preprocessing-ordinalencoder) | One code per category. |
| [`LabelEncoder`](Preprocessing-labelencoder) | One code per label, for a target column. |
| [`SimpleImputer`](Preprocessing-simpleimputer) | Fills missing values with a per-feature statistic. |
| [`SimpleImputerOptions`](Preprocessing-simpleimputeroptions) | Which statistic, and what to do with an empty feature. |
| [`ImputationStrategy`](Preprocessing-imputationstrategy) | Mean, median, most frequent, or a constant. |
| [`KnnImputer`](Preprocessing-knnimputer) | Fills missing values from the nearest rows. |
| [`KnnImputerOptions`](Preprocessing-knnimputeroptions) | How many donors, and how they are weighted. |
| [`NeighbourWeights`](Preprocessing-neighbourweights) | Equal shares, or the reciprocal of the distance. |

## See also

- [Feature scaling](Preprocessing-scaling), [transforming](Preprocessing-transforming) and [splitting](Preprocessing-splitting) —
  the rest of this package.
- [scikit-learn → .NET](sklearn) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
