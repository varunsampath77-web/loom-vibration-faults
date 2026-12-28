# Task 2: Loom Fault Classifier from Vibration Data

Audit, feature pipeline, validation, and error review for Tantuvi Textiles' September 2026 vibration survey (201 usable recordings, 24 looms, Halls A–C). Raw WAV files are excluded.

## Key Data Fix

Reading each WAV header found **35 usable Hall C recordings at 4000 Hz** (the starter loader assumed 2000 Hz). Using the real rate restores normal speed to ~10 Hz in every hall. See [`cleaning_log.md`](cleaning_log.md) for all six rules, duplicate checks, and label fixes.

## Results (Random Forest, 300 Trees)

| Validation | Method | Macro-F1 (mean ± std) |
| --- | --- | :---: |
| Baseline | Most frequent class (`GroupKFold`) | 0.191 ± 0.010 |
| Scheme A | 5-fold shuffled (`StratifiedKFold`) | 0.948 ± 0.037 |
| **Scheme B** | **4-fold by `loom_id` (`GroupKFold`)** | **0.923 ± 0.059** |

Scheme B confusion matrix (unseen looms, out-of-fold; rows = true, cols = predicted):

| | `bearing_wear` | `belt_slip` | `misalignment` | `normal` |
| --- | ---: | ---: | ---: | ---: |
| `bearing_wear` | 24 | 0 | 0 | 3 |
| `belt_slip` | 0 | 18 | 0 | 3 |
| `misalignment` | 0 | 0 | 27 | 2 |
| `normal` | 1 | 1 | 0 | 122 |

![Confusion matrix and feature importances](plots/confusion_matrix_and_importances.png)

## Top Three Features

1. **`running_speed_hz` (0.167):** Belt slip drops below 10 Hz; misalignment peaks at 2× speed (~20 Hz).
2. **`band_500_1000_share` (0.148):** Bearing wear adds fast grinding bursts with high-frequency energy.
3. **`sub_sync_ratio` (0.135, custom):** 6–9.5 Hz / 6–12 Hz energy catches slowed beats near 9.5–10 Hz.

## Scheme A vs Scheme B

Each loom shows at most one fault type. Shuffling rows (**Scheme A**) places the same loom in both train and test, letting the model recognize loom background noise. **Scheme B** holds entire looms out—lower and noisier, but the honest score for unseen looms.

## Confusions & Fix

All 10 errors are fault↔`normal` (**zero** cross-fault mix-ups), led by mild `belt_slip` near 9.5–10 Hz. **Fix:** record 5–10 seconds (sharper than 0.5 Hz FFT bins) and track beat-to-beat wander. See [`error_review.md`](error_review.md).

## Limitation

Only 5–6 looms represent each fault (mostly Hall B for bearing wear), limiting certainty across all halls.

## Files

- [`loom_vibration_analysis.ipynb`](loom_vibration_analysis.ipynb) — notebook with outputs
- [`features.csv`](features.csv) — 201 rows, 4 labels, 13 features
- [`cleaning_log.md`](cleaning_log.md) — audit log
- [`uninspected_predictions.csv`](uninspected_predictions.csv) — 6 unlabelled predictions
- [`error_review.md`](error_review.md) — 15 hardest cases

*Synthetic dataset created for Torodo; not for real machinery safety decisions.*
