> **Lodestar.Preprocessing 1.0.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Encoding and imputation — `Lodestar.Preprocessing`

Three encoders and two imputers, at `sklearn.preprocessing` and `sklearn.impute` parity, over
row-major spans rather than an `IDataView`: [`Encoders.OneHot`](Preprocessing-1.0.0-encoders-onehot) gives
each category a column, [`Encoders.Ordinal`](Preprocessing-1.0.0-encoders-ordinal) gives it a code,
[`Encoders.Label`](Preprocessing-1.0.0-encoders-label) does the same for a target column,
[`SimpleImputer`](Preprocessing-1.0.0-simpleimputer) fills what is missing from the column's own statistic,
and [`KnnImputer`](Preprocessing-1.0.0-knnimputer) fills it from the rows that resemble the one with the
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

The one member with no counterpart at all is [`KnnImputer`](Preprocessing-1.0.0-knnimputer): ML.NET's
`ReplaceMissingValues` fills from a column statistic — its mean, minimum, maximum or the type's
default — and offers nothing that reads the row being filled.

## Types

| Type | What it is |
| --- | --- |
| [`Encoders`](Preprocessing-1.0.0-encoders) | Fits the three encoders. |
| [`OneHotEncoder`](Preprocessing-1.0.0-onehotencoder) | One column per category. |
| [`OneHotEncoderOptions`](Preprocessing-1.0.0-onehotencoderoptions) | Which category to drop, and what an unseen value becomes. |
| [`CategoryDrop`](Preprocessing-1.0.0-categorydrop) | None, the first, or the first of a binary feature. |
| [`UnknownCategory`](Preprocessing-1.0.0-unknowncategory) | Refuse an unseen value, or encode it as zeros. |
| [`OrdinalEncoder`](Preprocessing-1.0.0-ordinalencoder) | One code per category. |
| [`LabelEncoder`](Preprocessing-1.0.0-labelencoder) | One code per label, for a target column. |
| [`SimpleImputer`](Preprocessing-1.0.0-simpleimputer) | Fills missing values with a per-feature statistic. |
| [`SimpleImputerOptions`](Preprocessing-1.0.0-simpleimputeroptions) | Which statistic, and what to do with an empty feature. |
| [`ImputationStrategy`](Preprocessing-1.0.0-imputationstrategy) | Mean, median, most frequent, or a constant. |
| [`KnnImputer`](Preprocessing-1.0.0-knnimputer) | Fills missing values from the nearest rows. |
| [`KnnImputerOptions`](Preprocessing-1.0.0-knnimputeroptions) | How many donors, and how they are weighted. |
| [`NeighbourWeights`](Preprocessing-1.0.0-neighbourweights) | Equal shares, or the reciprocal of the distance. |

## See also

- [Feature scaling](Preprocessing-1.0.0-scaling), [transforming](Preprocessing-1.0.0-transforming) and [splitting](Preprocessing-1.0.0-splitting) —
  the rest of this package.
- [scikit-learn → .NET](sklearn) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
