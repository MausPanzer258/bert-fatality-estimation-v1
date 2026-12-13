# BERT-based multimodal regression for event-level fatality estimation

Master's thesis research — a retrospective comparison of text–tabular regression pipelines using recorded conflict events in Ukraine. The project is motivated by humanitarian research and the evaluation of pretrained language models in numerical regression. It is not a prospective forecasting system, operational targeting tool, or validated decision-support system.

## Research scope

The final benchmark consists of 17,498 selected positive-fatality event records with a shared severity-stratified split (12,248 training, 1,750 validation, 3,500 test). It compares five pipelines under two paired input settings. No additional architectures are part of the final scope.

| Experiments | Pipeline | Input settings |
|---|---|---|
| 01–02 | TF-IDF + Ridge | No-note / Note-enhanced |
| 03–04 | TF-IDF + Random Forest | No-note / Note-enhanced |
| 05–06 | Fine-tuned BERT + neural regression head | No-note / Note-enhanced |
| 07–08 | Frozen BERT mean pooling + Ridge | No-note / Note-enhanced |
| 09–10 | Frozen BERT mean pooling + Random Forest | No-note / Note-enhanced |

## Repository contents

- `Thesis_V1_Paired_Models/`: ten numbered notebooks, copied from the verified executed source notebooks with aggregate result outputs and plots retained, source-record previews and machine paths omitted, and kernel metadata made generic. Code and markdown cell source text are unchanged.
- `Thesis_V1_Paired_Data/`: instructions and the original row-position split assignment (no event fields or target values). The paired event datasets are not included.
- `results/`: full available aggregate validation/test results, group metrics, ten confusion matrices, epoch history, original result plots, and notebook logs. See [results index](results/README.md).
- `figures/`: analytical figures extracted from Draft_01.
- `preprocessing/`: historical aggregate preprocessing reports.
- `docs/notebook_provenance.json`: original and repository-copy SHA-256 checksums.
- `results/verified_exports/`: independently recomputed metrics and confusion matrices. The [original aggregate exports, path-redacted manifests and logs](results/original_aggregate_exports_and_logs.zip) are preserved in a downloadable ZIP archive; the [combined logs](results/notebook_logs.txt) can also be viewed directly.
- `requirements.txt`: partially pinned environment specification, not a fully locked environment.

## Reproducibility and access

Python 3.12.9 is recorded in the archived notebook metadata. For an authorized local reproduction, the exact paired inputs and their original row order are required; see the data directory README. The recorded frozen-BERT environment includes PyTorch 2.6.0 with CUDA 12.6, Transformers 4.51.3 and scikit-learn 1.6.1. The full environment of all ten runs remains to be verified. GPU support requires an appropriate PyTorch installation. Notebook outputs and caches can contain source data; do not commit unreviewed outputs or generated data artifacts.

## Interpretation and limitations

All five configurations have lower observed MAE with processed notes. TF-IDF + Random Forest with notes has the lowest observed MAE (3.1294); fine-tuned BERT with notes has the lowest observed RMSE (13.1467). Frozen mean-pooled BERT does not beat the matched TF-IDF pipelines on MAE or RMSE. These are descriptive results from one selected historical dataset and one shared split. Residual outcome-related wording in notes, sampling, model configuration differences and numerical warnings in the two frozen-BERT Ridge runs limit interpretation. The original individual prediction files and data/split hashes have now been independently reconciled for all ten runs; see [verification report](docs/result_verification.md). This does not constitute independent model retraining.

## Data rights and release status

Data source: Armed Conflict Location & Event Data (ACLED), https://acleddata.com/. Cite Raleigh, C., Linke, A., Hegre, H., & Karlsen, J. (2010). Introducing ACLED: An armed conflict location and event dataset. *Journal of Peace Research*, 47(5), 651–660. https://doi.org/10.1177/0022343310378914.

No raw or processed event records, per-event predictions, embeddings, model weights, credentials, or personal documents are distributed here. This package documents the research code and available aggregate experimental evidence for public academic review. Access to this repository does not grant rights to the underlying ACLED data or authorize redistribution of restricted material. Applicable data-use and AI/ML permissions and the author's release rights must be respected. Check https://acleddata.com/terms-and-conditions and the applicable acquisition agreement before sharing or reproducing. No open-source license is asserted in this working package.

## Status

Research archive aligned with Draft_01. The historical preprocessing source code is incomplete; the available aggregate reports are included, but the complete original preprocessing pipeline cannot be rerun from this repository alone. Original executed notebooks and local experimental artifacts remain separate and unchanged. Notebooks were structurally validated and their code cells parsed, but training was not rerun when preparing this repository. The final reproducibility and academic-integrity checks remain pending.
