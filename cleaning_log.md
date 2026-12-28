# Cleaning Log

Audit of `loom_recordings_sep2026.csv` (224 rows) and `wav/` (223 WAV files), applying Rules 1–6 from `field-notes.md` in order.

## Summary

| Step | Action | Count | Remaining usable |
| --- | --- | ---: | ---: |
| Start | Rows in `loom_recordings_sep2026.csv` | 224 | — |
| Rule 1 | Unlisted WAV files ignored (`wav/` not in CSV) | 1 | — |
| Rule 2 | Dropped — WAV file missing on disk | 2 | 222 |
| Rule 3 | Dropped — byte-for-byte duplicate (kept earlier `recording_id`) | 6 | 216 |
| Rule 4 | Held out — blank `technician_label` (predicted at the end) | 6 | 210 |
| Rule 5 | Dropped — flat signal (`std < 0.01 g`, disconnected sensor) | 4 | 206 |
| Rule 6 | Dropped — saturated signal (≥ 3 consecutive samples at ±32767/32768) | 5 | 201 |

## Excluded and Held-Out Recordings

| `recording_id` | `file` | Rule | Reason |
| --- | --- | --- | --- |
| — | `wav/lv_0225.wav` | Rule 1 (Unlisted WAV) | File exists in wav/ but has no row in CSV; ignored. |
| LV-0223 | `wav/lv_0223.wav` | Rule 2 (Missing WAV) | Loom A-02 (Hall A); file missing on disk. |
| LV-0224 | `wav/lv_0224.wav` | Rule 2 (Missing WAV) | Loom C-04 (Hall C); file missing on disk. |
| LV-0217 | `wav/lv_0217.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0156 (SHA-256 ee307700f165...); kept LV-0156. |
| LV-0218 | `wav/lv_0218.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0163 (SHA-256 9612a564c04c...); kept LV-0163. |
| LV-0219 | `wav/lv_0219.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0003 (SHA-256 203f9b5ef60f...); kept LV-0003. |
| LV-0220 | `wav/lv_0220.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0126 (SHA-256 448625feff43...); kept LV-0126. |
| LV-0221 | `wav/lv_0221.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0017 (SHA-256 7b06bcaeea1d...); kept LV-0017. |
| LV-0222 | `wav/lv_0222.wav` | Rule 3 (Exact duplicate) | Byte-for-byte identical to LV-0132 (SHA-256 4885dc00dbab...); kept LV-0132. |
| LV-0006 | `wav/lv_0006.wav` | Rule 4 (Blank label) | Loom B-08 (Hall B); held out for prediction in uninspected_predictions.csv. |
| LV-0008 | `wav/lv_0008.wav` | Rule 4 (Blank label) | Loom B-02 (Hall B); held out for prediction in uninspected_predictions.csv. |
| LV-0052 | `wav/lv_0052.wav` | Rule 4 (Blank label) | Loom B-05 (Hall B); held out for prediction in uninspected_predictions.csv. |
| LV-0058 | `wav/lv_0058.wav` | Rule 4 (Blank label) | Loom A-04 (Hall A); held out for prediction in uninspected_predictions.csv. |
| LV-0104 | `wav/lv_0104.wav` | Rule 4 (Blank label) | Loom A-01 (Hall A); held out for prediction in uninspected_predictions.csv. |
| LV-0180 | `wav/lv_0180.wav` | Rule 4 (Blank label) | Loom A-02 (Hall A); held out for prediction in uninspected_predictions.csv. |
| LV-0009 | `wav/lv_0009.wav` | Rule 5 (Flat signal) | Loom A-04 (Hall A); std = 0.000343 g (< 0.01 g), likely disconnected sensor. |
| LV-0141 | `wav/lv_0141.wav` | Rule 5 (Flat signal) | Loom A-05 (Hall A); std = 0.000346 g (< 0.01 g), likely disconnected sensor. |
| LV-0166 | `wav/lv_0166.wav` | Rule 5 (Flat signal) | Loom B-06 (Hall B); std = 0.000346 g (< 0.01 g), likely disconnected sensor. |
| LV-0184 | `wav/lv_0184.wav` | Rule 5 (Flat signal) | Loom A-03 (Hall A); std = 0.000346 g (< 0.01 g), likely disconnected sensor. |
| LV-0046 | `wav/lv_0046.wav` | Rule 6 (Saturated signal) | Loom C-07 (Hall C); 16 consecutive samples at 16-bit rail limit. |
| LV-0076 | `wav/lv_0076.wav` | Rule 6 (Saturated signal) | Loom B-04 (Hall B); 18 consecutive samples at 16-bit rail limit. |
| LV-0121 | `wav/lv_0121.wav` | Rule 6 (Saturated signal) | Loom A-08 (Hall A); 16 consecutive samples at 16-bit rail limit. |
| LV-0136 | `wav/lv_0136.wav` | Rule 6 (Saturated signal) | Loom C-03 (Hall C); 32 consecutive samples at 16-bit rail limit. |
| LV-0176 | `wav/lv_0176.wav` | Rule 6 (Saturated signal) | Loom B-04 (Hall B); 16 consecutive samples at 16-bit rail limit. |

## Label Standardisation (Usable Recordings)

All raw spelling variations were mapped to `normal`, `bearing_wear`, `belt_slip`, or `misalignment`:

| Raw `technician_label` | Canonical label | Count (usable) |
| --- | --- | ---: |
| `BRG WEAR` | `bearing_wear` | 5 |
| `Bearing Wear` | `bearing_wear` | 7 |
| `bearing wear` | `bearing_wear` | 2 |
| `bearing-wear` | `bearing_wear` | 5 |
| `Belt Slip` | `belt_slip` | 3 |
| `belt slip` | `belt_slip` | 4 |
| `belt slipping` | `belt_slip` | 7 |
| `Misalignment` | `misalignment` | 3 |
| `mis-alignment` | `misalignment` | 9 |
| `misaligned` | `misalignment` | 8 |
| `NORMAL ` | `normal` | 15 |
| `Normal` | `normal` | 23 |
| `ok - normal` | `normal` | 19 |

## Header & Metadata Fixes

- **Mixed sample rates:** The starter loader hardcoded `FS = 2000`. Reading `w.getframerate()` from each WAV header revealed **35 usable recordings in Hall C** (38 total WAVs) sampled at **4000 Hz**; the remaining 166 usable recordings (all of Halls A & B and half of Hall C) are sampled at **2000 Hz**. All frequency calculations use the true header sample rate.
- **Mixed date formats:** `recorded_on` mixes `YYYY-MM-DD`, `DD/MM/YYYY`, and `DD Mon YYYY` (kept unchanged as metadata; not used as a model feature).
- **Excluded column:** `note` was never used as a model input (typed after the technician decided the label).
- **Duplicate label check:** Every duplicate pair from Rule 3 shared the same canonical label, loom, and date.
