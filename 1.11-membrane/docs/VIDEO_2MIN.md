# LaminaCaliper: 2-minute video

About 200 words of speech: 2 minutes with room for the clicks. Record the screen first, add the voice after;
it is much easier than doing both at once.

## Before recording

1. Start the app (command in `PRESENTATION.md`, part 0).
2. Use a **new browser window with the sidebar and bookmarks bar hidden** (Safari: View menu), so
   your study tabs are not in the video. Light theme.
3. Open two tabs and load them once: **Lung → Image 44 (TEST)** (also open its Measurements tab
   once), and **Kidney or other → Mouse kidney**.
4. Record with Cmd + Shift + 5 ("Record Selected Portion"), around the page only.

## Script

| Time | On screen | Say |
|---|---|---|
| 0:00-0:15 | `results/figures_final/01_structure_is_real.png`, full screen | "Under every layer of cells lies a basement membrane, about a tenth of a thousandth of a millimetre thick. It changes in diabetes, kidney disease and cancer, and it is usually measured by hand, at only a few places." |
| 0:15-0:35 | Tab 1, image 44, top of **Summary**: move the mouse down the four steps on the left, then over the numbers | "LaminaCaliper measures it at hundreds of places. Choose the tissue, the image, the scale and the line. The measurement is not a trained model: it reads the brightness across the membrane and finds its two dark lines." |
| 0:35-0:50 | Hover **?** next to Separation, so the formula shows | "This image was never used while we built the tool. It reads 123 nanometres, and every number shows its formula." |
| 0:50-1:10 | Scroll to the coloured picture, then press **?** on a "thinner" item under Look here | "It points to where to look: thicker, thinner, or possibly broken, with what published studies link to such a change. It does not diagnose." |
| 1:10-1:25 | **Measurements** tab, scroll to the slider and drag it | "And nothing is hidden. Any single value can be checked on the image itself." |
| 1:25-1:40 | Tab 2, kidney **Summary** | "A kidney membrane looks different, one dark band instead of two lines, so we added a second, experimental rule." |
| 1:40-2:00 | Tab 1, **Method & tests**, the table of three images | "On three unseen lung images the app agreed with the doctor within 5 nanometres, on two of them clearly better than random lines. It still misses some membrane and many breaks. It is a research tool that shows an expert where to look first." |

## If you run over

Cut the kidney row (15 s), then the slider row.

## Numbers used, and where they come from

123 nm: the app on TEM 44. Within 5 nm, "two of three": `results/test_final/test_final.csv`
(+4.4, +2.4, -4.5 nm on the same stretches; random lines further off in 100%, 100%, 70% of trials).
