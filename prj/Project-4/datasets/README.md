# Final project datasets and papers

Choose one teaching CSV for the [final project](../BRIEF.md). Use the associated paper to identify the research question and the original dataset documentation to check your interpretation. Work with the supplied CSV throughout the experiment.

## [Wine Quality](messy_wine.csv)

Source — Cortez, Cerdeira, Almeida, Matos and Reis (2009), [UCI Wine Quality](https://doi.org/10.24432/C56S3T).

Associated paper — [Modeling wine preferences by data mining from physicochemical properties](https://doi.org/10.1016/j.dss.2009.05.016).

## [Real Estate Valuation](messy_housing.csv)

Source — Yeh (2018), [UCI Real Estate Valuation](https://doi.org/10.24432/C5J30W).

Associated paper — Yeh and Hsu, [Building real estate valuation models with comparative approach through case-based reasoning](https://doi.org/10.1016/j.asoc.2018.01.029).

## [Raisin](messy_raisin.csv)

Source — Çinar, Koklu and Tasdemir (2020), [UCI Raisin](https://doi.org/10.24432/C5660T).

Associated paper — [Classification of Raisin Grains Using Machine Vision and Artificial Intelligence Methods](https://doi.org/10.30855/gmbd.2020.03.03).

## [Breast Cancer Wisconsin Diagnostic](messy_wisconsin.csv)

Source — Wolberg, Mangasarian, Street and Street (1993), [UCI Breast Cancer Wisconsin Diagnostic](https://doi.org/10.24432/C5DW2B).

Associated paper — Street, Wolberg and Mangasarian, [Nuclear feature extraction for breast tumor diagnosis](https://doi.org/10.1117/12.148698).

## Attribution and adaptations

The four original datasets are available under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). The course versions contain deliberate data-quality issues, renamed fields, artificial identifiers and shuffled rows. The wine files were combined and repeated profiles within each type were reduced to one observation. The housing dates were converted to calendar months. Wisconsin retains only the mean measurements. The original authors did not introduce the teaching edits.

**Course edition updated 18 December 2026.** Use the current CSV if you downloaded an earlier copy. The files include deliberately inconsistent categorical labels and abbreviations. Wine retains the type from the source files. The other three files include a teaching category derived from an input measurement using fixed cutoffs, independent of the outcome and the distribution of the samples. These bands are classroom conventions. Inspect their relationship with the original measurements before choosing inputs.

Cite both the original dataset and the paper in your notebook. Distinguish documented facts from assumptions about the modified file.
