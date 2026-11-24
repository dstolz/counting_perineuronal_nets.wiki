The **Cell Dataset Manager** is the place to start and to come back to. Point it at the folder that holds your
sections and it lists every one of them with how far it has got (detected, curating, curated), previews the
image with its cells, and opens [Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells)
or [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) on the section you
pick.

```matlab
CellDatasetManager('D:\HISTOLOGY')    % open and scan a folder
CellDatasetManager                    % open empty, then Browse... and Scan
```

![The Dataset Manager after detection, with the colour composite of one section](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_annotated.png)

*Three real sections after detection. ① the folder and **Scan**, ② totals for the whole folder, ③ one row per
section, ④ the channels (sources) of the selected section, ⑤ the buttons that open the other tools, ⑥ the
image preview: here both pages merged, WFA in magenta and PV in green, with a dot for every detection.*

---

## ① Scanning a folder

Type or **Browse…** to the parent folder and press **Scan** (or Enter). Every folder below it is searched. The
Manager finds sections by their images and `*_locs.csv` files, so no setup is needed. Scan again whenever
files have changed outside the tools; when you close Cell Discovery or Cell Curator after opening it from here,
the Manager scans again by itself.

## ② The totals

Across the whole folder: the number of sections (*Datasets*), channels (*Sources*) and detections, and how
many channels have been detected, rescored and reviewed.

## ③ The sections

One row per section:

| Column | Meaning |
|--------|---------|
| **Name** | The image name (hover or widen the column to see it all) |
| **Pages**, **Sources** | Pages in the TIFF; channels with detections |
| **Detections** | Detections in all its channels |
| **Detection**, **Rescoring**, **Review** | Channels done out of channels found, for example `2/2` |
| **Status** | `New (image only)` → `Detected` → `Rescored` → `Curating` (review started in Cell Curator) → `Curated` (every channel marked complete) |

Click a column header to sort.

> **Each section is listed twice.** With the lab's file names (`…_proj.tif` beside `…_proj_ECM1_locs.csv`)
> the Manager shows every section once with its channels and once more as an image on its own, with 0 sources
> and status `New (image only)`. Use the row with sources; the other can be ignored. Cell Curator lists each
> section once.

The *Nbr resolution* column belongs to an older tool that Cell Curator replaces; it stays `0/…`.

## ④ The selected section

Click a section to see its channels: the page each came from, its number of detections, whether it was
resized and rescored, and, once you curate it, how many cells were reviewed and labelled Good and Bad. The
lines above the table give the image and manifest paths.

## ⑤ Opening the other tools

| Button | What it does |
|--------|--------------|
| **Detect cells…** | Opens [Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) already searching this section's folder. |
| **Curate…** | Opens [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) on the whole folder you scanned, showing the selected section (and the selected channel, if you clicked one). You can then go on from one section to the next without coming back. |
| **Set active locs…**, **Set active image…** | Choose which file counts when a section has several versions of it. Rarely needed. Cell Curator always reads the detector's own `*_locs.csv`. |
| **Open folder**, **Open manifest** | Show the section's folder, or its manifest file. |

The **Legacy: resolve…** and **Legacy: QC…** buttons open two older tools that Cell Curator replaces. Do not
use them on a section you are curating in Cell Curator: the older resolver edits `*_locs.csv`, and Cell Curator
would then see the detections as changed.

## ⑥ The image preview

- **View**: *Individual pages* shows each page in grey; *Colorized composite* tints the pages and merges them.
- Click a picture to open it full size, where you can zoom and pan. The scale bar comes from the TIFF's
  calibration.
- **Cell locations** draws a dot for every detection. **Colour** chooses how:

| Colour | Dots coloured by |
|--------|------------------|
| **Uniform** | one colour per channel |
| **By page** | the page's tint (matches the composite) |
| **By rescore** | the Stage-2 rescore. Its colour key runs from 0 to 1. The ordinal-regression scorers give values from about −7 to +7, so nearly every dot ends up at one end of the key: blue for values of 0 or less, red for 1 or more. |
| **By class** | your labels from Cell Curator: Good, Bad, Uncertain; grey for cells not reviewed yet. Merged duplicates are not drawn. |

![After curating one channel: the WFA page coloured by class](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_curated.png)

*The same section after its WFA channel was curated, with **By class** colouring.*

---

## The manifest

Next to each image the tools keep a small file, `<image>.celldataset.json`, recording which models and settings
produced the results and which stages are done. It is rewritten on every scan from the files that are actually
there, so it cannot drift out of date. You never need to edit it; if you delete it, the next scan rebuilds it
and only the history of settings is lost.

---

**Next:** [Detecting cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) ·
[Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells)
