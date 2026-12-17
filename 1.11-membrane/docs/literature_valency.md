# Literature grounding with Valency MCP

Task 1.11, lung basement membrane in TEM. Searched 2026-12-16 with the Valency
MCP server (https://mcp.valency.io/, 9 sources, ~41.5 M PubMed records plus
arXiv/bioRxiv/medRxiv, index current to the search date). Every claim below is
read from a published abstract; where only the abstract was read, this file
says so.

Three questions were put to it, each one a question this project could not
answer from the literature we already had.

---

## Q1. Where does the "~200 nm" for lung basement membrane come from, and why is our number lower?

**Before.** The review we had (Thuringer, Zent, Lennon, Plosa, *Matrix Biol*
140 (2025) 123-132, PMCID PMC12490876) states that the adult human alveolar
basement membrane is "~200 nm" and attaches **no citation** to that number. Our
own measurement is 117.4 nm at 3.38 nm/px and 134.7 nm at 5.51 nm/px. The
project report said, in these words, that we could not explain a gap of about
1.5x.

**Found.** Weynand B, Jonckheere A, Frans A, Rahier J. *Diabetes mellitus
induces a thickening of the pulmonary basal lamina.* Respiration 1999.
PMID 9973685, 230 citations. Human lung, TEM, autopsy material, 6 controls and
6 diabetics. Control values:

| Structure (human lung, controls) | Thickness |
|---|---|
| Alveolar epithelial basal lamina | **121 +/- 11 nm** |
| Capillary endothelial basal lamina | **164 +/- 14 nm** |
| The two fused together | **222 +/- 23 nm** |
| Glomerular capillary endothelial basal lamina (kidney) | 374 +/- 44 nm |
| Renal tubule basal lamina (kidney) | 602 +/- 94 nm |

In diabetics: 176 +/- 27, 223 +/- 27 and 316 +/- 62 nm respectively.

**What this changes.** The uncited "~200 nm" is most plausibly the **fused**
double basal lamina, 222 +/- 23 nm. Our 117 nm sits on top of the published
value for a **single** epithelial basal lamina, 121 +/- 11 nm; our 135 nm sits
between the epithelial and the endothelial one. So the "1.5x gap" is most
likely not an error in our measurement but a difference in which structure is
being measured.

**Working hypothesis, not proven:** the two dark lines our profile finds bound
**one** basal lamina, not the fused pair. Structural support for two
distinguishable laminae in exactly this location: Huang TW, *Composite
epithelial and endothelial basal laminas in human lungs*, PMID 362944 (1979) --
in the thin part of the human alveolar septum the "unit" basal lamina is made
of discrete epithelial and endothelial layers in close apposition, with no
structural modification where they meet. Vaccaro & Brody, PMID 7198126 (1981,
rat), describe the same local fusion producing a thin single basement-membrane
gas-exchange surface.

**Limitation.** Only the Weynand abstract was read. It does not state where the
authors placed the membrane boundaries, so our number and theirs may still
follow different conventions. The full text must be checked before this is
claimed as agreement.

---

## Q1b. How did Weynand measure it? (full text obtained 2026-12-16)

The PDF was obtained and the Methods read. This settles the question Q1 left open
and the answer runs in our favour.

**Their protocol.** Autopsy within 9 h; 6 samples of 5 mm3 from the right lung;
2.5% glutaraldehyde, 1% osmium tetroxide, Epon 812; ultrathin sections stained
with uranyl acetate and lead citrate; Zeiss 109 TEM at **7,000x**. Areas of
interest were chosen in semithin sections "based on the presence of well-oriented
capillaries, i.e. which were cut perpendicularly to their long axis". Sixty
pulmonary capillaries were photographed across the 12 subjects. Thickness was
then measured "by delineating on the semiautomatic image analyzer (IBAS,
Kontron), its thickness being selected **at random in six places**", and averaged
per capillary. Reproducibility: coefficient of variation under 5%. Statistics on
log-transformed data (variances were not homogeneous), unpaired t test.

**Three things follow.**

1. **"Both fused" is a separate measured category, not a sum.** Figure 1 labels
   three distinct structures on the same capillary: Ba (alveolar epithelial BL),
   Bc (endothelial capillary BL) and Bac (both fused). They are measured in
   different places of the same vessel -- the thick side where each lamina stands
   alone, and the thin gas-exchange side where the two have fused. Note
   121 + 164 = 285, not 222, so the fused value is genuinely its own measurement.
   This confirms the reading in Q1: the uncited "~200 nm" is the fused structure,
   and our 117 nm is the right order for a single lamina.

2. **Their measurement is NOT corrected for oblique sectioning, and ours is
   closer to the stereological ideal than theirs.** Selecting capillaries cut
   perpendicular to their *long axis* controls the vessel's orientation, not the
   local orientation of the membrane, and "at random in six places" is a direct
   measurement, not an orthogonal intercept. Jensen, Gundersen & Osterby (1979,
   PMID 423237), Gundersen, Jensen & Osterby (1978, PMID 691043) and Cruz-Orive
   (1981, PMID 7005005) all require isotropic random orientation relative to the
   sectioning plane for their corrections to hold -- a condition this protocol
   does not establish. Viana 2022 measured what that costs: direct measurement
   reads **higher** than orthogonal intercept until a non-perpendicularity
   correction is applied. So 121 +/- 11 nm is most likely an **upper bound**.
   Our own SEPARATION is taken along the normal to the straightened centreline,
   i.e. perpendicular to the local membrane by construction. The method
   difference predicts our number should come out at or below theirs -- and it
   does, 117.4 vs 121. The direction of the difference is what the methods
   predict, which is worth stating in the report.

3. **Their own scatter is as large as ours.** The per-subject SDs in table 3 run
   from 16 to 60 nm on a mean of about 120-220 nm. Basement-membrane thickness is
   not one number with measurement noise around it; it is a distribution. That is
   the whole point of Jensen 1979, which reconstructs the *distribution* of
   thickness rather than a mean. **This is direct literature support for P4**: the
   morphotype analysis along the membrane reports the distribution and its
   structure, which the stereology literature says is the right object and which
   none of the eight automated pipelines in Q3 does.

**A real disagreement between the two human-lung EM studies.** Weynand's
discussion records that Vracko, Thorning & Huang (1979, PMID 507532 -- the only
other quantitative human lung BL study, 188 citations) found renal tubular BL to
be **5-6 times** thicker than lung BL, whereas Weynand's own numbers give
602 / 222 = 2.7 times and he reports lung and kidney thickening to be of the same
magnitude. Two studies of the same tissue disagree about two-fold on the
lung-to-kidney ratio. More evidence that method, not tissue, sets the spread.

**Correction to an earlier note in this file.** PubMed tags the record with
publication type "Comment" as well as "Journal Article". The PDF settles it: the
paper runs under the "Clinical Investigations" heading, received 11 June 1998 and
accepted after revision 11 September 1998. It is an original research article and
the numbers are its own. The PubMed tag is misleading; ignore it.

**What is still not settled.** The Methods say thickness was measured by
"delineating" the BL on the image analyser, but not which electron-dense
boundaries the operator traced. So whether their span and our dark-line-to-
dark-line SEPARATION cover the same anatomical structure is still unproven. The
hypothesis stands, better supported but untested.

---

## Q2. Is our spread between pixel-size groups (117 vs 135 nm) large?

**Before.** No reference point. We could only say the difference came from
pixel size and method, not tissue, on the strength of our own downsampling test.

**Found.** Measurement convention dominates published basement-membrane
numbers:

- Das AK, Pickett TM, Tungekar MF (1996), PMID 8672019. Two methods applied to
  the **same ultrathin sections**: 202 +/- 51 nm vs 282 +/- 52 nm by the
  orthogonal intercept method. Limits of agreement -131 to -30 nm; coefficient
  of repeatability 39 nm (orthogonal) and 56 nm (simplified).
- Viana DL et al. (2022), PMID 35012461, DOI 10.1186/s12882-021-02634-1. Direct
  measurement reads higher than orthogonal intercept until a correction for
  non-perpendicular sectioning is applied; after correction 289 +/- 44 vs
  287 +/- 48 nm.
- Edwards K et al. (2009), PMID 18765458, DOI 10.1093/ndt/gfn504. The choice of
  intermediate solvent and embedding resin changes measured GBM thickness
  significantly (differential shrinkage during processing).
- Jensen EB, Gundersen HJ, Osterby R (1979), PMID 423237, 363 citations. The
  theory behind the orthogonal intercept method: reconstructing the membrane
  thickness distribution from orthogonal intercepts measured in random section
  planes. This is the formal convention the field uses and that we do not have.

**What this changes.** Our 18 nm spread between pixel-size groups is small
beside an 80 nm spread between two methods on identical sections. We can now
say that with sources instead of asserting it.

---

## Q3. Who has already automated basement-membrane segmentation, and is lung covered?

**Before.** We knew GBMSeg and CoFi.

**Found.** Eight pipelines, every one of them kidney:

| Work | Approach | Reported |
|---|---|---|
| GBMSeg, arXiv 2406.16271 (2024) | One-shot, training-free; foundation-model feature matching generates prompts for a class-agnostic segmenter | Dice 87.27% from one labelled reference, 2538 TEM images. States thickness measurement is future work |
| CoFi, arXiv 2508.11469 (2025) | Few-shot (3 images) coarse mask -> morphology-aware point prompts -> SAM refinement | Dice 74.54%, 1.9 FPS |
| TEAMKidney, DOI 10.1101/2025.11.05.686793 (2025/26) | Self-training semantic segmentation + TEM-tailored panoptic model | 12 991 TEM images, human and animal; agreement with expert clinical measurements |
| Curti N et al., PMID 40233733, DOI 10.1159/000542658 (2025) | Active semi-supervised CNN + pixel distance matrix for thickness | Pearson R^2 0.85 vs manual; 3-class stratification accuracy 0.76, MCC 0.63, 42 biopsies |
| Yamashita M et al., PMID 40354728, DOI 10.1016/j.cmpb.2025.108842 (2025) | DeepLabV3+ vs U-Net, corrected harmonic mean GBM thickness + podocyte effacement | DeepLabV3+ ICC 0.991 vs consensus ground truth; U-Net ICC 0.881; Bland-Altman bias and limits reported |
| SSPNet, PMID 40292949, DOI 10.3390/s25061829 (2025) | Strip pooling for the elongated shape + edge attention; thickness by skeleton extraction | Ablation per module |
| GCLR, PMID 38042604, DOI 10.1016/j.artmed.2023.102720 (2023) | Self-supervised pretext task (global clustering + local restoration) on 18 928 unlabelled images | Dice 86.56 / 75.56 / 79.41% on the three filtration-barrier substructures |
| Cao L et al., PMID 31019546, DOI 10.1155/2019/1684218 (2019) | Random forest stacks, two-level integration over grey-level ranges | Our own v5-RF is the same family |
| Wu HS, Dikman S, Gil J, PMID 19646774 / 20675608 (2009, 2010) | Semi-automatic: points along the central line, non-linear mapping that **straightens** the curved centre line, distance functions to the edges | Closest published relative of our straightening + profile method |

**What this changes.** Two things to state honestly in the report: (a) our
straightening-and-profile approach has a published predecessor (Wu & Dikman),
and our v5-RF has one too (Cao 2019); (b) **no published pipeline targets
lung** -- every one of these is kidney glomerular basement membrane. The gap we
are filling is real and now documented rather than assumed.

Methodological idea worth borrowing: Yamashita 2025 and Viana 2022 both report
**ICC and Bland-Altman limits of agreement** against expert measurement rather
than Dice alone. That is the same move we made independently in P2 when we
replaced raw overlap with a tolerance metric.

---

## Q4. What is the measurement convention we are missing? (Viana full text, 2026-12-16)

Read through PubMed (PMC8750857,
[DOI 10.1186/s12882-021-02634-1](https://doi.org/10.1186/s12882-021-02634-1)).
This paper states in words what Weynand 1999 does not.

**The boundary convention.** Direct measurement is defined as the distance
between the basal aspect of the endothelial cell membrane and the basal aspect
of the podocyte cell membrane that touches the GBM, taken along uniform
cross-sections; Das et al. 1996 state the rule as the SHORTEST distance between
those two cell membranes. A membrane-to-membrane definition -- the first
explicit one this project has found.

**Protocol**, for comparison with ours and with Weynand's: Jeol 1230 at 80 kV,
~70 nm sections, 2% glutaraldehyde / 1% osmium / PolyBed 812, digital images at
10,000x; 16 direct measurements per glomerulus, at least 3 um apart; the
orthogonal method laid a 150 x 150 mm grid over the image and measured at every
intercept with the subendothelial aspect, median 165 measurements per patient.

**The corrections.** T = (pi/4) * L_0 for direct measurements, and
T = 8/(3*pi) * L_harmonic for orthogonal intercepts, L_0 being the measured
mean. Uncorrected direct readings ran 30% above orthogonal ones; after
correction, 10%. The coefficients of variation were similar (12% direct, 16%
orthogonal), so the gap is not explained by how many measurements were taken.

**What this means for our number, stated carefully.** The pi/4 factor corrects
for the section plane cutting the membrane obliquely in three dimensions.
Measuring along the normal to the straightened centreline fixes the in-plane
geometry only and does nothing about out-of-plane tilt, so on that axis we sit
exactly where Weynand sits: uncorrected. **This corrects an earlier claim in
this file and in CLAUDE.md** that our measurement is "closer to the orthogonal
convention" -- true of the in-plane part only. Since both are uncorrected direct
measurements the same factor applies to each, so the agreement survives
correction: 117.4 x 0.785 = 92 nm against 121 x 0.785 = 95 nm. Applying pi/4 to
our data would have to be justified rather than assumed: the derivation presumes
isotropic orientation of the membrane relative to the sectioning plane, and both
studies trace membranes they have selected.

**A deduction about our two dark lines.** If they were the epithelial and
endothelial plasma membranes bounding the fused barrier -- the Das/Viana
convention transplanted to lung -- SEPARATION should read about 222 nm,
Weynand's fused value. It reads 117-135 nm. **So our lines are not that pair.**
Whatever they are, they bound something smaller than the fused barrier. The
hypothesis narrows without being proved.

---

## Did Valency actually help? Baseline check

The same first question was put to the tools already connected, phrased the
same way, on the same day.

| Tool | Returned | Weynand 1999 found? |
|---|---|---|
| **Valency** (`semantic_search_papers`) | Weynand 1999 at rank 3 of 6, with the nm table in the abstract | **yes** |
| **PubMed** (`search_articles`, "alveolar basement membrane thickness electron microscopy human lung") | 8 records: stress failure in pulmonary capillaries (DOI [10.1152/jappl.1991.70.4.1731](https://doi.org/10.1152/jappl.1991.70.4.1731)), idiopathic pulmonary haemosiderosis ([10.1002/path.1711530309](https://doi.org/10.1002/path.1711530309)), type II pneumocyte culture ([10.1016/0014-4827(86)90347-2](https://doi.org/10.1016/0014-4827(86)90347-2)), a GBM case report ([10.1159/000168685](https://doi.org/10.1159/000168685)), ageing alveolar connective tissue ([10.1007/BF00784351](https://doi.org/10.1007/BF00784351)), mitral stenosis ([10.1016/0167-5273(88)90059-9](https://doi.org/10.1016/0167-5273(88)90059-9)), pig neonatal RDS ([10.1002/path.1711220305](https://doi.org/10.1002/path.1711220305)), interstitial pneumonia ([10.1620/tjem.158.237](https://doi.org/10.1620/tjem.158.237)). **None gives a nanometre value for the human alveolar basement membrane.** | no |
| **Consensus** (free plan, 3 results) | Gehr 1978 (air-blood barrier 2.2 um arithmetic / 0.62 um harmonic -- the whole barrier, not the membrane) and two asthma basement-membrane-zone studies at micrometre scale | no |

Records retrieved from PubMed via its MCP server; DOIs linked above.

Fair reading: PubMed's boolean translation ANDed every term, and a differently
worded query might well surface Weynand 1999. The claim here is narrow and
checkable: **asked the same question the same way, only Valency returned the
paper that carries the number this project needed.** Semantic matching found a
1999 diabetes paper whose title mentions neither "alveolar" nor "thickness" --
keyword search had no reason to rank it.

Cost of the finding: 5 Valency calls, about 10 minutes.

---

## Before / after log

| Question | What the project said before | What it says now | Where it lands |
|---|---|---|---|
| Source of "~200 nm" | "No citation; we cannot explain a 1.5x gap" | Traced to a fused double basal lamina of 222 +/- 23 nm; our value matches a single lamina at 121 +/- 11 nm | CLAUDE.md literature section; REPORT discussion; final summary |
| Is our pixel-size spread large? | Asserted small, no reference | 18 nm vs an 80 nm method-to-method spread on identical sections (Das 1996); processing chemistry alone shifts the number (Edwards 2009) | REPORT discussion |
| Is the approach novel? | GBMSeg and CoFi known | 8 kidney pipelines, including two direct predecessors of our own methods; lung still uncovered | Related-work section; keeps the novelty claim but makes it honest |
| What convention should we measure by? | None found; no paper stated one | Das/Viana: shortest distance between the two bounding cell membranes, plus the (pi/4) and 8/(3pi) corrections for oblique sectioning | Methods and discussion; corrected an overstatement in this file |

Claims in the final report resting on a linked source: before 4 (one of them a
number with no citation behind it), after 16.

---

## Still open

- ~~Weynand 1999 full text~~ **obtained 2026-12-16** (PDF supplied by Mariia after
  Europe PMC returned 403, Karger sat behind a bot check and PubMed listed no PMC
  copy). Methods and consequences are in Q1b above.
- Which electron-dense boundaries Weynand's operator traced when "delineating"
  the BL. Not stated in the paper. Until this is known, our SEPARATION and their
  thickness are not proven to span the same structure.
- Whether our two dark lines are the two cell membranes bounding one basal
  lamina, or the two laminae densae. The literature allows both readings.
  Narrowed by Q4: they are not the pair spanning the fused barrier.
- Whether the (pi/4) correction may legitimately be applied to our data. It
  assumes isotropic membrane orientation relative to the sectioning plane,
  which traced, selected membranes do not obviously satisfy.
- Practical note for the demo app, measured 2026-12-16: published electron
  micrographs with a burned-in scale bar sit at 14-20 nm/px (Schneider 2020
  ~15, Sensors 2025 ~20, Viana 2022 fig. 1 ~14), because a figure is scaled to
  fit a cell on a page. Our work runs at 3.38-5.51 nm/px and excluded 15.61 as
  too coarse. So a third-party figure cannot serve as a measurement demo.
- No lung-specific automated pipeline exists to compare against, so our
  numbers have no external benchmark. Say that plainly.
