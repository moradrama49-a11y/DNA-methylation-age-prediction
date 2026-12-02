# Data

Nothing in this folder is committed to git. The notebook downloads and caches everything automatically on its first run.

| File | Source | Size | Description |
|---|---|---|---|
| `raw/GSE40279_series_matrix.txt.gz` | [GEO GSE40279](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE40279) | 1.24 GB | Whole-blood DNA methylation (Illumina 450K, BeadStudio-normalised beta values) of 656 adults aged 19 to 101 years, with age, sex, ethnicity and plate annotations (Hannum *et al.*, 2013, *Mol Cell* 49:359-367). |
| `raw/GPL13534_HumanMethylation450_15017482_v.1.1.csv.gz` | [GEO GPL13534](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL13534) | 64 MB | Illumina 450K manifest: chromosome, position, gene and CpG-island context of every probe. |
| `processed/GSE40279_beta.parquet` | created by the notebook | ~1.6 GB | Parsed beta matrix (probes x samples, float32) for fast reloading. |
| `processed/GSE40279_samples.csv` | created by the notebook | <1 MB | Raw GEO sample characteristics. |
| `processed/GPL13534_annotation.parquet` | created by the notebook | ~9 MB | Trimmed probe annotation. |
| `processed/pyaging_predictions.csv` | created by the notebook | <1 MB | Cached outputs of the published clocks. Delete it to re-run `pyaging`. |

Direct download links:

- https://ftp.ncbi.nlm.nih.gov/geo/series/GSE40nnn/GSE40279/matrix/GSE40279_series_matrix.txt.gz
- https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPL13nnn/GPL13534/suppl/GPL13534_HumanMethylation450_15017482_v.1.1.csv.gz

Published-clock weights are downloaded by `pyaging` from Hugging Face (`lucascamillomd/pyaging-data`) into the standard Hugging Face cache (`~/.cache/huggingface`).

**Note on GSE40279.** The GEO series matrix contains 473,034 probes and no probes on chromosomes X or Y; the submitters removed them. Clocks that use sex-chromosome CpGs therefore run with those features imputed by `pyaging`. The notebook quantifies this.
