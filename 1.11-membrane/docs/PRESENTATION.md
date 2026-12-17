# How to present LaminaCaliper

For the 2-minute video see `VIDEO_2MIN.md`.

Full route about 10 minutes, short route about 4 (my estimate, not timed: rehearse once with a
watch). **Short route = parts 1, 2, B, C, J and 5.** "Say:" lines are suggestions.

## 0. Before you start (10 minutes earlier)

1. In Terminal, from the project folder:
   `python -m streamlit run app/app.py`
2. Open **three browser tabs** at `http://localhost:8501` and load one example in each. An image
   opens in about 5 s; each tab computes when you first open it (Mask about 8 s), then it is instant:
   - Tab 1: Lung → **Image 44 (TEST)** (the best-looking and an unseen test image)
   - Tab 2: Lung → **Image 38 (TRAIN)**
   - Tab 3: **Kidney or other** → Mouse kidney
3. Light theme for a projector (menu ⋮ → Settings → Theme). Zoom the browser with Cmd and + if needed.
4. Press each **Download** button once (I never pressed them in a browser).
5. Keep `results/app2/` and `results/figures_final/` open as a backup if the app fails.
6. Do not edit any file while presenting (a running app can show an error after a file changes).

## 1. The problem

Show `results/figures_final/01_structure_is_real.png`.

Say: "A basement membrane is a very thin sheet under cells. It changes in disease. Pathologists
measure it by hand at a few places. In these lung images it appears as two dark lines with a
brighter middle."

## 2. The idea

1. Show `results/figures_final/02_validated_1d.png`. Say: "Our ruler is not a trained model. It
   finds the two dark lines on each brightness profile. On drawn profiles with a known answer it is
   right to within a few nanometres."
2. Show `results/figures_final/06_detector.png`. Say: "The ruler alone cannot FIND the membrane:
   on a drawn test picture texture looks the same, and 94-95% of what it found was false. So finding it needed learning."
3. Show `results/p3g/figure22_method_vs_model.png`. Say: "A finder without training scored 0.22.
   Our small neural network scored 0.72 on images it had not seen (1 is perfect)."

## 3. Live demo

### A. Start screen (new tab, 15 s)
Say: "Three things: measure, point out where to look, and where it could help."

### B. Tab 1, image 44: Summary
1. Point at the four steps on the left. Say: "Tissue, image, scale, line."
2. Point at the purple badge "Held-out test image". Say: "Never used while building the tool."
3. Point at the numbers: **123 nm**, 77% readable, 17.7 µm. Hover the **?** next to Separation.
   You see the formula. Say: "Every number shows how it was computed."
4. Scroll to the picture. Show the **2 µm scale bar**, then pinch to zoom: the bar adapts. Press
   **Fit view**.
5. Name the colours: white typical, red thicker, blue thinner, violet possible break, black unread.
6. Under **Look here (4)** press **?** on a "thinner" or "thicker" item: the rule, and published
   studies. Press **?** on a "Possible break": the cancer-invasion reference and how often the
   flag misses.
7. **Zoom to**: pick an item, the close-up appears.

Say: "It tells a researcher where to look. It does not diagnose."

### C. Tab 1: Measurements
1. Three averages, each with **?**. Say: "Median, mean, harmonic mean answer different questions."
2. Scroll to **How one value is read**, drag the slider. The yellow box moves along the membrane
   and the two graphs below show that one place. **This is the most convincing moment.**

### D. Tab 2, image 38: Mask
1. Say: "The doctor painted with a brush of one width. Our mask reads the width from the image."
2. Switch **Smooth edges** on, then **Fill short gaps** (blue = filled, not measured).
3. Point at **?** next to Dice: "A low overlap is expected, the brush has one width."

### E. Tab 2: Report
Show the one-page fingerprint, press **Download PDF**.

### F. Tab 2: Compare
1. **Line finders**: tick **Doctor's line** (green dashed) with Neural network. Then tick **Ridge
   filter** and **Hybrid**. Say: "We tried three; only the network is good enough."
2. For a blind comparison use a **fresh tab** with **Image 26** and do NOT tick the doctor's line:
   Compare → **My line with the doctor's** → draw along a membrane → **Compare**. The doctor's line
   appears only then, with both numbers and the difference.

### G. Draw your own line (same fresh tab)
Sidebar **Draw it myself** → click along a membrane, many clicks → **Measure**.

### H. Your own file with a scale bar
1. Sidebar **My file**, paste in the path box, press Enter:
   `<your data folder>/../data/NOMAD/TEM_TIF_files/Os80_IIb_38.TIF`
2. Under **3 · Scale** choose **Scale bar**, type `1000`, unit nm.
3. **Pinch to zoom into the bar** at the bottom right of the picture, click its left end, then its
   right end. You should get about **5.5 nm per pixel**. The membrane is then found and measured.

### I. Tab 1: Method & tests
Show the table of the three unseen images: differences from the doctor **+4.4, +2.4, -4.5 nm**.
Say: "We froze everything and ran these once. On image 46 the agreement is weak: random lines do
almost as well in 30% of trials."

### J. Tab 3: kidney
1. Band width **79 nm**, 94% readable.
2. Tab **Measurements**: "Edges found", zoom in: the blue edges sit on the dark ribbon.
3. Say: "Kidney looks different: one dark band. We added a second rule. It is experimental: one
   image, traced by an AI assistant, no expert." The single "thicker" flag sits where the membrane
   is folded, so call it doubtful.

## 4. What did not work (say it: it makes the rest believable)

| Show | Say |
|---|---|
| `results/app_recover/figure21b_synthetic.png` | "We erased membrane: the rule still 'found' two lines at 60-67% of those places. So a number is not proof of a membrane." |
| `results/traced_length/figure23_traced_length.png` | "The answer depends on which stretch you trace, even over 8 µm." |
| `results/operator_study/figure18_operator.png` | "One person repeating lines gets very similar numbers, but not the same as the expert's on image 38." |
| `results/nm_check/figure26_hybrid.png` | "Combining the network with the filter did not help." |
| `results/means_modes/figure27_means_modes.png` | "No separate thin and thick states, no reliable difference between the two lines." |
| `results/measure5/figure28_measure5.png` | "No link with curvature; long-range similarity not confirmed." |
| `results/prototypes/brush_vs_membrane.png` | "The painted width is a brush setting, not a measurement." |

## 5. Close

Say: "For research on diabetes in lung and kidney, inherited kidney disease and tumour invasion,
and to sort large image sets so an expert looks at the right places first. The measurement needs no
training, so it can be adapted to a new tissue, and then it must be tested again."

## Task checklist (point to it if asked "did you do the task?")

| Asked for | Where | How far |
|---|---|---|
| Segment at pixel level | Mask | yes, edges are noisy |
| Thickness | Summary, Measurements | yes (distance between the two lines) |
| Continuity | Report, black stretches | yes; short gaps are not seen |
| Interruptions | violet flags | partly: finds about 4-7 of 10 erased 500 nm gaps |
| Irregularities | red and blue flags | yes, relative to the same membrane |
| New patterns | fingerprint | tool built; no new pattern proven |
| Other organs | kidney | one image, experimental |

## Likely questions

- **Is it the membrane's thickness?** Not proven. It is the distance between two dark lines, which
  may be the neighbouring cell membranes. Not corrected for slanted cutting.
- **Why do 3.38 and 5.51 nm images give different numbers?** Pixel size changes the reading; we
  never pool them.
- **The app says the automatic line is not validated at 3.38 nm?** In the training-image control a
  random line gave the same number. In the later test image 44 passed that control, 46 only partly.
  We keep the caution.
- **Did you train anything?** The finder of the line is a small neural network. The measurement is
  not trained.
- **Can it diagnose cancer or diabetes?** No. It points to places; the references say what such a
  change has been linked to.
- **How much data?** Nine annotated lung images: five to build, three to test once, one too coarse.

## Everything we built, with details

`results/README.md` shows every figure with a plain explanation; `1.11-membrane/REPORT.md` is the
dated log, including superseded and negative results. Literature: `1.11-membrane/literature_valency.md`.
Note: `results/figures_final/04_thickness.png` (117 vs 135 nm by pixel size) was drawn before the
test split was frozen and includes images 39, 44, 46.
