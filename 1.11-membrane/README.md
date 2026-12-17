# LaminaCaliper

**Measuring the alveolar basement membrane in lung electron microscopy, in nanometres.**

In a transmission electron microscope (TEM) image of lung tissue, the barrier
between an air sac and a capillary shows up as two dark lines with a brighter
gap between them. How far apart those lines sit is a number pathologists care
about: it thickens in fibrosis and in diabetes. Today that number is obtained
by hand, a few measurements per case.

LaminaCaliper does two things:

1. **Finds** the membrane in the image (a small neural network).
2. **Measures** the distance between the two dark lines along it, thousands of
   times per image, with a rule that is not trained on anything.

It is a hackathon prototype, not a medical device. Read
[What this does not do](#what-this-does-not-do) before trusting a number.

---

## Table of contents

- [What you get](#what-you-get)
- [Install](#install)
- [Getting the data](#getting-the-data)
- [Run the app](#run-the-app)
- [Try each feature](#try-each-feature)
- [The formulas](#the-formulas)
- [How it was tested](#how-it-was-tested)
- [Repository layout](#repository-layout)
- [About `archive/`](#about-archive)
- [What this does not do](#what-this-does-not-do)

---

## What you get

| | |
|---|---|
| **Automatic detection** | A small U-Net proposes the membrane centreline; you can drag the points to correct it |
| **Nanometre measurement** | Separation measured at every position along the line, at the image's native pixel size |
| **Three averages** | Median, arithmetic and harmonic mean, each with the formula shown on hover |
| **Quality flags** | Each measurement is coloured by what the profile looked like, so a bad reading is visible, not hidden |
| **Method comparison** | Neural network vs. ridge filter vs. hybrid vs. the expert's own line, side by side |
| **One-page report** | A printable fingerprint of the image, as PDF |
| **Your own file** | Load a TIF and calibrate it from its scale bar |

---

## Install

```bash
conda env create -f environment.yml
conda activate lamina
```

The project runs on a laptop. There is no NVIDIA GPU anywhere in it — the
network was trained on an Apple M1 Pro (MPS).

---

## Getting the data

The images are **not** in this repository. They are the public NOMAD lung TEM
dataset ([files on NOMAD](https://nomad.physik.hu-berlin.de/projects/NE1mfyAZTMGXYMzBg_bhCQ/files)).
Download it, then point the app at your copy:

```bash
export LAMINA_DATA=/path/to/the/folder/that/contains/NOMAD
```

The folder must look like this:

```
$LAMINA_DATA/
└── NOMAD/
    ├── TEM_nxs_files/      Os80_IIb_11.nxs, Os80_IIb_11_Basallamina.nxs, ...
    └── SEM_nxs_files/
```

If `LAMINA_DATA` is not set, the app looks in `./data/`. Without the data the
app still starts, and you can use **My file** with your own image.

**A note on the dataset.** The pixel size is *not* the same in every image, and
the table in the dataset's own README is wrong about this — the per-file axes
are authoritative. Image 05 is 15.61 nm/px; images 11, 28, 38, 39 are
5.51 nm/px; images 17, 26, 44, 46 are 3.38 nm/px. Every number this tool
reports is computed at the image's own pixel size and is never pooled across
pixel sizes.

---

## Run the app

Run everything from the project folder (the one that contains `app/`, `src/` and this README; in the hackathon repository it is `1.11-membrane/`):

```bash
streamlit run app/app.py
```

It opens at `http://localhost:8501`.

---

## Try each feature

1. **Measure a line.** Pick an image, click along the membrane, read the
   Summary tab. The big number is the median separation.
2. **Find it automatically.** Press *Find the membrane automatically*. The
   network proposes a centreline; drag any point to correct it. On a
   2048×2048 image this takes 1–3 seconds.
3. **Compare the line finders.** The Compare tab draws four lines on the same
   image: the neural network, a ridge filter, a hybrid of the two, and the
   expert's own tracing (green dashed). There is also a blind mode that hides
   which is which.
4. **The mask.** See the measured membrane width against the width of the
   expert's brush stroke — these are different things, and the tab shows why.
5. **The report.** One page per image, with the number, the quality flags and
   the scale bar. Download as PDF.
6. **Your own file.** Load a TIF, draw along its scale bar, type what the bar
   says in nanometres, and the tool calibrates itself.

---

## The formulas

### Separation

At each position along the membrane the tool takes the raw brightness profile
**along the normal** to the straightened centreline, on a 1 nm grid.

1. **Choose the line on each side.** Smooth a copy of the profile (Gaussian,
   sigma = 1 pixel). On each side, 10-150 nm from the centre, take the local
   minimum *closest to the centre* that is deeper than `3·σ_noise`.
2. **Locate it below one pixel.** Fit a Gaussian dip to the raw samples around
   that minimum, with the baseline `B` fixed at the brightest value between the
   two lines:

```
    I(x) = B − D · exp( −(x − µ)² / (2w²) )
```

3. **Subtract the two centres.**

```
    s = µ_right − µ_left        (nm)
```

A position is rejected, and coloured accordingly, if a line is missing,
shallower than `3·σ_noise`, or the fit fails.

This is the quantity reported everywhere in the tool. It is deliberately
**not** called "thickness": it is the distance between the centres of the two
dark boundaries, which is a defined geometric quantity, whereas "thickness"
in the literature means several different things depending on the convention.

Measuring along the normal
to the straightened centreline fixes the **in-plane** geometry. It does *not*
correct for the membrane being tilted out of the section plane — see
[What this does not do](#what-this-does-not-do).

### The three averages

For `n` accepted measurements `s₁ … sₙ` along one membrane:

```
    median           = middle value of the sorted sᵢ

    arithmetic mean  = (1/n) · Σ sᵢ

    harmonic mean    = n / Σ (1/sᵢ)
```

All three are shown, because they answer different questions. The **harmonic**
mean is the one that matters for gas exchange: diffusion resistance adds as
`1/s`, so a few very thin places dominate the physiology (Weibel & Knight,
1964). The **median** is the robust summary and is what the big number shows.
The **arithmetic** mean is what most papers quote, which is why it is here at
all. They differ by 10–30 nm on real images — that gap *is* a result, not noise.

### Centreline F1 (how the detector is scored)

The expert's annotation is a brush stroke, not a line, so overlap scores are
dominated by the brush width setting. Instead the detector is scored on how
well its **centreline** follows the expert's centreline, with a tolerance of
50 nm:

```
    precision = (predicted points within 50 nm of an expert point) / (all predicted points)
    recall    = (expert points within 50 nm of a predicted point) / (all expert points)

    F1        = 2 · precision · recall / (precision + recall)
```

### Dice (shown in the Mask tab only)

```
    Dice = 2 · |A ∩ B| / (|A| + |B|)
```

where `A` is the predicted region and `B` the expert's. **Accuracy is never
reported anywhere in this project**: the annotation covers about 1.5% of an
image, a 68:1 class imbalance, so a model that predicts "no membrane"
everywhere would score 98.5% accuracy and be useless.

---

## How it was tested

Eight annotated TEM images are used (image 05, about three times coarser, is
excluded). They were split **once**, before the final detector was trained, and the split never changed:

| | images |
|---|---|
| TRAIN | 11, 17, 26, 28, 38 |
| TEST | 39, 44, 46 |

The test images chose nothing — no threshold, no architecture, no stopping
point. They were looked at once, at the end.

**The measurement is not trained.** It is validated against synthetic images
whose true separation we set ourselves; the error there is under 1 nm.

**The detector is trained**, leave-one-image-out across the five training
images, so no fold ever saw the image it was scored on. Centreline F1 at 50 nm
was 0.721.

**On the three unseen images** the app's number differed from the expert's by
**+4.4, +2.4 and −4.5 nm** on the same stretches of membrane. As a control,
randomly placed lines were run on the same images: the real line was closer to
the expert in 100%, 100% and 70% of trials. The 70% on image 46 is honest and
is stated in the tool itself — on that image, random placement does nearly as
well, so the agreement there is weak evidence.

Each experiment had its acceptance criteria **written to a JSON file before the
run**, so a result could fail. Several did — see `archive/` and `docs/REPORT.md`.

Run the test yourself:

```bash
LAMINA_DATA=/path/to/data PYTHONPATH=app:src python app/verify_core.py
```

---

## Repository layout

```
app/           the Streamlit application
src/           the analysis modules the app imports (measurement, profiles, metrics)
experiments/   one script per finding reported in docs/REPORT.md
archive/       earlier attempts that did not work — see below
models/        the five detector checkpoints the app loads (one per fold)
figures/       the figures referenced in the docs
results/       the small reference files the app reads at run time
docs/          the full report, the presentation script, the literature notes
tests/         how to run the verification
```

To import the modules outside the app:

```bash
PYTHONPATH=app:src python your_script.py
```

---

## About `archive/`

The 44 scripts in `archive/` are **not junk, and they are not dead weight** —
they are the record of how the working version was reached, and most of this
project's honest findings are in them. A few examples:

- `detector_v3.py`, `detector_v4.py` — small, transparent models on named
  features. They failed: 77–95% of the length they detected was not membrane.
- `detector.py`, `detector_v2.py` — the first attempt used no learning at all,
  just the two-line signature. It failed for a reason worth knowing: that
  signature also describes *any* pair of neighbouring cell boundaries, and lung
  tissue is full of them. 94–95% of the detected length was false.
- `hybrid_v1.py` — combining the detector with the ridge filter. It was not
  better on any of the five images: a bracketing ridge pair exists at only
  12–26% of positions.
- `third_line_v1.py` — testing whether a third dark line (the lamina densa)
  sits between the two. It is not there: random places showed the same dip as
  often as the expert's line did.

We tried the simple thing first, measured why it failed, and only then used
learning. The failures are why the final design looks the way it does.

---

## What this does not do

- **It does not correct for oblique sectioning.** If the membrane is tilted
  relative to the section plane, every measurement — ours and the published
  ones — reads too large. Our measurement fixes the in-plane geometry only.
- **It was trained on five images from one dataset.** Nothing here says it
  transfers to another microscope, another stain, or another laboratory.
- **The expert's annotation is one person's brush stroke.** There is no second
  annotator, so we cannot separate our error from their variability.
- **The kidney tab is a demonstration**, on one image traced by an AI
  assistant, with no expert involved. It shows the method is not lung-specific.
  It is not evidence about kidneys.
- **It is not a diagnostic tool** and has not been validated against any
  clinical outcome.

---

## Licence

See [LICENSE](LICENSE). The NOMAD dataset is not included and carries its own
terms.
