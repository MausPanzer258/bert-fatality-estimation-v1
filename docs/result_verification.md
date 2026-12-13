# Verification of original experimental exports (2026-12-13)

ACLED is the source of the event data (https://acleddata.com/). This audit used the original locally exported paired data and prediction CSV files supplied by the researcher.

- Both archives passed ZIP integrity checks.
- Both paired datasets contain 17,498 rows and share identical values and ordering for all eight common columns.
- Split membership is 12,248 train, 1,750 validation and 3,500 test.
- All ten runs contain exactly the same 3,500 distinct test row indices and matching recorded target values. All ten dataset and split SHA-256 references match the original file bytes.
- Overall MAE, MSE, RMSE, tolerance accuracy and available mean bias, group-wise counts/MAE/RMSE/bias/means, and all ten confusion matrices were independently recomputed from saved predictions and agree with the reported outputs within numerical precision (relative/absolute tolerance 2e-6 for floating-point metrics). Stored residual columns were also checked (tolerance 2e-5).
- The original aggregate metric exports are preserved byte-for-byte; manifests omit absolute local cache paths; recomputed tables are labeled separately. The public supplement contains no individual event predictions, event-level input data, model weights or embedding caches. Their checksums document provenance without distributing those files.

This verifies result arithmetic and dataset/split pairing, not independent model retraining, generalization, licensing, or numerical robustness of the two frozen-BERT Ridge runs. The original source archives remain unchanged.
