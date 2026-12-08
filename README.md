# Sex Prediction from Metabolomic Data (PLS-DA vs Random Forest)

R Markdown project that classifies samples as male or female from metabolite concentrations and identifies the most discriminating metabolites.

**Authors:** Paula Artiz, Eva Calero, Alicia Mañas, Lidia Sánchez and Eva Sanz.

## Data

`41598_2018_29592_MOESM2_ESM.xlsx` (supplementary material, *Scientific Reports*, 2018). After transposing, each row is a sample: the first 7 columns are metadata (including `treatment`, the sex) and the rest are metabolites. Place the file in the same folder as the `.Rmd`.

## Requirements

```r
install.packages(c("readxl", "ggplot2", "caret", "pROC", "pls", "ranger", "knitr", "rmarkdown"))
```

## Usage

Open the `.Rmd` in RStudio and click **Knit**, or run:

```r
rmarkdown::render("your_file.Rmd")
```

This produces an HTML report. The seed is fixed (`123`) for reproducibility. Repeated CV, the random forest grid and the bootstrap can take several minutes.

## Workflow

1. **Import:** read, transpose and clean the table.
2. **EDA:** normality (Shapiro-Wilk), outliers (|Z| > 3), Welch t-test with FDR, PCA.
3. **Preprocessing:** 70/30 stratified split, then, fitted on train only: 80% presence filter, PQN normalization, `log10(x + 1)`, zero-variance removal.
4. **Univariate analysis:** Wilcoxon test, log2FC and AUC per metabolite (BH correction), volcano plot.
5. **Modeling:** PLS-DA (1-15 latent variables) and Random Forest (`ranger`), with 10-fold CV repeated 5 times (metric: AUC).
6. **Feature selection:** VIP scores and recursive feature elimination (RFE).
7. **External validation:** AUC, ROC curves and confusion matrices on the held-out test set for PLS-DA (RFE panel), PLS-DA (all variables) and Random Forest.
8. **Uncertainty:** DeLong and bootstrap confidence intervals.
9. **Conclusions:** metabolites selected by all four approaches (Wilcoxon, VIP, RFE, Random Forest).

## Notes

- No data leakage: all preprocessing parameters are learned from the training set only.
- The test set is used only once, for final validation.
- The test set is small, so intervals are wide.
- The CV AUC of the RFE model is optimistic because selection used training labels; only the test AUC is unbiased.
