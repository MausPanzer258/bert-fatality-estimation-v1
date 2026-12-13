# Experimental results (all ten final runs)

- [Reported test metrics](reported_test_metrics.csv) (existing file).
- [Validation and test metrics](validation_and_test_metrics.csv): transcribed from original saved outputs; blanks indicate values not printed in the saved outputs.
- [Group-wise results](all_group_metrics.csv): all 30 group rows, including recorded and predicted means, extracted from the executed notebooks.
- [Confusion matrices](confusion_matrices.csv): ten matrices transcribed from Draft_01, which reproduces the saved notebook matrices.
- [BERT epoch history](bert_epoch_history.csv): 20 epoch records from the two fine-tuning runs.
- [Original notebook output logs (combined text)](notebook_logs.txt) and [plots](notebook_figures/): aggregate outputs; local paths and source-event previews omitted.
- [Thesis analytical tables](thesis_tables/) and [figures](../figures/): extracted from Draft_01.
- [Consolidated experiment archive](experiment_archive.md).

The original executed notebooks are preserved separately; the repository notebooks retain their code and selected original outputs. No training was rerun. The original per-event predictions and manifests have now been received and verified locally for all ten runs. The repository includes original aggregate exports, path-redacted manifests, and original individual log files in the [downloadable evidence archive](original_aggregate_exports_and_logs.zip), plus independently recomputed tables in [verified_exports](verified_exports/), with a [verification report](../docs/result_verification.md). Individual predictions are retained locally and not distributed here. The exact local dataset is required for independent reproduction. Frozen BERT Ridge conditioning warnings remain unresolved.
