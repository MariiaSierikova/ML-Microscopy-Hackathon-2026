# Task 1.11: basement membrane in lung TEM. Report

All numbers are taken from files in `results/`. Figures with legends are in `results/figures_final/FIGURES.md`.

## 1. What the challenge asks
1. Detect basement membranes reliably.
2. Segment them at pixel level.
3. Quantify their thickness and continuity.
4. Identify interruptions and structural irregularities.
5. Possibly discover morphological patterns not described before.

## 2. What we can do today

| # | Status | Number | Source |
|---|---|---|---|
| 1 Detect | failed | Detector v1: 94.0% of detected length false; v2: 95.3% (3.38 nm synthetic image). Not run on real images. | `detector_synth_summary.csv` |
| 2 Segment | not started | No segmentation without the doctor's mask. Dice on real images: not measured. | — |
| 3 Thickness | partly | SEPARATION (distance between the two dark lines), median 117.4 nm at 3.38 nm pixels (95% CI 113.2–121.0, n = 598) and 134.7 nm at 5.51 nm pixels (95% CI 129.1–140.5, n = 574). The value depends on pixel size, so it is reported per group. | `separation_ruleb.csv`, `downsample_check.txt` |
| 3 Continuity | partly | 75% (3.38 nm) and 72% (5.51 nm) of points are readable. On synthetic data, 2.0–6.7% of continuous points read as interrupted, so most real interruptions are probably method failures. | `separation_ruleb.csv`, `figure_numbers.txt` (FIG03) |
| 4 Interruptions | partly | All 6 of 6 synthetic gaps (50–500 nm) found. On real data a gap cannot yet be told apart from a method failure. | `figure_numbers.txt` (FIG03) |
| 4 Irregularity | partly | 10–90% spread of SEPARATION: 67–186 nm (3.38 nm) and 81–216 nm (5.51 nm). This spread includes measurement error. | `separation_ruleb.csv` |
| 5 New patterns | partly | In 8 of the 9 masked images: two dark lines with a brighter band between them. Dark-line width median 28.5 nm (3.38 nm) and 41.4 nm (5.51 nm). What the lines are is not settled. | `profile_all.csv`, `separation_ruleb.csv` |

Per image, rule (b), share readable and median SEPARATION in nm:

| | 17 | 26 | 44 | 46 | 11 | 28 | 38 | 39 | 05 | SEM 0031 |
|---|---|---|---|---|---|---|---|---|---|---|
| readable | 76% | 76% | 78% | 69% | 76% | 61% | 75% | 75% | 22% | 0% |
| median | 112.2 | 116.0 | 118.5 | 126.6 | 125.2 | 167.2 | 125.8 | 141.7 | 216.6 | — |

The first four images have 3.38 nm pixels and the next four 5.51 nm. Image 05 (15.61 nm) and the SBF-SEM image (7 nm) are not usable.

## 3. Method
1. The doctor's mask is used only to place points: it is reduced to a centre line, and 200 points are taken per image.
2. At each point the local direction is estimated, and a profile is taken across it: ±300 nm, at the image's own (native) pixel size.
3. The profile is flipped so that its brighter side is on the left, then put on a 1 nm grid.
4. Noise σ is measured from raw pixels: 1.4826 × MAD (median absolute deviation) of second differences, divided by √6.
5. A lightly smoothed copy is used only to locate the dark lines.
6. Rule (b): on each side, take the nearest dark minimum 10–150 nm from the centre that is deeper than 3σ.
7. A Gaussian is fitted to each dark line on the raw profile. The fit gives position ± error, depth and width (FWHM).
8. SEPARATION = right position − left position. Its error comes from the two fit errors.
9. A point is readable if both lines are found, both fits converge, and both depths exceed 3σ.
10. Otherwise the point is an interruption, with the reason recorded. Points are never dropped.

## 4. Validation
**1-D synthetic profiles** (`synth_check.csv`, 40 nm lines, rule (b), no extra structure, true SEPARATION ≥ 100 nm):
- Bias (average error): −0.24 to +0.14 nm at 3.38 nm, −0.23 to +0.30 nm at 5.51 nm.
- Scatter of the error: ≤ 1.5 and ≤ 2.0 nm.
- Error-bar coverage (share of true errors inside the reported error bar; ideal 68%): 63–72% at 3.38 nm and 64–73% at 5.51 nm.
- With an extra dark structure outside the pair (true SEPARATION 120 nm): rule (a) is off by +69.7 nm, rule (b) by +0.5 nm (3.38 nm pixels).

**2-D synthetic image** (`synth_image_points_*.csv`, `figure_numbers.txt`):
- Median error +0.1 nm at 3.38 nm and +0.2 nm at 5.51 nm. The 10–90% error range is −3.0 to +2.0 nm and −1.7 to +5.1 nm.
- 6 of 6 gaps found at both pixel sizes.
- False interruptions: 6.7% and 2.0%.
- Error-bar coverage is 53% and 54%, below the ideal 68%. With grainy texture, the error bars are too small.

## 5. What failed

| attempt | px | membrane found | false share of detected length | Dice (synthetic) |
|---|---|---|---|---|
| detector v1, score per point | 3.38 | 100.0% | 94.0% (237.2 of 252.4 µm) | 0.050 |
| detector v1 | 5.51 | 90.0% | 57.8% (12.3 of 21.2 µm) | 0.303 |
| detector v2, 200 nm along-line average | 3.38 | 97.0% | 95.3% (350.2 of 367.4 µm) | 0.042 |
| detector v2 | 5.51 | 94.2% | 95.7% (293.6 of 306.8 µm) | 0.042 |

Pass rule, set before testing: at least 80% found and at most 20% false. Both versions failed.

Why: tissue-like texture produces two dark lines with a brighter gap almost everywhere, so a score computed at single points cannot tell the membrane from look-alikes.

Also failed:
- **Image 05:** 22% readable, and its value moves when the search window changes.
- **SBF-SEM:** 0% readable; noise is about 5 times the TEM noise.
- **Pooled fit for 05 and SEM:** no pair of lines found (`pooled_fit.csv`).

## 6. Limits: do not overclaim
1. **SEPARATION is not membrane thickness.** It is the distance between two dark lines. Whether those lines are cell membranes or lamina densa (the dense layer of the membrane) is not settled.
2. **SEPARATION depends on pixel size.** The 3.38 nm images shrunk to 5.51 nm pixels move from 117.4 to 145.4 nm. Do not pool the pixel-size groups, and do not compare them with kidney values (about 230 nm) as if they were the same quantity.
3. **The interruption rate is an upper limit for real gaps.** 25–28% of real points are interrupted, against 2.0–6.7% false interruptions on synthetic data.
4. **The error bars and CIs are too narrow.**
   - On the 2-D synthetic image, error-bar coverage is 53–54%, not 68%.
   - The bootstrap CIs treat neighbouring points as independent.
   - Only 4 images per pixel group, so differences between images are not tested.

## 7. How to reproduce
All scripts are in `1.11-membrane/`. Run them with `/Users/imasha/miniforge3/envs/hack/bin/python <script>` from that folder.

| script | what it needs | what it writes | run time |
|---|---|---|---|
| `profile_check.py` | `data/NOMAD/TEM_nxs_files/` image 05 | `profile_check*` | not measured |
| `profile_views.py` | `profile_check.py` | `straightened*`, `crop_*`, `crops_index.csv` | not measured |
| `profile_all.py` | 9 TEM + 1 SEM `.nxs` | `profile_all.csv`, `narrow_vs_wide.png`, `sem_straightened*` | not measured |
| `separation.py b` (or `a2`) | `.nxs` files | `separation_ruleb.*` (or `_rulea_v2.*`) | not measured |
| `synth_check.py` | `separation.py` | `synth_check.csv`, `synth_bias_w8/w40.png` | not measured |
| `synth_examples.py` | `synth_check.py` | `synth_examples.png` | not measured |
| `compare_pooled.py` | `separation_*.csv`, `.nxs` | `pooled_fit.csv`, `fwhm_hist.png` | not measured |
| `sens_window.py` | `.nxs` | `sens_window_*.csv` | not measured |
| `disagree_check.py` | `separation_*.csv`, `.nxs` | `disagree_01..12.png` | not measured |
| `match_check.py` | `separation_ruleb.csv` | console output only | not measured |
| `downsample_check.py` | `.nxs` | `downsample_check.txt` | not measured |
| `synth_image.py` | `separation.py` | `synth_image*`, `synth_mask_*.npy` | not measured |
| `detector.py` | none (library) | none | — |
| `detector_synth.py` (or `v2`) | `synth_image_*.npy`, `detector.py` | `detector_synth*.png`, `detector_synth_summary.csv` | v1: 110 s / 17 s; v2: 68 s / 10 s (3.38 / 5.51 nm) |
| `fig_04_thickness.py` | `separation_ruleb.csv` | `figures_final/04_thickness.png` | not measured |
| `fig_final.py 01`…`06` | results files above | `figures_final/0N_*.png`, `figure_numbers.txt` | not measured |

## 8. Data provenance
- **Source:** NOMAD upload for challenge 1.12 "AI-Powered Basement Membrane Segmentation and Quantification" (Charité – Universitätsmedizin Berlin; contact Sara Timm). NOMAD project ID: not found in the downloaded files. Licence: not stated in the downloaded files.
- **Images used:**
  - TEM with mask: 05, 11, 17, 26, 28, 38, 39, 44, 46 (`Os80_IIb_NN_Basallamina.nxs`; 28 is spelled `Basallmina`). The mask was taken from these files and the image from the clean `Os80_IIb_NN.nxs`.
  - SBF-SEM: `03_Image_sequence_sorted_Hackathon0031_Basalamina.nxs`.
- **Pixel size, read from the axes of each file:**
  - 05: 15.61 nm.
  - 11, 28, 38, 39: 5.51 nm.
  - 17, 26, 44, 46: 3.38 nm.
  - SBF-SEM: 7 nm.
  - The data README states 15.61 nm for all TEM images. That is wrong for 8 of the 9.
- **Ink trace:** the clean `.nxs` files are pixel-identical to the original `.TIF` files (checked on 05, 38 and 46).

## 9. Detector v3, final attempt (2026-12-15): FAILED at the phase-2 gate

**Run.** `detector_v3.py features | phase1 | phase2`.
- Split fixed in the script before any result: TRAIN 11, 17, 26, 28, 38; TEST 39, 44, 46.
- Excluded: image 05, because the signature is not visible at 15.61 nm (22% readable); SBF-SEM 0031, because 0 of 200 profiles were readable.
- Detection runs on images resampled to 5.51 nm.
- 12 named features per pixel. Model choice is leave-one-TRAIN-image-out.
- Frozen to `results/detector_frozen.json` at 2026-12-15 21:26, before phase 2.

**Verdict: fails.**
- Train CV: no threshold reached ≤ 30% false; the lowest was 85.8% false, at 78.6% found and Dice/ceiling 0.11 (tree, threshold 0.6).
- Synthetic: 95.3% false (3.38 nm resampled to 5.51) and 93.6% false (5.51 nm native).
- The gate was false ≤ 50%, so **the TEST images were not opened**. There is no TEST Dice, no false-alarm audit and no `07_detector.png`.
- Full trade-off: `results/detector_v3_tradeoff.csv`.

**Labels.** Positive: within 20 nm of the doctor's mask centre line (1383 points). Negative: more than 300 nm from the mask (87 546 points, ≥ 50 nm apart). The negatives contain label noise: the doctor annotated only about 21 segments per image and did not mark every membrane present.

**Ceiling and band, so nobody thinks we tuned on TEST.**
- The ceiling uses each image's own mask-measured SEPARATION, because it describes the doctor's brush, not the detector.
- The detector's band radius comes only from its own measured separation (feature 2), never from `separation_ruleb.csv`.
- Ceiling on TRAIN: 0.76 / 0.60 / 0.85 / 0.90 / 0.76 (images 11 / 17 / 26 / 28 / 38).

**Deviations decided before results.**
- scikit-learn is not installed, so both models are written in numpy.
- Line width is the half-depth width on the smoothed profile, not a Gaussian fit.
- "Separation varies < 40 nm" = interquartile range < 40 nm.

**Logistic coefficients** (standardised features, ordered by |coef|):
```
bg_median -0.505 | score_best +0.402 | score_cross45 +0.277 | curvature_per_nm -0.210
sep_nm +0.204 | centre_minus_bg_sigma -0.187 | asym_abs_log +0.183 | run_length_nm +0.138
line_width_nm -0.137 | sep_sd_run_nm -0.117 | dir_turn_deg_200nm -0.049 | texture_sd_100nm +0.036
```
**Depth-4 tree** (chosen model): the first three splits are all on `bg_median`. Pixels darker than about 92 or brighter than about 181 grey levels get P(membrane) ≈ 0. The full tree text is in `results/detector_v3_models.txt`.

**Why it failed: 10 lines.**
1. The feature that separated the classes best is the local background brightness (`bg_median`, coefficient −0.505), not the two-line signature.
2. The model learned where a membrane cannot be: empty air space (bright) and nuclei or dense cytoplasm (dark).
3. It did not learn what a membrane is. Inside the medium-grey tissue, nothing separates a membrane from its surroundings.
4. The two-line score is second (+0.402), but on its own it cannot separate the classes (v1, v2).
5. `score_cross45` is positive (+0.277), not negative, so "lines cross here" did not mark false alarms.
6. The continuity features (run length +0.138, separation stability −0.117, direction turn −0.049) carry little weight. Ridges in texture are as long and as smooth as the membrane's at this scale.
7. Best TRAIN trade-off: 78.6% found at 85.8% false (tree); logistic 85.7% found at 88.1% false. Dice/ceiling is at most 0.11.
8. Part of the "false" length may be real membrane the doctor did not mark. This was not measured, because the phase-4 audit was tied to TEST.
9. A next attempt would need context larger than 300 nm: which compartments lie on each side (air space, capillary lumen, cell) over micrometres, which is what foundation models such as DINOv2 or SAM supply.
10. It would also need complete labels on at least a few images, so that "false" can be measured rather than assumed.

## 10. False-alarm audit of v3 on TRAIN (2026-12-15)

**Run.** `audit_v3.py`: the frozen v3 detector (tree, threshold 0.6) on TRAIN images 11, 17, 26, 28 and 38. TEST stays closed.
- The model was fitted on these same images, so this audit is in-sample.
- **Pieces.** The kept detections formed only 16 networks, the largest 933 µm long, so a 2 µm crop of "the longest piece" would be arbitrary. Each network was cut at branch points, and the 20 longest unbranched segments that lie more than 100 nm from the mask over more than 80% of their length were taken. They are 617–2502 nm long: 16 from image 28 and 4 from image 11.
- Five crops (9, 11, 13, 15, 16) show the same spot. They are parallel segments crossing one stretch of plain cytoplasm.

**Counts.**
- **(1)** genuine unmarked basement membrane: **0**.
- **(2)** unrelated boundary or texture ridge: **19**.
  - 7 trace the edge of a large, dark, uniform object (probably a red blood cell): 1, 2, 3, 4, 7, 14, 17.
  - 12 are straight lines through plain grey texture with no visible structure: 5, 6, 8, 9, 10, 11, 13, 15, 16, 18, 19, 20.
- **(3)** cannot tell: **1** (crop 12, a layered bright band about 200 nm from the doctor's mask).

**This is a judgement by eye, not a measurement; I (Claude) made it, not a pathologist.**

**Verdict:** among the 20 longest false segments, none looks like membrane the doctor missed. So the high false share of v3 is mostly the detector's error, not missing mask. This covers only the 20 longest of 26 024 false segments (1675 µm). Index: `results/false_alarms_index.csv`.

## 11. Detector v4: context features (2026-12-15). FAILED both gates; hard stop, no v5

**Run.** `detector_v4.py ctx | phase1 | phase2`.
- Features: the 12 v3 features plus 10 context features, computed on half-disks 1–3 µm on each side of the line:
  - brightness of each side and their contrast;
  - air fraction of the bright side at 1, 2 and 3 µm;
  - red-cell fraction of the dark side;
  - distance to a large bright region;
  - texture ratio of the two sides;
  - growth of the air fraction from 1 to 3 µm.
- Same split, same training points as v3, same two models, same threshold rule A and same pass rule.
- New gates: false ≤ 50% and band area ≤ 5% of the image.
- Frozen to `results/detector_v4_frozen.json`. Full trade-off: `results/detector_v4_tradeoff.csv`.

**Real evidence (leave-one-image-out on the five real TRAIN images): FAIL.**
- Chosen point (logistic, threshold 0.7): found 58.7%, false 86.8%, Dice/ceiling 0.12, band area 33.5% of the image, 141 components.
- Lowest false share at any threshold: 77.2% (tree, 0.85), with found 33.4% and area 14.8%.
- Area ≤ 5% is reached only at logistic ≥ 0.95, where found is ≤ 9%.
- Both gates failed, so TEST was not opened.

**Sanity check only (synthetic v2, not evidence).** A synthetic image built to contain the features we invented is a sanity check that the code computes what we think, NOT evidence that the features work.
- Result on synthetic v2: found 38.1%, false 96.0% (192 of 200 µm), area 6.0%, 12 components.
- False length by source:
  - large dark cells: 0 µm;
  - context-free line pairs: 0 µm;
  - edges of red cells inside the capillary: 32 µm;
  - other texture: 160 µm.
- So the code rejects the two distractor types the audit found. It still fires on texture.

**Changes from the spec, decided on TRAIN before phase 1.**
- Feature 17 (red cell): pixels darker than median − 1σ AND with a 200 nm-window SD < 1σ, in a connected region > 1 µm². The region-level SD rule as first specified gave 0 on every TRAIN image: the dark pixels merge into one region covering about 46% of image 28, with SD 39.
- Context features use a 4×-binned image (22 nm pixels).
- Synthetic v2 uses a 16 µm field and is rendered at 5.51 nm only. Its airspace has an irregular polygon outline, an artefact of how the region was defined.
- Phase 1 took 27 min. That is over the 20-minute limit; I estimated 16 min and did not ask.

**Failure note: 10 lines.**
1. Highest-ranked feature: `air_frac_1um` (−2.94), with `air_frac_2um` +0.96 and `air_frac_3um` +0.66. The model favours points where bright empty space is absent within 1 µm but present at 2–3 µm.
2. Context features ranked above local ones: 8 of the top 9 coefficients are context, plus `bg_median` (−0.94). The two-line score fell to 14th (+0.16).
3. So context carries the information the model can use, and the two-line signature adds little once context is known.
4. Best point reached on TRAIN: 77.2% false at 33.4% found (v3: 85.8% at 78.6%). The improvement is real but far from the 50% gate.
5. Area stays above 5% at every usable threshold. The model still marks broad zones ("near air, not in air"), not lines.
6. The by-eye audit found no unmarked membrane among v3's top false alarms, so the label noise does not explain the gap.
7. The red-cell feature (−0.29) and the line-pair rejection work as designed on synthetic data, but plain texture next to air is still accepted.
8. Hand-made features at points cannot describe the shape of the barrier: a thin, continuous layer that follows the air boundary over micrometres.
9. A different approach would need to segment the compartments first and then look for the membrane along their shared boundary, for example with a pretrained foundation model (DINOv2, SAM) or a network trained on many fully annotated images. That is outside this hackathon's scope.
10. Our measurement (SEPARATION along a given mask) stands. Detection without a mask remains unsolved here.

## 12. Detector v5: trained models. Set-up and deviations, written before the run (2026-12-16)

**Two rules on record.**
- Hand-made detectors v1–v4: false length ≤ 30% and Dice ≥ 0.5 × ceiling. All four failed.
- v5 criteria, in `results/detector_v5_criteria.json`, written before training:
  - **PRIMARY:** the median SEPARATION along the predicted mask (rule b, native pixels) agrees with the median along the doctor's mask within 15 nm, and their bootstrap CIs overlap, on ≥ 2 of 3 TEST images.
  - **SECONDARY:** Dice ≥ 0.40 and Dice/ceiling ≥ 0.55.
  - **SANITY:** band area ≤ 10%.

**Labels.** Brush mask = positive, everything else = negative. The negatives may contain membrane the doctor did not mark. The 20-crop audit found 0 of 20 such cases, which is reassuring but covers only 20 of 26 024 segments.

**Deviations from the spec, with reasons, decided before any v5 result.**
1. **RF pixel sampling:** 200 000 pixels per image, 25% of them positive, instead of uniform sampling. With 1.5% positives, uniform sampling would give about 3000 positive pixels per image.
2. **RF threshold:** chosen per held-out TRAIN image from 0.5–0.95; the frozen threshold is the median of the five.
3. **RF time-cap rule:** if less than 15 min is left, the remaining folds are skipped. If less than 12 min is left before the final fit, RF stops without TEST.
4. **U-Net held-out image:** TRAIN 38, the only one held out, chosen because its ceiling (0.76) is the TRAIN median. No full leave-one-out (time). The final model is trained on the other 4 images and is not retrained on all 5.
5. **U-Net pos_weight:** taken from the positive share inside the sampled patches, not the whole-image 1.5%. Half the patches are centred on the mask, so the whole-image imbalance would overweight positives about tenfold.
6. **Primary endpoint per image:** an image counts as agreeing only if both conditions hold, |difference| ≤ 15 nm AND the CIs overlap.
7. **Sanity gate:** checked on every TEST image (maximum area ≤ 10%).
8. **TEST opened once per method.** RF and U-Net each open it once, after writing their own entry in `detector_v5_frozen.json`.
9. **Clean-up after thresholding:** components whose centre line is under 500 nm are removed, for both methods.
10. **Shared code:** the U-Net script imports helpers (endpoint, figure, reports) from `detector_v5_rf.py`.
11. **Figure 7:** panels A and B use TEST image 39, fixed before results. They show the U-Net if it produced TEST results, otherwise the RF.

<!-- v5-auto-start -->
## 13. Detector v5: trained models (automatic, written by the scripts)

**RF, development (held-out TRAIN):** 11 Dice 0.21 (frac 0.28), area 4.6%, SEP 126 vs 125 nm; 17 Dice 0.07 (frac 0.12), area 6.4%, SEP 81 vs 112 nm; 26 Dice 0.36 (frac 0.42), area 8.1%, SEP 117 vs 116 nm; 28 Dice 0.35 (frac 0.39), area 8.2%, SEP 137 vs 167 nm; 38 Dice 0.14 (frac 0.18), area 4.7%, SEP 162 vs 126 nm.
**RF, TEST (opened once):** 39 Dice 0.10 (frac 0.14), area 19.1%, SEP 146 [136-149] vs doctor 142 [132-151]; 44 Dice 0.26 (frac 0.32), area 7.3%, SEP 119 [105-130] vs doctor 118 [106-130]; 46 Dice 0.30 (frac 0.36), area 8.5%, SEP 120 [111-136] vs doctor 127 [116-138].
Verdict RF: PRIMARY PASS (3 of 3 images agree), SECONDARY FAIL (mean Dice 0.22, Dice/ceiling 0.27), SANITY FAIL (max area 19.1%).
**U-Net, TEST (opened once):** 39 Dice 0.19 (frac 0.27), area 0.4%, SEP 146 [135-156] vs doctor 142 [132-151]; 44 Dice 0.56 (frac 0.67), area 2.3%, SEP 132 [124-138] vs doctor 118 [106-130]; 46 Dice 0.15 (frac 0.18), area 0.4%, SEP 107 [99-114] vs doctor 127 [116-137].
Verdict U-Net: PRIMARY PASS (2 of 3 images agree), SECONDARY FAIL (mean Dice 0.30, Dice/ceiling 0.38), SANITY PASS (max area 2.3%).

Numbers: `results/detector_v5_results.csv`; verdicts: `results/detector_v5_outcome.json`; criteria (written before training): `results/detector_v5_criteria.json`.
<!-- v5-auto-end -->

## 14. P1 diagnostics (2026-12-16, `p1_diagnostics.py`, seed 0, 50 s, no training)
- **Run:** intensity stats of 8 masked images; frozen v5 U-Net on held-out TRAIN 38 at 8 thresholds; 38 under 4 synthetic intensity changes, with and without histogram matching to the TRAIN-fit histogram; two Dice ceilings. TEST images only described, nothing chosen from them.
- **Brightness is not the cause:** TEM 46 median grey 175 (TRAIN 148–175); the v5 input normalisation (median, noise σ) already absorbs ×0.7, ×0.6 contrast and gamma 0.67/1.5 (Dice 0.60 → 0.56–0.60). Histogram matching HURTS (0.60 → 0.32). The Console hypothesis M1 is not supported; intensity-only augmentation (Console S1) is weakly motivated.
- **Calibration on 38:** Dice rises from 0.38 (thr 0.3) to 0.60 (thr 0.9); the model over-predicts width, so a high threshold is right on 38.
- **Pixel size:** the U-Net trains and predicts at 5.51 nm (3.38 nm images are downsampled).
- **Ceiling corrected:** the old ceiling (band of SEPARATION width, mean 0.78) is a ceiling for band detectors only. A band of the brush's own width along the doctor's centre line gives 0.88–0.98. Dice/ceiling in sections 12–13 is therefore flattering; report raw Dice.
- **Verdict:** works as a diagnostic. TEM 46 failure remains unexplained (M3 "looks different" is the leading candidate). Files: `results/p1_diag/`.
