# Predicting Biological Age from DNA Methylation

**Authors:** Rama Morad, Habiba Hesham, Loay Nasr (Nile University)

**Website:** [moradrama49-a11y.github.io/DNA-methylation-age-prediction](https://moradrama49-a11y.github.io/DNA-methylation-age-prediction/) · **Paper:** [paper/main.pdf](paper/main.pdf) · **Notebook:** [notebooks/DNAm_age_prediction.ipynb](notebooks/DNAm_age_prediction.ipynb) · **Trained clock:** [models/](models/)

> **Interactive website.** Learn the idea, follow the method step by step, explore every result, try the clock on any of the 132 test people, and browse every file of the project at **[moradrama49-a11y.github.io/DNA-methylation-age-prediction](https://moradrama49-a11y.github.io/DNA-methylation-age-prediction/)**.

An ElasticNet epigenetic clock trained on whole-blood DNA methylation (GEO **GSE40279**, Illumina 450K, 656 adults aged 19–101). It is benchmarked against 40+ published aging clocks run through [`pyaging`](https://github.com/rsinghlab/pyaging) (de Lima Camillo, *Bioinformatics* 2024, [doi:10.1093/bioinformatics/btae200](https://doi.org/10.1093/bioinformatics/btae200)).

> **Research question.** Can a leakage-free ElasticNet model, trained on age-correlated CpG sites from whole-blood 450K data, predict chronological age as accurately as established epigenetic clocks, and where do the published clocks implemented in `pyaging` systematically fail on an adult blood cohort?

<p align="center"><img src="results/figures/fig00_workflow.png" width="900"></p>

---

## Overview

The project replicates the analyses of the `pyaging` paper on a public cohort and fills gaps that the paper leaves open:

| | What we do |
|---|---|
| **Model** | Two-stage feature selection (top-*k* Pearson filter, then ElasticNet ℓ1) with the filter **re-fit inside every CV fold** to avoid selection bias. *k*, `l1_ratio` and α are tuned by 5-fold CV on the training set (1,050 configurations). |
| **Evaluation** | Held-out test set (20%), nested 5×5 CV for out-of-fold predictions on all 656 samples, MAE / MedAE / RMSE / *r* / *R²* / bias, 95% bootstrap CIs. |
| **G1, G5: benchmark** | 24 chronological-age clocks from `pyaging` on the *same* test samples, with paired bootstrap tests against our model (Holm-corrected). |
| **G3: probe coverage** | Fraction of each clock's CpGs present on the 450K array, and its effect on accuracy (EPIC-designed clocks). |
| **G4: bias** | Age-dependent bias per decade, regression to the mean, linear recalibration of published clocks. |
| **G6: biology** | Top CpGs and genes, CpG-island context of age-gained vs age-lost methylation, overlap with Hannum/Horvath/other clocks. |
| **Replication** | `pyaging` Fig. 1a (Spearman clustermap of clocks), Fig. 1b–e (PCA → UMAP of clock outputs), Fig. 1g–h (inference speed, on CPU). |
| **Extras** | Sex check without sex chromosomes, PCA batch/plate QC, parsimony curve, feature stability, age acceleration by sex/ethnicity, large-error sample audit. |


## Results summary

**Our clock.** The final ElasticNet clock uses **3,176 CpGs** (k = 10,000 pre-filtered CpGs, `l1_ratio` = 0.05, α = 0.20).

| Evaluation | MAE (years) | Median AE | Pearson *r* | *R²* |
|---|---|---|---|---|
| Held-out test set (n = 132) | **3.26** (95% CI 2.71–4.02) | 2.47 | **0.939** | 0.881 |
| Nested 5×5 CV, out-of-fold (n = 656) | **3.19 ± 0.18** across folds | — | 0.951 | — |

**Benchmark against published clocks (same 132 test samples, selection).** Full table: [results/tables/benchmark_test_set.csv](results/tables/benchmark_test_set.csv).

| Clock | CpGs present | MAE (years) | *r* | Bias | vs. ours (Holm *p*) |
|---|---|---|---|---|---|
| ZhangBLUP ‡ | 100% | 0.65 | 1.000 | −0.7 | suspected training overlap |
| AltumAge | 100% | 3.22 | 0.965 | −1.6 | n.s. |
| **ElasticNet (this work)** | 100% | **3.26** | 0.939 | +0.2 | — |
| IntrinClock | 100% | 3.32 | 0.952 | −0.1 | n.s. |
| ZhangEN | 100% | 3.83 | 0.971 | +0.6 | n.s. |
| SkinAndBlood | 100% | 3.99 | 0.935 | −1.8 | worse (*p* = 0.02) |
| Horvath2013 | 100% | 4.66 | 0.908 | −2.2 | worse (*p* < 0.001) |
| Hannum † | 100% | 5.84 | 0.948 | +5.1 | worse (*p* < 0.001) |
| ABEC (EPIC) | 55% | 21.67 | 0.922 | −21.7 | worse (*p* < 0.001) |
| RetroelementAgeV1 (EPIC) | 32% | 49.26 | 0.845 | −49.3 | worse (*p* < 0.001) |

† trained on GSE40279 · ‡ near-perfect predictions indicate GSE40279 was in its training data

**Key findings**

1. **A simple leakage-free model is competitive.** Our clock is statistically indistinguishable from the best independent published clocks and significantly better than all other independent clocks. Dense, ridge-like penalties beat the lasso at almost every filter size.
2. **Correlation ≠ accuracy (G1).** Several clocks with *r* > 0.8 are off by 20–50 years.
3. **Training-set overlap (G5).** ZhangBLUP reproduces age almost perfectly on held-out samples, so GSE40279 was almost certainly in its training data. Hannum, applied to its own training cohort, has a +5-year offset.
4. **Calibration, not missing signal (G4).** Almost every clock compresses the age scale (over-90s under-predicted by up to 16 years). A 2-parameter recalibration fixes most errors (ABEC 21.7 → 3.8 years; Hannum 5.8 → 3.7 years).
5. **Missing probes (G3).** EPIC clocks keep only 32–60% of their CpGs on 450K data. In a controlled masking experiment, hiding 50% of CpGs raises the MAE from 3.3 to 6.6 years for our clock and from 4.7 to 15.7 years for Horvath2013.
6. **Replication.** The clock-clustering (pyaging Fig. 1a) and UMAP (Fig. 1b–e) structure is reproduced. `pyaging` matches an independent NumPy implementation to about 10⁻¹³ years.
7. **Biology (G6).** The top CpGs include *ELOVL2* and *KLF14*. The most age-correlated CpGs show island hypermethylation and shore/open-sea hypomethylation, and our clock contains 60 of the 71 Hannum CpGs.

| | |
|---|---|
| <img src="results/figures/fig05_test_performance.png" width="440"> | <img src="results/figures/fig07_benchmark_forest.png" width="440"> |
| <img src="results/figures/fig09_bias_by_age.png" width="440"> | <img src="results/figures/fig12_clock_clustermap.png" width="440"> |

All figures are in [results/figures/](results/figures/) and all tables in [results/tables/](results/tables/).

---

## How the work is organised in git (branches)

The project was built in eight branches. Each one is a self-contained step, and they were merged into `main` in this order. To see the history, run `git log --graph --oneline --first-parent main` (one line per merged branch) or `git log --graph --oneline` (every commit), or open *Insights → Network* on GitHub. Every branch can be checked out and explained on its own.

| # | Branch | What it adds | Notebook sections |
|---|---|---|---|
| 1 | `project-setup` | Folder layout, `requirements.txt`, `environment.yml`, `.gitignore`, licence, data README | — |
| 2 | `data-preprocessing` | GEO download and parsing of GSE40279, probe annotation, QC (missing values, PCA/plate, sex check), probe filtering, stratified train/test split | 1–5 |
| 3 | `elasticnet-model` | Feature selection inside CV + ElasticNet tuning, final clock and exported coefficients, held-out test evaluation, nested CV, parsimony | 6–8 |
| 4 | `clock-benchmark` | Published clocks run with `pyaging`, benchmark with bootstrap CIs and paired tests, large-error audit, bias by age, recalibration, probe-coverage experiment | 9–11 |
| 5 | `replication-biology` | Replication of `pyaging` Fig. 1a, 1b–e and 1g–h, age acceleration, biological interpretation of the clock CpGs | 12–16 |
| 6 | `research-paper` | Summary, export of every number to LaTeX, the manuscript and its compiled PDF | 17 |
| 7 | `documentation` | This README | — |
| 8 | `project-website` | Interactive project website in `docs/`, published with GitHub Pages | — |

Within each branch, every commit adds one sub-step: the notebook grows section by section together with the figures and tables that section produces.

## Repository structure

```
DNA-methylation-age-prediction/
├── notebooks/
│   └── DNAm_age_prediction.ipynb     # complete analysis: data download -> paper numbers (run top to bottom)
├── data/
│   ├── README.md                     # data sources and cache files
│   ├── raw/                          # GEO downloads (git-ignored, created automatically)
│   └── processed/                    # parsed / cached matrices (git-ignored)
├── models/
│   ├── elasticnet_clock_coefficients.csv   # the trained clock: CpG weights on the beta scale + annotation
│   └── elasticnet_clock_metadata.json      # intercept, hyperparameters, training details
├── results/
│   ├── figures/                      # all figures (PNG, 300 dpi)
│   ├── tables/                       # all result tables (CSV)
│   └── summary.json                  # headline numbers
├── paper/
│   ├── main.pdf                      # compiled paper
│   ├── main.tex                      # research paper source (pdfLaTeX + BibTeX, Overleaf-ready)
│   ├── sections/                     # abstract, introduction, methods, results, discussion
│   ├── references.bib
│   ├── numbers.tex                   # every number in the paper, written by the notebook
│   ├── table_benchmark.tex           # benchmark table rows, written by the notebook
│   └── figures/                      # copies of results/figures used by the paper
├── docs/
│   ├── index.html                    # interactive project website (GitHub Pages)
│   └── assets/                       # figures used by the website
├── requirements.txt                  # pinned pip dependencies (tested with Python 3.12)
├── environment.yml                   # conda environment (Python 3.12 + requirements.txt)
├── LICENSE
└── README.md
```

## Installation

Python **3.12** is recommended (all versions in `requirements.txt` were tested with it; PyTorch and `pyaging` may not yet ship wheels for newer Python versions).

**Option A: conda**

```bash
git clone https://github.com/moradrama49-a11y/DNA-methylation-age-prediction.git
cd DNA-methylation-age-prediction
conda env create -f environment.yml
conda activate dnam-age
python -m ipykernel install --user --name dnam-age
```

**Option B: venv + pip**

```bash
git clone https://github.com/moradrama49-a11y/DNA-methylation-age-prediction.git
cd DNA-methylation-age-prediction
python3.12 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Requirements:** about 16 GB RAM, about 6 GB free disk space (1.3 GB raw data, 1.7 GB cache, 0.9 GB clock weights), and an internet connection on first run. No GPU is needed.

## Data sources

| Dataset | Description | Access |
|---|---|---|
| **GSE40279** (Hannum *et al.*, 2013) | Whole-blood DNA methylation, Illumina HumanMethylation450, 656 adults (19–101 y), 473,034 probes, with age / sex / ethnicity / plate | [GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE40279) · [series matrix](https://ftp.ncbi.nlm.nih.gov/geo/series/GSE40nnn/GSE40279/matrix/GSE40279_series_matrix.txt.gz) |
| **GPL13534** | Illumina 450K manifest (chromosome, gene, CpG-island context) | [GEO](https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPL13nnn/GPL13534/suppl/) |
| **pyaging clock weights** | Pre-trained weights of published clocks | Hugging Face, downloaded by `pyaging` |

The notebook downloads everything automatically; see [data/README.md](data/README.md).

## Usage

```bash
jupyter lab notebooks/DNAm_age_prediction.ipynb
```

then **Kernel → Restart Kernel and Run All Cells**. Or run it headless:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/DNAm_age_prediction.ipynb --ExecutePreprocessor.timeout=-1
```

The first run takes roughly 40–45 minutes on a 16-core laptop CPU, including downloads (≈2.2 GB); most of the time goes to the CV grid search, nested CV and the clock-weight downloads. Later runs reuse the cached matrix and clock predictions. Settings such as the seed, grids and `INCLUDE_LARGE_PC_CLOCKS` are in the first code cell.

**Apply the trained clock to your own 450K/EPIC beta values** (rows = samples, columns = CpG IDs):

```python
import json, pandas as pd

coef = pd.read_csv("models/elasticnet_clock_coefficients.csv", index_col=0)
meta = json.load(open("models/elasticnet_clock_metadata.json"))

def predict_age(betas: pd.DataFrame) -> pd.Series:
    X = betas.reindex(columns=coef.index).fillna(coef["train_mean_beta"])  # missing CpGs -> training mean
    return meta["intercept"] + X @ coef["weight_beta_scale"]
```

## Research paper

`paper/` contains the full manuscript (Abstract, Introduction, Methods, Results, Discussion, References). To compile it:

* **Overleaf:** upload the whole `paper/` folder (or a zip of it) as a new project, then *Recompile* (pdfLaTeX, BibTeX).
* **Locally** (MiKTeX or TeX Live): `cd paper && pdflatex main && bibtex main && pdflatex main && pdflatex main`

The compiled paper is [paper/main.pdf](paper/main.pdf).

## References

- de Lima Camillo LP (2024). pyaging: a Python-based compendium of GPU-optimized aging clocks. *Bioinformatics* 40(4):btae200. doi:10.1093/bioinformatics/btae200
- Hannum G *et al.* (2013). Genome-wide methylation profiles reveal quantitative views of human aging rates. *Mol Cell* 49:359–367. doi:10.1016/j.molcel.2012.10.016
- Horvath S (2013). DNA methylation age of human tissues and cell types. *Genome Biol* 14:R115. doi:10.1186/gb-2013-14-10-r115
- Zou H, Hastie T (2005). Regularization and variable selection via the elastic net. *J R Stat Soc B* 67:301–320.
- Pedregosa F *et al.* (2011). Scikit-learn: machine learning in Python. *JMLR* 12:2825–2830.

The full reference list is in [paper/references.bib](paper/references.bib).
