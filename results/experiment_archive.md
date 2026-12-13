# Thesis V1.0 — Ten paired experiments: consolidated results archive

Status: all ten experiments completed as reported in saved executed notebooks. This archive extends, rather than replaces, the original six-experiment archive.

## Provenance and verification
Experiments 01–06 use the previously verified six-experiment CSV; all six source notebook SHA-256 values were checked against the saved source files. Experiments 07–10 were read directly from the newly uploaded executed notebooks, with all code cells executed and completion messages present. No training was rerun. The four newly reported group MAE and RMSE aggregates agree with the overall metrics at their displayed precision. Local raw predictions and manifests have not been independently inspected in this turn.

Dataset: 17,498 paired event rows; train 12,248, validation 1,750, test 3,500. Test group counts: Safe 2,000, Normal 954, Urgent 546. All four new pre-flight checks passed. Accuracy ±5 means absolute error ≤5 fatalities. Bias is prediction minus truth. Severity bins for continuous predictions use ≤3, (3,10], and >10; labels 0–3, 4–10, 11+ describe integer ground truth.

## All ten test results
| Exp | Text representation / regressor | Setting | MAE | MSE | RMSE | Accuracy ±5 (%) | Urgent MAE | Urgent RMSE | Urgent bias | Urgent recall (%) |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 01 | TF-IDF / Ridge | No-note | 6.1217 | 327.9119 | 18.1083 | 79.06 | 27.5810 | 45.3204 | -26.5925 | 26.01 |
| 02 | TF-IDF / Ridge | Note-enhanced | 3.6779 | 192.9814 | 13.8918 | 86.63 | 16.4850 | 34.7931 | -13.1352 | 85.53 |
| 03 | TF-IDF / Random Forest | No-note | 4.1470 | 191.5711 | 13.8409 | 83.46 | 17.4514 | 33.8988 | -13.9975 | 66.48 |
| 04 | TF-IDF / Random Forest | Note-enhanced | 3.1294 | 184.2513 | 13.5739 | 89.83 | 14.3159 | 33.9447 | -10.8152 | 89.93 |
| 05 | Fine-tuned BERT [CLS] + numeric / Neural MLP | No-note | 5.9930 | 316.0143 | 17.7768 | 78.14 | 26.6471 | 44.0818 | -22.9051 | 34.43 |
| 06 | Fine-tuned BERT [CLS] + numeric / Neural MLP | Note-enhanced | 3.7811 | 172.8359 | 13.1467 | 87.26 | 16.5025 | 32.0389 | +0.6317 | 92.12 |
| 07 | Frozen BERT mean pooling / Ridge | No-note | 6.2062 | 336.1620 | 18.3347 | 79.14 | 27.3398 | 45.2746 | -25.5515 | 31.50 |
| 08 | Frozen BERT mean pooling / Ridge | Note-enhanced | 4.1467 | 208.6843 | 14.4459 | 84.23 | 18.1126 | 36.0535 | -12.5755 | 83.70 |
| 09 | Frozen BERT mean pooling / Random Forest | No-note | 4.1918 | 200.4746 | 14.1589 | 83.09 | 17.4719 | 34.6219 | -14.4344 | 64.84 |
| 10 | Frozen BERT mean pooling / Random Forest | Note-enhanced | 3.7005 | 205.0851 | 14.3208 | 88.11 | 17.0022 | 35.9466 | -14.9240 | 83.15 |

## New experiments 07–10: technical settings
Frozen pretrained `bert-base-uncased`, attention-mask-aware mean pooling, 128 maximum tokens, batch size 16; 768-dimensional text vectors plus five numeric features (latitude, longitude, year, month, day). Both scalers fit only on training rows. Target transformation log1p/expm1, nonnegative clipping, seed 42. Ridge alpha 1.0; RF 300 trees, max_depth=None, min_samples_split=2, min_samples_leaf=1, n_jobs=4. CUDA used to extract embeddings in Exp07/08, with respective caches reused in Exp09/10. PyTorch 2.6.0+cu126, transformers 4.51.3, sklearn 1.6.1.

**Warning:** Both new Ridge notebooks reported `LinAlgWarning: Ill-conditioned matrix`. These runs completed, but numerical reliability should be checked (e.g. float64 or stable SVD solver on identical features; record any revised run separately). No model rerun was performed here.

## Detailed outputs from the four new notebooks

### Experiment 07
Source: `Experiment_07 (1)(1).ipynb`

| Metric | Validation | Test |
|---|---:|---:|
| MAE | 6.6109 | 6.2062 |
| MSE | 561.0532 | 336.1620 |
| RMSE | 23.6866 | 18.3347 |
| Accuracy_within_5_percent | 79.8286 | 79.1429 |
| Mean_Bias | -3.8023 | -3.2835 |

| Group | Count | MAE | RMSE | Bias | True mean | Predicted mean |
|---|---:|---:|---:|---:|---:|---:|
| Safe (0-3) | 2000 | 2.005278 | 4.505362 | 1.822919 | 1.789500 | 3.612419 |
| Normal (4-10) | 954 | 2.917782 | 4.194313 | -1.244014 | 6.455975 | 5.211961 |
| Urgent (11+) | 546 | 27.339770 | 45.274646 | -25.551543 | 35.840659 | 10.289117 |

| Actual / Predicted | Safe | Normal | Urgent |
|---|---:|---:|---:|
| Safe | 1055 | 918 | 27 |
| Normal | 225 | 678 | 51 |
| Urgent | 16 | 358 | 172 |

Urgent recall: 172/546 = 31.50%; precision: 172/250 = 68.80%.

Reported result folder: `Thesis_V1_Paired_Results/BERT_Embeddings_Ridge_No_Note/`.

### Experiment 08
Source: `Experiment_08 (1).ipynb`

| Metric | Validation | Test |
|---|---:|---:|
| MAE | 4.6039 | 4.1467 |
| MSE | 447.3001 | 208.6843 |
| RMSE | 21.1495 | 14.4459 |
| Accuracy_within_5_percent | 85.4286 | 84.2286 |
| Mean_Bias | -2.1912 | -1.6836 |

| Group | Count | MAE | RMSE | Bias | True mean | Predicted mean |
|---|---:|---:|---:|---:|---:|---:|
| Safe (0-3) | 2000 | 1.024598 | 1.732406 | 0.684372 | 1.789500 | 2.473872 |
| Normal (4-10) | 954 | 2.699066 | 3.921564 | -0.414086 | 6.455975 | 6.041889 |
| Urgent (11+) | 546 | 18.112585 | 36.053513 | -12.575542 | 35.840659 | 23.265118 |

| Actual / Predicted | Safe | Normal | Urgent |
|---|---:|---:|---:|
| Safe | 1551 | 432 | 17 |
| Normal | 240 | 555 | 159 |
| Urgent | 13 | 76 | 457 |

Urgent recall: 457/546 = 83.70%; precision: 457/633 = 72.20%.

Reported result folder: `Thesis_V1_Paired_Results/BERT_Embeddings_Ridge_Note_Enhanced/`.

### Experiment 09
Source: `Experiment_09 (1).ipynb`

| Metric | Validation | Test |
|---|---:|---:|
| MAE | 4.7819 | 4.1918 |
| MSE | 448.0533 | 200.4746 |
| RMSE | 21.1673 | 14.1589 |
| Accuracy_within_5_percent | 83.6000 | 83.0857 |
| Mean_Bias | -2.1040 | -1.7460 |

| Group | Count | MAE | RMSE | Bias | True mean | Predicted mean |
|---|---:|---:|---:|---:|---:|---:|
| Safe (0-3) | 2000 | 1.358341 | 3.459472 | 1.099417 | 1.789500 | 2.888917 |
| Normal (4-10) | 954 | 2.531299 | 4.936344 | -0.449354 | 6.455975 | 6.006621 |
| Urgent (11+) | 546 | 17.471926 | 34.621937 | -14.434435 | 35.840659 | 21.406224 |

| Actual / Predicted | Safe | Normal | Urgent |
|---|---:|---:|---:|
| Safe | 1476 | 477 | 47 |
| Normal | 167 | 680 | 107 |
| Urgent | 21 | 171 | 354 |

Urgent recall: 354/546 = 64.84%; precision: 354/508 = 69.69%.

Reported result folder: `Thesis_V1_Paired_Results/BERT_Embeddings_RF_No_Note/`.

### Experiment 10
Source: `Experiment_10 (1).ipynb`

| Metric | Validation | Test |
|---|---:|---:|
| MAE | 4.4048 | 3.7005 |
| MSE | 470.6763 | 205.0851 |
| RMSE | 21.6951 | 14.3208 |
| Accuracy_within_5_percent | 88.5143 | 88.1143 |
| Mean_Bias | -2.6526 | -2.1140 |

| Group | Count | MAE | RMSE | Bias | True mean | Predicted mean |
|---|---:|---:|---:|---:|---:|---:|
| Safe (0-3) | 2000 | 0.907312 | 1.439305 | 0.701476 | 1.789500 | 2.490976 |
| Normal (4-10) | 954 | 1.943488 | 2.920624 | -0.684829 | 6.455975 | 5.771145 |
| Urgent (11+) | 546 | 17.002216 | 35.946564 | -14.923993 | 35.840659 | 20.916666 |

| Actual / Predicted | Safe | Normal | Urgent |
|---|---:|---:|---:|
| Safe | 1538 | 455 | 7 |
| Normal | 187 | 669 | 98 |
| Urgent | 11 | 81 | 454 |

Urgent recall: 454/546 = 83.15%; precision: 454/559 = 81.22%.

Reported result folder: `Thesis_V1_Paired_Results/BERT_Embeddings_RF_Note_Enhanced/`.

## Discussion directions and outstanding checks
1. All five model/representation pairs improve test MAE and ±5 accuracy when notes are included, and Urgent recall also improves. The frozen-BERT RF pair is a counterexample to universal RMSE improvement: test RMSE increases from 14.1589 to 14.3208, and Urgent RMSE rises from 34.621937 to 35.946564.
2. For each of the four same-regressor/same-input comparisons, frozen mean-pooled BERT has higher MAE and RMSE than TF-IDF under these configurations. This does not establish that TF-IDF is universally superior. The feature dimensions, scaling, truncation, and representation geometry differ. The two Ridge warnings also need to be checked.
3. RF + TF-IDF + notes has the lowest overall MAE and highest ±5 accuracy (3.1294, 89.83%). Fine-tuned BERT + MLP + notes has the lowest overall RMSE (13.1467), lowest Urgent RMSE (32.0389), and highest Urgent recall (503/546 = 92.12%), but Urgent precision is lower than for TF-IDF + RF + notes (67.52% vs 81.29%). Near-zero Urgent mean bias (+0.6317) does not imply low individual-event error.
4. Frozen BERT vs fine-tuned BERT comparisons change pooling and regression heads as well as fine-tuning, so they do not isolate the causal effect of fine-tuning. A controlled frozen-vs-trainable encoder with identical pooling and MLP would be needed for that claim.
5. All results are descriptive on a single shared split, not statistical significance or proof of future forecasting. Audit post-event notes and residual fatality cues. The selected nonzero-fatality dataset does not establish performance on zero-fatality events or the full conflict population.
6. Before thesis finalization, collect all ten local `test_predictions.csv`, `overall_metrics.csv`, `group_analysis.csv`, and `run_manifest.json` files; verify event indices, true labels and split hashes across runs, independently recompute metrics, and quantify uncertainty using paired comparisons. Preserve the two best fine-tuned BERT checkpoints and source notebooks. Keep any revised runs separate.

## Source notebook checksums
- Exp 01: `TFIDF_Ridge_no_note_baseline (1).ipynb` — `887cac85d47b0af486cb44132f08c2efe588d9d407569908f23c533e3e25783f`
- Exp 02: `TFIDF_Ridge_note_enhanced_baseline (1)(1).ipynb` — `117a25ccb59fa2b661073b3623f188e4a470053bc7a5c290005b039a90ca434c`
- Exp 03: `TF-IDF+RANDOMFOREST (1).ipynb` — `6115d0a97108a4553557e2ff76daf162ef6d6ca0798a3eee3e7a8edf7a5bcb5d`
- Exp 04: `TFIDF_RF_note_enhanced_baseline (1).ipynb` — `e61f760a8fbea66e81e8d286bdf8eae9dc8417d5fa7c55d4a0fff186c19dc918`
- Exp 05: `BERT(1).ipynb` — `cfa2bed319dde58f711245c7a6bf6e3f4bae8f428d7f2980515b21c5b9c41a53`
- Exp 06: `BERT_note_enhanced_same_as_original (2).ipynb` — `9a5b20c9e0baced6ea7f2e7c19b85a2f9ef3b30103bf5d8be9dcf326adb623b2`
- Exp 07: `Experiment_07 (1)(1).ipynb` — `e82b4baa8193eaa29688e691039e7e7d99ff298a9033ff634fdf08d082e30cde`
- Exp 08: `Experiment_08 (1).ipynb` — `0a29fa844a4457f9358837b6ac05a5e5d197482d13e4c207d268a182d3c4f330`
- Exp 09: `Experiment_09 (1).ipynb` — `b81666b5f402bd17578a17a2860b69807fd0109a4f1fe6929b121043a4bc5ca8`
- Exp 10: `Experiment_10 (1).ipynb` — `3fb731ab7c0ab950e60718ff75c34c346ce9fc8ebe33ac9fe1f787abaff68756`
