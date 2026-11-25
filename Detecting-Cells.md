**Cell Discovery** runs the detection model on every image in a folder and writes, for each channel of each
image, a list of the cells it found (`*_locs.csv`). It is the first step; [Cell
Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) comes next.

Open it with **Detect cells…** in the [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager)
(it opens on the selected section's folder), or type `CellDiscovery` in MATLAB.

![Cell Discovery set up for the lab's two-page WFA/PV projections](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/discovery_annotated.png)

*Cell Discovery ready to run on three real sections. ① the folder to search, ② Python, ③ the images found,
④ which model runs on which page, ⑤ run options, ⑥ Start.*

---

## Before you start: your images

- **One TIFF per section.** Multi-page TIFFs are fine and expected: one stain per page. In the lab's
  projections page 1 is WFA and page 2 is PV.
- **Keep the pixel-size calibration in the file.** Cell Discovery reads it (ImageJ `unit=micron` or the
  standard TIFF resolution tags) and resizes each image so the model sees 0.645 µm per pixel, the size it was
  trained on. Images exported from Fiji/ImageJ keep it.
- **Any folder layout works.** The search goes through every sub-folder, and results are written next to each
  image. One folder per animal, with a sub-folder per section, is what the lab uses:

```
D:\HISTOLOGY\
├── SUBJ-ID-1127\
│   ├── SUBJ-ID-1127IHC_..._1A_L_WFA-PV_Z3_260511_1\
│   │   ├── SUBJ-ID-1127IHC_..._1A_L_WFA-PV_Z3_260511_1_proj.tif
│   │   └── SUBJ-ID-1127IHC_..._1A_L_WFA-PV_Z3_260511_1_proj_roi.roi     (optional, see the map)
│   └── ...
└── SUBJ-ID-1146\
    └── ...
```

Keep `SUBJ-ID-<number>` in the file or folder names: Cell Curator uses it to know which animal a section
belongs to, so that its model is checked, and training data is split, by animal.

---

## Step by step

### ① Choose the folder

**Browse…** to the parent folder (or type it and press **Search**). Every `.tif` below it is listed. The green
label says how many were found and how many are already done, for example `3 files found · 0 done`.

- A file whose pages all have results gets a ✓ and counts as done.
- To process only some files, Ctrl+click them in the list. With nothing selected, all files are processed.
- **File filter (regex)** narrows the search. The default `(?i)\.tif$` matches every `.tif`. The tool's own
  `*_resized.tif` files are never listed.
- **Subject tags** lists only the files of animals that carry given tags in the lab database, so a batch
  detects one cohort. Type, for example, `cohort:a -qc:fail` and press Enter. Tags separated by spaces must all
  hold; a leading `-` means "does not have"; `cohort:*` means any tag of that group; a bare word is a bare tag.
  The animal is the `SUBJ-ID` in the file name. The filter goes by the tags this computer last read, so press
  **Check subjects** first (it asks the lab database about the animals of the found files; a few seconds). A
  file whose animal was never checked, is not in the database, or has no `SUBJ-ID` in its name is **not
  listed** while a filter is set; the green label then adds how many files the filter left out, and its
  tooltip says why. Leave the box empty to list every file. It is not remembered: the window always opens
  with every file listed. Without the lab database client (see [Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation#7-optional-the-lab-database-client)) the box finds nothing, and
  everything else works as usual.

### ② Python (first time only)

Set **Conda env name** to `countpnn` and press **Test env** (see [Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation#6-tell-the-tools-where-python-is)).
The message next to *Start Batch* should read **Environment OK · GPU available**. The check runs again by
itself when you start, unless the three Python fields are unchanged since it last passed.

### ④ Map a model to each page

The page table says, for each page of the TIFF, which model runs on it and how the image is prepared first.
For the lab's two-page WFA/PV projections:

| Page | Suffix | Detection Model | Rescore Model | LSM | Bg radius | Resize x (0=auto) | Snap | Normalize |
|-----:|--------|-----------------|---------------|:---:|----------:|------------------:|:----:|:---------:|
| 1 | `ECM` | `pnn_v2_fasterrcnn_640` | `pnn_v2_scoring_ordinal_regression` | ☐ | 0 | 0 | ☐ | ☑ |
| 2 | `PV` | `pv_v2_fasterrcnn_640` | `pv_v2_scoring_ordinal_regression` | ☐ | 0 | 0 | ☐ | ☑ |

What the columns mean:

| Column | Meaning |
|--------|---------|
| **Page** | The TIFF page this row is for. Single-page images use the row for page 1. Each page may appear in one row only. |
| **Suffix** | Letters added to the result's file name. Page 1 with suffix `ECM` gives `<image>_ECM1_locs.csv`. Letters only: the page number is added for you. |
| **Detection Model** | `pnn_*` for WFA, `pv_*` for PV. `(skip)` leaves the page out. |
| **Rescore Model** | The Stage-2 scorer that grades each detection. Use the ordinal-regression scorer of the same stain; Cell Curator relies on it. `(none)` skips it. |
| **LSM** | Correct the comb-like stripes of a bidirectional laser-scanning microscope first. **LSM options…** tunes it. |
| **Bg radius** | Subtract a smooth background (disk radius in pixels) first. `0` = off. |
| **Resize x** | `0` = work out the factor from the TIFF's calibration (recommended). Type a factor only for an image without calibration. |
| **Snap** | Move each detection to the center of its cell afterwards. Off by default; see [below](#snap-to-center-optional). |
| **Normalize** | Stretch the image's brightness to the range the models were trained on (on by default). |

**Add page** and **Remove page** add and remove rows.

> **Use the same settings for every image of a study.** Counts made with *Normalize* on and off, or at
> different thresholds, are not comparable.

### ⑤ Run options

| Option | What to choose |
|--------|----------------|
| **Device** | `cuda:0` with an NVIDIA graphics card; `cpu` otherwise (much slower). |
| **Batch size** | `1` is safe. Larger is a little faster and uses more graphics memory. |
| **Threshold** | `0` if you will curate the results (keep everything the detector proposes; Cell Curator removes the false ones). Leave it **blank** to use the cut-off stored in the model, if you will use the detections without curating them. |
| **Existing results** | **Ignore (skip)** leaves images that already have results alone, so a stopped batch can simply be started again. **Overwrite** redoes them. |

### ⑥ Start

Press **Start Batch**. The window locks, and the line next to the buttons shows where it is:

![The progress line during a batch](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/discovery_running_bar.png)

The MATLAB Command Window shows every step. For one page of a real section:

```
[SCALE] SUBJ-ID-1127IHC_..._proj  (page 1/2): 1.657 um/px (TIFF calibration) -> resize x2.569 (auto) -> 0.645 um/px
[NORM] SUBJ-ID-1127IHC_..._proj  (page 1/2): p1 = -0.02341 -> 0, p99.9 = 420.1 -> 255
[RUN ] (1/6) SUBJ-ID-1127IHC_..._proj  (page 1/2)
[DONE] (1/6) SUBJ-ID-1127IHC_..._proj  (page 1/2)
[SCORE] SUBJ-ID-1127IHC_..._proj  (page 1/2): rescored 1052 / 1052 point(s)
[CSV ] Saved: X:\HISTOLOGY\SUBJ-ID-1127\...\SUBJ-ID-1127IHC_..._proj_ECM1_locs.csv
```

On a laptop graphics card (NVIDIA RTX 500) the three sections above (six pages, about 9,300 detections) took
**4 minutes**, about 40 seconds per page. On a CPU expect several minutes per page.

When the batch ends the line reads, for example, **Complete: 6 done, 0 skipped, 0 failed**, and every finished
file has a ✓:

![The file list after the batch](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/discovery_done_files.png)

If a page failed, the line turns red and the Command Window lists each failed page with the reason.

### Stopping a batch

- **Stop** finishes the page being processed (detection, scoring and its files), then stops.
- The button then reads **Abort now**: it stops at once and throws away the page in progress. Pages already
  finished are kept.
- Closing the window during a batch asks first.

---

## What you get

Next to each image, for each page you ran:

| File | Contents |
|------|----------|
| `<image>_ECM1_locs.csv` | One row per detection: `X`, `Y` (pixels of the original image), `score`, `rescore`, and a few more columns. **Cell Curator reads this file and never changes it.** |
| `<image>_ECM1_locs_resized.csv` | The same detections in the coordinates of the resized image. Written when the image was resized. |
| `<image>.celldataset.json` | The manifest: which models and settings produced the results (including whether the page was normalized). |
| `<image>_ECM1_locs.png` | A picture of the detections. Only with **Save annotated PNG**. |
| `<image>_resized.tif` | The image as the model saw it (resized, before brightness normalization). Only with **Save final resized image as TIF**. |

See [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files) for the full list.

---

## More about the settings

### Pixel size and resizing

The models were trained on images at 0.645 µm per pixel, and they find fewer cells the further an image is from
that. With **Resize x** at `0` every file is resized by its own calibration; the Command Window shows a
`[SCALE]` line with the pixel size it read and the factor it used. If a file has no calibration, a `[WARN]`
line says so and the page is used as it is: type the factor yourself (your pixel size divided by 0.645). A
factor that leaves the image more than 15% away from 0.645 µm/pixel also gets a `[WARN]` line.

### Brightness (Normalize)

The models were trained on 8-bit images, and the number of cells they find follows the image brightness when an
image is on another scale (16-bit, floating-point projections, a dim acquisition). With **Normalize** checked,
each page's 1st to 99.9th brightness percentiles are stretched to 0–255 before detection; the `[NORM]` line
shows the two values used. Only what the models see changes: your image, the saved TIF and the snap input keep
their original values.

### Snap to center (optional)

**Snap** moves each detection to the center of its cell after detection; the original position is kept in
extra columns (`SNAP_X`, `SNAP_Y`, `SNAP_Shift`, `SNAP_Snapped`). **Snap options…** sets it per page:

- **`oval` preset** (nets): finds the center of the ring, so the point lands in the dark hole even when the net
  is an open arc.
- **`round` preset** (PV cells): the brightness-weighted center of the cell body.
- **Apply to X/Y**: when checked, the snapped position replaces `X`/`Y`. Off, it is only recorded.

Snapping needs the Image Processing Toolbox.

### Display options

**Colormap**, **Auto contrast**, **Dot color** and **Dot size** style the preview figure that opens during a
batch. **Diagnostic mode** pauses after each page and shows the raw page, the image the detector saw and (with
Snap) where each point moved; use it to check new settings on one image.

---

**Next:** [Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells), later
[Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells) ·
Problems: [Troubleshooting](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting#detection)
