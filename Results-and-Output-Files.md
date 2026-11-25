Every file the tools write sits next to the image it came from. This page says which file to analyze, and what
the others are for.

## The file to analyze: `*_final.csv`

For each channel you marked complete in Cell Curator there is one **final list**, for example:

```
SUBJ-ID-1127IHC_..._1A_L_WFA-PV_Z3_260511_1_proj_ECM1_final.csv     WFA (PNN) cells kept
SUBJ-ID-1127IHC_..._1A_L_WFA-PV_Z3_260511_1_proj_PV2_final.csv      PV cells kept
```

One row per kept cell, with `X`, `Y` (pixels of the original image), `class`, `score`, `imgName`, `thr`,
`rescore` and `CellID`. **The number of rows is the count.** See [what is in the final
list](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section#what-is-in-the-final-list).

Reading one in MATLAB:

```matlab
T = readtable('...\<image>_ECM1_final.csv');
nNets = height(T);
xyUm = [T.X T.Y] * 1.657;     % micrometers, with the image's own pixel size (1.657 µm/px in the lab's projections)
```

Things to know:

- **Both channels share one coordinate system.** The WFA and PV lists of a section are pages of the same image,
  so their `X`, `Y` can be compared directly (for example to find nets around PV cells).
- **Only completed channels have a final list.** A channel still in progress has none.
- **`*_final.stale.csv` is out of date.** It is what a final list becomes when you change a channel after
  completing it. Do not analyze it; complete the channel again.
- **Excluded tissue.** Cells inside exclusion regions are not in the final list. If you normalize counts by area,
  the regions of kind `exclude` are stored in `<image>.curation.json` as polygons (`regions` → `xy`, in pixels of
  the original image). To get cell **measurements** (brightness, depth from the brain surface, neighbors,
  colocalization) rather than counts, use [Cell Analysis](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells), which reads these lists for you.

## Every file, by tool

### From Cell Discovery (detection)

| File | What it is |
|------|------------|
| `<image>_ECM1_locs.csv` | Every detection: `X`, `Y`, `class`, `score`, `imgName`, `thr`, `rescore`. Read-only input to Cell Curator, never changed by it. |
| `<image>_ECM1_locs_resized.csv` | The same detections in resized-image coordinates (when the image was resized) |
| `<image>.celldataset.json` | The manifest: which models and settings were used (including how the image was prepared), which stages are done |
| `<image>_ECM1_locs.png` | Picture of the detections (only with *Save annotated PNG*) |
| `<image>_resized.tif` | The image as the model saw it (only with *Save final resized image as TIF*) |

### From Cell Curator (curation)

| File | What it is |
|------|------------|
| `<image>_ECM1_curation.csv` | Your decisions: one row per detection (and per cell you added), with label, who and when, flags, notes, moves and merges. Each cell keeps a stable `CellID`, so your decisions survive running detection again |
| `<image>_ECM1_curation.journal.csv` | Every change in order, written the moment you make it; replayed after a crash |
| `<image>_ECM1_curation.lock` | Present while a Cell Curator window has the channel open |
| `<image>_ECM1_curation.archived-<time>.csv` (and `…journal.archived-<time>.csv`, `…record.archived-<time>.json`) | The old record of a channel you started over; nothing is deleted when you do |
| `<image>_ECM1_final.csv` | **The kept cells**, written when you mark the channel complete |
| `<image>_ECM1_final.stale.csv` | An out-of-date final list (see above) |
| `<image>.curation.json` | Shared by all channels of the section: exclusion regions and, per channel, the counts and whether it is complete |
| `.provenance\` | The record of each completed channel for the lab database (kept beside the files whether or not the database is in use) |

### From Cell Analysis (measurements)

Cell Analysis only reads the curation files; it never changes them. It writes three kinds of file, all of which
can be deleted at any time (**Measure all** makes them again):

| File | What it is |
|------|------------|
| `<image>_ECM1_metrics.csv` | One row per measured cell of the channel, beside its `_locs.csv`: `CellID`, `X`, `Y`, `score`, `rescore`, `Label`, `Reviewed`, `Kept`, `InTissue`, `InAnalysis`, `SurfaceDistUm` (distance from the brain surface), `AxisToSurfaceDeg`, the brightness and shape measurements, `Segmented` and `TouchesEdge`. Rows are keyed by `CellID`, and a re-measure keeps the rows of cells that did not change |
| `<image>.cellanalysis.json` | In the section's folder, shared by its channels: how the brain surface is defined (automatic, every empty area, or the line you traced, with the areas you switched on or off), and for each channel when and from which files it was measured and the tissue area at each depth |
| `cellanalysis_groups.csv` | In the folder you scanned: your own groups (one row per section: `Dataset`, `Subject`, `Group`, and any columns you imported) |

A channel is **out of date (stale)** when its image, `_locs.csv` or curation files, or the section's surface, or the
tools themselves, changed since it was measured; **Measure** then redoes only the cells that changed. What the lab
database says about an animal (sex, species, tags, variables) is never stored in these files: it is read again
from this computer's copy each time. **Export cells…** and **Export sections…** in Cell Analysis write the tables
you analyze elsewhere (they are saved where you choose); see [Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells#exports).

In the folder you opened in Cell Curator:

| File | What it is |
|------|------------|
| `.cellcuration\holdout_pnn.csv`, `holdout_pv.csv` | Which cells are holdout audit tiles, per stain |
| `.cellcuration\assist_pnn.mat`, `assist_pv.mat` (with `.json`) | The assist models, per stain |
| `.cellcuration\audit_report_<date>.txt` and `.csv` | Saved audit reports |

Temporary caches go to `%LOCALAPPDATA%`, never into your data folder.

## Rules for the files

- **Do not edit the curation files, the analysis files or the manifest by hand.** Cell Curator checks them against each other when it
  opens a channel, and refuses (opens read-only) rather than guess when they do not match.
- **Copy whole folders.** When you back up or move sections, keep each `*_locs.csv` together with its curation
  files and the section's `.curation.json`, and copy the folder you curate in with its `.cellcuration\` folder. Also copy `*_metrics.csv` and `<image>.cellanalysis.json` if you want to keep the measurements.
- **Do not copy a folder while Cell Curator has it open.** Close the window first, so nothing is half-written.
- **Running detection again is safe.** Your decisions are re-attached to the new detections by position (see
  [Troubleshooting](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting#you-ran-detection-again-on-a-section-you-had-started)).

---

**Back to:** [Home](https://github.com/dstolz/counting_perineuronal_nets/wiki)
