From a folder of images to a count of nets and PV cells. This assumes the one-time
[Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation) is done. Each step links
to the page with the details.

---

### 1. Put your images in one folder

One TIFF per section, with WFA on page 1 and PV on page 2, anywhere below one parent folder (for example
`D:\HISTOLOGY\SUBJ-ID-1127\<section>\<section>_proj.tif`). Keep `SUBJ-ID-<number>` in the names.

### 2. Open the Dataset Manager

```matlab
addpath('C:\src\counting_perineuronal_nets\customizations')
CellDatasetManager('D:\HISTOLOGY')
```

Every section is listed with status `New (image only)`.

### 3. Open Cell Discovery

Select a section and press **Detect cells…**.

### 4. Set up the page table, once

| Page | Suffix | Detection Model | Rescore Model |
|-----:|--------|-----------------|---------------|
| 1 | `ECM` | `pnn_v2_fasterrcnn_640` | `pnn_v2_scoring_ordinal_regression` |
| 2 | `PV` | `pv_v2_fasterrcnn_640` | `pv_v2_scoring_ordinal_regression` |

Leave *Resize x* at `0` and *Normalize* checked. Set **Device** `cuda:0` (or `cpu`) and **Threshold** `0`.
Cell Discovery remembers all of this. ([Detecting cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells))

![Cell Discovery ready to run](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/discovery_ready.png)

### 5. Start Batch

About 40 seconds per page on a laptop graphics card. When it ends: *Complete: 6 done, 0 skipped, 0 failed*.
Close Cell Discovery; the Dataset Manager scans again and the sections now read `Rescored`.

### 6. Open Cell Curator

In the Dataset Manager select a section and press **Curate…**.
([Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells))

### 7. Review the pages

On each page, click the few tiles that disagree with the proposal, right-click the ones you cannot decide,
press `g`/`b`/`u` on gray-bordered audit tiles, then press **Enter**. Repeat until the Review queue is empty.
([Reviewing pages](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages))

![A page of tiles with a few exceptions marked](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_review.png)

### 8. Check the map

Press **Tab**. Lasso damaged tissue and press `e` to exclude it (do this before completing any channel of the
section); add missed cells with the Add tool (`a`).
([Working on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map))

### 9. Complete the channel

Clear the checklist (flagged cells: label each and press `f` to remove the flag; close pairs) and press **Mark
source complete**. The channel's
`*_final.csv` is written. ([Finishing a section](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section))

![The checklist ready to complete](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_finish_ready.png)

### 10. Next channel

Press **`n`** for the next channel with work, until every section is `Curated` in the Dataset Manager. Each
completed channel has a `*_final.csv` with one row per cell you kept.
([Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files))

### 11. Measure and plot

In the Dataset Manager press **Analyze…**. Cell Analysis measures every kept cell, finds the brain surface,
and plots counts, densities and measurements by section, subject or group; export the tables from there.
([Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells))
