Every file the tools write sits next to the image it came from. This page says which file to analyse, and what
the others are for.

## The file to analyse: `*_final.csv`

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
xyUm = [T.X T.Y] * 1.657;     % micrometres, with the image's own pixel size (1.657 µm/px in the lab's projections)
```

Things to know:

- **Both channels share one coordinate system.** The WFA and PV lists of a section are pages of the same image,
  so their `X`, `Y` can be compared directly (for example to find nets around PV cells).
- **Only completed channels have a final list.** A channel still in progress has none.
- **`*_final.stale.csv` is out of date.** It is what a final list becomes when you change a channel after
  completing it. Do not analyse it; complete the channel again.
- **Excluded tissue.** Cells inside exclusion regions are not in the final list. If you normalise counts by area,
  the regions are stored in `<image>.curation.json` as polygons (`regions` → `xy`, in pixels of the original
  image).

## Every file, by tool

### From Cell Discovery (detection)

| File | What it is |
|------|------------|
| `<image>_ECM1_locs.csv` | Every detection: `X`, `Y`, `class`, `score`, `imgName`, `thr`, `rescore`. Read-only input to Cell Curator, never changed by it. |
| `<image>_ECM1_locs_resized.csv` | The same detections in resized-image coordinates (when the image was resized) |
| `<image>.celldataset.json` | The manifest: which models and settings were used, which stages are done |
| `<image>_ECM1_locs.png` | Picture of the detections (only with *Save annotated PNG*) |
| `<image>_resized.tif` | The image as the model saw it (only with *Save final resized image as TIF*) |

### From Cell Curator (curation)

| File | What it is |
|------|------------|
| `<image>_ECM1_curation.csv` | Your decisions: one row per detection (and per cell you added), with label, who and when, flags, notes, moves and merges |
| `<image>_ECM1_curation.journal.csv` | Every change in order, written the moment you make it; replayed after a crash |
| `<image>_ECM1_curation.lock` | Present while a Cell Curator window has the channel open |
| `<image>_ECM1_final.csv` | **The kept cells**, written when you mark the channel complete |
| `<image>_ECM1_final.stale.csv` | An out-of-date final list (see above) |
| `<image>.curation.json` | Shared by all channels of the section: exclusion regions and counts |
| `.provenance\` | Records of completed channels for the lab database |

In the folder you opened in Cell Curator:

| File | What it is |
|------|------------|
| `.cellcuration\holdout_pnn.csv`, `holdout_pv.csv` | Which cells are holdout audit tiles, per stain |
| `.cellcuration\assist_pnn.mat`, `assist_pv.mat` (with `.json`) | The assist models, per stain |
| `.cellcuration\audit_report_<date>.txt` and `.csv` | Saved audit reports |

Temporary caches go to `%LOCALAPPDATA%`, never into your data folder.

## Rules for the files

- **Do not edit the curation files or the manifest by hand.** Cell Curator checks them against each other when it
  opens a channel, and refuses (opens read-only) rather than guess when they do not match.
- **Copy whole folders.** When you back up or move sections, keep each `*_locs.csv` together with its curation
  files and the section's `.curation.json`, and copy the folder you curate in with its `.cellcuration\` folder.
- **Do not copy a folder while Cell Curator has it open.** Close the window first, so nothing is half-written.
- **Running detection again is safe.** Your decisions are re-attached to the new detections by position (see
  [Troubleshooting](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting#you-ran-detection-again-on-a-section-you-had-started)).

---

**Back to:** [Home](https://github.com/dstolz/counting_perineuronal_nets/wiki)
