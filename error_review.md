# Error Review: 15 Hardest Scheme B Recordings

All **10 misclassified recordings** from Scheme B (`GroupKFold`, unseen looms) plus the **5 lowest-confidence correct predictions** (`oof_prob` 0.43–0.50). Spectra are shown in `plots/error_review_spectra.png`. Notice that there are **zero cross-fault confusions**—every error is a fault↔`normal` boundary case.

## Recording-by-Recording Review

| # | `recording_id` (`loom_id`, fs) | True → Pred (conf) | What is visible in the signal & why the model struggled | Group |
| ---: | --- | --- | --- | --- |
| 1 | `LV-0019` (A-05, 2000 Hz) | `normal` → `bearing_wear` (0.47) | Steady 10.0 Hz peak and low kurtosis (3.77), but elevated 500–1000 Hz energy share (0.057) mimicking bearing wear. | Loom-specific HF baseline |
| 2 | `LV-0118` (B-06, 2000 Hz) | `misalignment` → `normal` (0.47) | Clear 2× peak at 20.5 Hz (`harmonic_2x_ratio` = 6.31) and high RMS (0.381 g), yet very low 500–1000 Hz share (0.005) split RF votes toward `normal`. | Strong 2× peak overridden by other features |
| 3 | `LV-0144` (B-06, 2000 Hz) | `misalignment` → `normal` (0.47) | Dominant 2× peak at 20.5 Hz (`harmonic_2x_ratio` = 4.29) and RMS 0.344 g, overridden by low high-frequency share (0.006) and high envelope kurtosis (27.2). | Strong 2× peak overridden by other features |
| 4 | `LV-0112` (B-03, 2000 Hz) | `bearing_wear` → `normal` (0.50) | Sharp impulsive spikes (`kurtosis` = 12.38, `crest_factor` = 5.80) at 10.5 Hz, but 500–1000 Hz share (0.052) overlaps with healthy loom A-05. | Impulsive bearing bursts missed |
| 5 | `LV-0132` (B-04, 2000 Hz) | `bearing_wear` → `normal` (0.62) | Strong spikes (`kurtosis` = 13.87, `crest_factor` = 6.56) with 500–1000 Hz share of 0.066, yet tree thresholds favored `normal`. | Impulsive bearing bursts missed |
| 6 | `LV-0106` (B-04, 2000 Hz) | `bearing_wear` → `normal` (0.70) | Very high spikes (`kurtosis` = 15.67, `crest_factor` = 8.00) at 10.5 Hz, missed despite clear impulsiveness in time domain. | Impulsive bearing bursts missed |
| 7 | `LV-0003` (C-04, 4000 Hz) | `normal` → `belt_slip` (0.72) | Single FFT bin sits at 9.5 Hz (`sub_sync_ratio` = 0.023), just 0.5 Hz below 10 Hz, triggering a false `belt_slip` call on a healthy loom. | Speed-bin boundary (9.5–10 Hz) |
| 8 | `LV-0156` (B-05, 2000 Hz) | `belt_slip` → `normal` (0.80) | Peak at 9.5 Hz with slight sub-synchronous energy (`sub_sync_ratio` = 0.047) and low RMS (0.168 g); mild early slip looks near-normal. | Speed-bin boundary (9.5–10 Hz) |
| 9 | `LV-0134` (B-05, 2000 Hz) | `belt_slip` → `normal` (0.99) | Dominant peak sits right at 10.0 Hz (`sub_sync_ratio` = 0.003); virtually no average slowdown in the 2-second window. | Speed-bin boundary (9.5–10 Hz) |
| 10 | `LV-0117` (B-05, 2000 Hz) | `belt_slip` → `normal` (1.00) | Dominant peak at 10.0 Hz with small `sub_sync_ratio` (0.021) and low kurtosis (4.51); indistinguishable from `normal` in static FFT bins. | Speed-bin boundary (9.5–10 Hz) |
| 11 | `LV-0206` (A-05, 2000 Hz) | `normal` → `normal` (0.43) | Steady 10.0 Hz beat (`rms_g` = 0.148 g), but 500–1000 Hz share of 0.053 makes the model hesitate between `normal` and `bearing_wear`. | Loom-specific HF baseline |
| 12 | `LV-0091` (A-05, 2000 Hz) | `normal` → `normal` (0.45) | Steady 10.0 Hz peak (`rms_g` = 0.148 g) with `crest_factor` 5.68 and 500–1000 Hz share 0.051; borders `bearing_wear`. | Loom-specific HF baseline |
| 13 | `LV-0085` (B-06, 2000 Hz) | `misalignment` → `misalignment` (0.46) | Very strong 2× peak at 20.5 Hz (`harmonic_2x_ratio` = 6.47) and RMS 0.373 g, yet barely clears the threshold due to low HF share (0.005). | Strong 2× peak overridden by other features |
| 14 | `LV-0159` (A-05, 2000 Hz) | `normal` → `normal` (0.46) | Normal 10.0 Hz peak (`rms_g` = 0.149 g) with elevated 500–1000 Hz share (0.052) and moderate kurtosis (5.73). | Loom-specific HF baseline |
| 15 | `LV-0098` (A-05, 2000 Hz) | `normal` → `normal` (0.50) | Clean 10.0 Hz peak (`rms_g` = 0.144 g, `kurtosis` = 3.85), but 500–1000 Hz share of 0.061 matches early bearing wear. | Loom-specific HF baseline |

## Error Groups Summary

1. **Loom-specific high-frequency baseline (5 cases, 1 error — all A-05):** Loom A-05 naturally carries 5–6% of its energy above 500 Hz even when healthy, putting it right next to `bearing_wear`.
2. **Speed-bin boundary near 9.5–10.0 Hz (4 cases, 4 errors — B-05 & C-04):** With a 2-second recording, FFT spacing is 0.5 Hz, so early belt slip and slight normal speed wobble collide at 9.5–10.0 Hz.
3. **Impulsive bearing bursts missed (3 cases, 3 errors — B-03 & B-04):** These recordings have unmistakable spikes (`kurtosis` 12.4–15.7, `crest_factor` 5.8–8.0), yet the model predicts `normal` because `normal` dominates the training set (124/201) and `band_500_1000_share` overlaps with A-05.
4. **Strong 2× peak overridden by other features (3 cases, 2 errors — all B-06):** Unmistakable misalignment (`harmonic_2x_ratio` = 4.3–6.5, 20.5 Hz peak) split RF votes because unrelated features (`band_500_1000_share`, `hf_envelope_kurtosis`) differed from other looms.

## Which Group to Solve First

Solve **speed-bin boundary near 9.5–10.0 Hz** first: it caused the most errors (4 of 10, including all 3 missed `belt_slip` cases plus 1 false alarm) and has a direct, low-cost fix—record **5–10 seconds** (for sharper frequency resolution and to see beat-to-beat wander over time) and track instantaneous beat-period variation rather than relying on a single 2-second FFT peak.
