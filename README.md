# Who Is Furthest Behind in Account Ownership in Pakistan?

A Leave No One Behind (LNOB) analysis of financial inclusion, using the World Bank's **Global Findex 2025** microdata and the **ESCAP LNOB algorithm** (a classification and regression tree).

National averages hide the people who are excluded. This project takes one indicator, **SDG 8.10.2** (the share of adults with an account at a financial institution or a mobile money provider), and finds which combinations of sex, age, education, income and residence define the groups with the least access in Pakistan.

## Key findings

| Question | Answer |
|---|---|
| National rate, 2024 | **27.3%** of adults aged 15 and over have an account, the lowest among the ESCAP economies in the data |
| Furthest behind | **Women aged 15 to 24: 4.3%** (95% CI about 2% to 11%), or 13.7% of all adults |
| Next furthest behind | Rural women aged 25 and over: 8.0% |
| Furthest ahead | Men in the richest 40% of households with at least secondary education: 68.5% |
| Main driver of inequality | **Sex** (11.9% of women against 42.3% of men), which explains 43% of the dissimilarity index |
| Overall inequality | Dissimilarity index (D index) of 0.32 |

Among women, the dividing lines are age and residence. Among men, they are income and education. Young women also lack the tools an account depends on: only 17.5% own a mobile phone, against 70% of all other adults.

![LNOB tree for account ownership in Pakistan](LNOB_tree_Pakistan_account.png)

*Each node shows the weighted share of adults with an account, the number of respondents (n) and the group's share of the adult population. Red is furthest behind, green is furthest ahead.*

## What is in this repository

| File | Description |
|---|---|
| [`LNOB_OnePager_Pakistan_Account.pdf`](LNOB_OnePager_Pakistan_Account.pdf) | One page policy summary. **Start here.** Also available as [Word](LNOB_OnePager_Pakistan_Account.docx) |
| [`LNOB_Findex.Rmd`](LNOB_Findex.Rmd) | Main analysis: data preparation, LNOB tree, inequality measures, sensitivity checks and written findings |
| [`LNOB_Findex.nb.html`](LNOB_Findex.nb.html) | Rendered version of the main analysis. Download it and open it in a browser |
| [`Findex_EDA.ipynb`](Findex_EDA.ipynb) | Exploratory analysis of the Findex microdata and country level file (Jupyter, R kernel) |
| [`LNOB_tree_Pakistan_account.png`](LNOB_tree_Pakistan_account.png) | The LNOB tree shown above |

## Data

* **Source:** [Global Findex 2025 microdata](https://microdata.worldbank.org/catalog/7860), World Bank Microdata Library, study `WLD_2024_FINDEX_v02_M`
* **Sample:** 1,000 respondents in Pakistan aged 15 and over, surveyed in 2024. One record with missing education is dropped, leaving 999
* **Access:** the data is not stored here, because the World Bank terms of use do not allow redistribution. The notebooks download it into `data/raw/` on the first run

## Method

1. **Indicator:** account ownership, coded 0 or 1 and weighted with the survey weights. The national estimate is checked against the World Bank's published figure.
2. **Circumstances:** sex, age group, education, household income quintile, and urban or rural residence.
3. **LNOB tree:** a regression tree (`rpart`, ANOVA splitting) with the standard ESCAP parameters. Every final group holds at least 9% of the sample.
4. **Inequality:** the D index across all combinations of circumstances, with a Shapley decomposition to rank the drivers, following Savic and Wang (2020).
5. **Robustness:** the tree is run again with minimum group sizes of 5%, 7%, 9% and 12%. Sex is the first split every time.
6. **Extensions:** barriers faced by the furthest behind group, and separate trees for bank accounts and mobile money.

## How to run it

You need [R](https://www.r-project.org/) and, ideally, RStudio. The main notebook installs any of its packages that are missing (`rpart`, `rpart.plot`, `haven`, `dplyr`, `tidyr`).

```bash
git clone https://github.com/Jkakai001/escap-lnob-findex-pakistan.git
```

Open `LNOB_Findex.Rmd` in RStudio and run all chunks from the repository folder, since all paths are relative. Tables and charts are written to `outputs/`.

To run `Findex_EDA.ipynb`, you also need Jupyter with the R kernel (`IRkernel`) and the packages `ggplot2`, `scales` and `forcats`.

## Limitations

* **Small sample.** The estimate for young women rests on 8 account holders among 125 respondents, so treat it as indicative.
* **Approximate intervals.** The confidence intervals allow for unequal weights but not for survey clustering, so the true uncertainty is somewhat larger.
* **No province.** The public file does not identify Punjab, Sindh, Khyber Pakhtunkhwa or Balochistan.
* **One survey round.** The pattern has not yet been checked against Findex 2021.

## References

* World Bank, Development Research Group. *The Global Findex Database 2025*. https://doi.org/10.48529/bk9n-8r43
* Savic and Wang (2020). *Leaving no one behind: A methodology to identify those furthest behind in accessing opportunities in Asia and the Pacific*. ESCAP working paper.
