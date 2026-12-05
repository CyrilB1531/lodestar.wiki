> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **1.0.0** — read [its documentation](Preprocessing-1.0.0-Lodestar.Preprocessing).

[Home](Home) › [Preprocessing](Preprocessing) › [Feature transforming](Preprocessing-transforming)

# PolynomialFeatures

Expands each row into its polynomial terms, at `sklearn.preprocessing.PolynomialFeatures` parity.

Fits nothing — the terms are decided by the feature count and the degree, not by the data — so
this is static, as [`Normalizer`](Preprocessing-normalizer) is.

**The column order is the contract.** A caller that fits a model on these columns and reads its
coefficients back needs to know which coefficient belongs to which term, and the only useful
answer is the reference's own order: the bias, then every term of degree one in feature order,
then every term of degree two as `x0²`, `x0·x1`, `x1²`, and so on.
[`FeatureNames`](Preprocessing-polynomialfeatures-featurenames) returns exactly that order, in the
reference's own spelling.

## Members

| Member | What it does |
| --- | --- |
| [`PolynomialFeatures.Transform`](Preprocessing-polynomialfeatures-transform) | Expands a matrix into its polynomial terms. |
| [`PolynomialFeatures.FeatureNames`](Preprocessing-polynomialfeatures-featurenames) | Each term's name, in the order the columns come out. |
| [`PolynomialFeatures.OutputFeatureCount`](Preprocessing-polynomialfeatures-outputfeaturecount) | How many terms an expansion produces, without producing one. |
