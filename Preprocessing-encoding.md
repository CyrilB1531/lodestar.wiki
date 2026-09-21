> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **0.1.0** — read [its documentation](Preprocessing-0.1.0-scaling).

[Home](Home) › [Preprocessing](Preprocessing)

# Encoding and imputation — `Lodestar.Preprocessing`

Two encoders and an imputer, at `sklearn.preprocessing` and `sklearn.impute` parity, over row-major
spans rather than an `IDataView`: [`Encoders.OneHot`](Preprocessing-encoders-onehot) gives each
category a column, [`Encoders.Ordinal`](Preprocessing-encoders-ordinal) gives it a code, and
[`SimpleImputer`](Preprocessing-simpleimputer) fills what is missing.

**One element type per call.** A 2-D array carries one dtype in the reference too, so the encoders
are generic over the category type and a caller with a string column and an integer column makes two
calls. The type decides the order — **strings sort by code point** as numpy's do, integers as
numbers — and that order decides the columns.

## Why this exists when ML.NET has all three

ML.NET has `OneHotEncoding`, `MapValueToKey` and `ReplaceMissingValues`; SharpLearning has
`OneHotTransformer` and `ReplaceMissingValuesTransformer`. **Nothing here is absent from .NET.** Each
one of them is reached through an `IDataView` or through a catalog naming columns, or works on that
library's own matrix type — and what is absent is a call that takes an array and returns one. That
is the whole argument, and [decision 0004](0004-what-is-written-here-and-what-is-delegated)
says so rather than claiming a capability gap.

## Types

| Type | What it is |
| --- | --- |
| [`Encoders`](Preprocessing-encoders) | Fits the two encoders. |
| [`OneHotEncoder`](Preprocessing-onehotencoder) | One column per category. |
| [`OneHotEncoderOptions`](Preprocessing-onehotencoderoptions) | Which category to drop, and what an unseen value becomes. |
| [`CategoryDrop`](Preprocessing-categorydrop) | None, the first, or the first of a binary feature. |
| [`UnknownCategory`](Preprocessing-unknowncategory) | Refuse an unseen value, or encode it as zeros. |
| [`OrdinalEncoder`](Preprocessing-ordinalencoder) | One code per category. |
| [`SimpleImputer`](Preprocessing-simpleimputer) | Fills missing values with a per-feature statistic. |
| [`SimpleImputerOptions`](Preprocessing-simpleimputeroptions) | Which statistic, and what to do with an empty feature. |
| [`ImputationStrategy`](Preprocessing-imputationstrategy) | Mean, median, most frequent, or a constant. |

## See also

- [Feature scaling](Preprocessing-scaling) and [splitting](Preprocessing-splitting) — the rest of this package.
- [scikit-learn → .NET](sklearn) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
