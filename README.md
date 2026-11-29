
<!-- README.md is generated from README.Rmd. Please edit that file -->

# rbin

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/rbin)](https://CRAN.R-project.org/package=rbin)
[![R-CMD-check](https://github.com/rsquaredacademy/rbin/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/rsquaredacademy/rbin/actions/workflows/R-CMD-check.yaml)
[![Codecov test
coverage](https://codecov.io/gh/rsquaredacademy/rbin/branch/develop/graph/badge.svg)](https://app.codecov.io/gh/rsquaredacademy/rbin?branch=develop)
<!-- badges: end -->

rbin helps analysts bin numeric and categorical customer data, with
weight of evidence and information value.

## Installation

``` r
# Release version from CRAN
install.packages("rbin")

# Development version from GitHub
# install.packages("pak")
pak::pak("rsquaredacademy/rbin")
```

## Quick example

The examples use `mbank`, a bank marketing data set from a Portuguese
bank (Moro et al., 2014; see `?mbank`). Each row is a customer. `y` is 1
when the customer subscribed to a term deposit, a savings product held
for a fixed term.

rbin calls the event (a subscriber here) a good, and the other outcome a
bad.

### Bin a numeric predictor

How does account balance relate to taking up a term deposit?

``` r
bins <- rbin_quantiles(mbank, y, balance, 5)
bins$bins[, c("cut_point", "bin_count", "good", "bad", "woe")]
#>   cut_point bin_count good bad          woe
#> 1      < 25       901   61 840  0.575521762
#> 2     < 283       904   94 810  0.106733199
#> 3     < 715       907  104 803 -0.003042451
#> 4    < 1804       904  111 793 -0.080713246
#> 5   >= 1804       905  147 758 -0.406755467
round(sum(bins$bins$iv), 3)
#> [1] 0.095
plot(bins)
```

<img src="tools/README-quantile-1.png" alt="Line chart of weight of evidence across five account-balance bins. The line falls from 0.58 in the lowest bin to -0.41 in the highest." width="100%" />

Quantile bins split the customers into groups of roughly equal size; the
five bins hold 901 to 907 customers each.

- **Weight of evidence (WoE)** compares each bin’s share of subscribers
  with its share of non-subscribers on a log scale. A positive value
  marks a bin with a larger share of non-subscribers than subscribers; a
  negative value marks the reverse.
- **Information value (IV)** adds up how much the bins separate the two
  outcomes. As a guide, values under 0.02 are not useful, 0.02 to 0.1
  weak, 0.1 to 0.3 medium, and above 0.3 strong.

WoE falls from 0.58 to -0.41 across the bins, so larger balances go with
more subscriptions. IV is 0.095, at the top of the weak range.

### Set your own cut points

What if the bank wants bins at zero, 500 and 1,500 euros?

``` r
bins_manual <- rbin_manual(mbank, y, balance, c(0, 500, 1500))
bins_manual$bins[, c("cut_point", "bin_count", "good", "bad", "woe")]
#>   cut_point bin_count good  bad         woe
#> 1       < 0       375   19  356  0.88348549
#> 2     < 500      1971  198 1773  0.14515501
#> 3    < 1500      1081  132  949 -0.07439939
#> 4   >= 1500      1094  168  926 -0.34009601
round(sum(bins_manual$bins$iv), 3)
#> [1] 0.088
```

The manual bins keep the same direction: WoE falls from 0.88 below zero
to -0.34 at 1,500 or more. IV is 0.088, close to the 0.095 from quantile
bins.

``` r
scored <- rbin_create(mbank, balance, bins_manual)
colSums(scored[grep("^balance_", names(scored))])
#>     balance_<_0   balance_<_500  balance_<_1500 balance_>=_1500 
#>             375            1971            1081            1094
```

`rbin_create()` adds one 0/1 column per bin. Each column sum matches its
bin count, so the bins are ready for a model.

### Bin a categorical predictor

Do customers with a housing loan respond differently?

``` r
bins_factor <- rbin_factor(mbank, y, housing)
bins_factor$bins[, c("level", "bin_count", "good", "bad", "woe")]
#>   level bin_count good  bad        woe
#> 1   yes      2567  203 2364  0.4078981
#> 2    no      1954  314 1640 -0.3939477
round(sum(bins_factor$bins$iv), 3)
#> [1] 0.159
```

Customers without a housing loan have a negative WoE (-0.39), so they
subscribe more often than their share suggests. IV is 0.159, in the
medium range.

## Learn more

- [Documentation site](https://rbin.rsquaredacademy.com)
- Vignettes:
  - [Introduction to
    rbin](https://rbin.rsquaredacademy.com/articles/introduction.html)
- [NEWS](https://rbin.rsquaredacademy.com/news/index.html)
- Addins for manual binning: `rbinAddin()` and `rbinFactorAddin()`

## Getting help and contributing

**Help:** open an
[issue](https://github.com/rsquaredacademy/rbin/issues) with a minimal
reproducible example, built with
[reprex](https://reprex.tidyverse.org/).

**Contributing:** read the [contributing
guide](https://github.com/rsquaredacademy/rbin/blob/develop/.github/CONTRIBUTING.md).

**Code of Conduct:** Please note that the rbin project is released with
a [Contributor Code of
Conduct](https://rbin.rsquaredacademy.com/CODE_OF_CONDUCT.html). By
contributing to this project, you agree to abide by its terms.

**Citation:** run `citation("rbin")`. The [authors
page](https://rbin.rsquaredacademy.com/authors.html) lists the package
authors.

<div data-rsa-signup="" data-site="rbin.rsquaredacademy.com"
data-privacy-url="https://www.rsquaredacademy.com/privacy-policy.html">

</div>
