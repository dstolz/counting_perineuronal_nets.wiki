The words the tools and this wiki use, in the order you meet them.

### Images and data

- **Section** (the Dataset Manager says **dataset**): One image of one tissue section, usually a `.tif`, together with every file the tools make from it. In the lab's data a section is a two-page projection such as `SUBJ-ID-1127…_proj.tif`.
- **Page** and **channel**: A multi-page TIFF stores one stain per page. In the lab's projections page 1 is WFA (perineuronal nets) and page 2 is PV (parvalbumin).
- **Source**: One channel of one section: the unit you detect, review and complete. It is named by the *suffix* you chose in Cell Discovery plus the page number, for example **ECM1** (WFA, page 1) and **PV2** (PV, page 2).
- **Pixel size**: Micrometers per pixel. The models were trained on images at **0.645 µm/pixel**; Cell Discovery resizes each image to that size before detection, using the calibration stored in the TIFF.

### What the models produce

- **Detection** (also *candidate*): A position where the detector thinks a cell is: one row of a `*_locs.csv` file.
- **score**: The detector's own confidence in a detection, 0 to 1.
- **rescore**: The Stage-2 scorer's grade of a detection, made from a small crop around it. The scorer was trained on how many of seven human raters marked each cell, so a higher rescore means more raters would call it a cell. With the ordinal-regression scorers the value is not 0 to 1: in the lab's data it runs from about −7 to +7, and the point where four of seven raters would agree is near −0.2 for WFA and −0.4 for PV.
- **Threshold**: The lowest detector score Cell Discovery keeps. `0` keeps everything the detector proposes (high recall), which suits curation: false detections are quick to reject, missed cells are slow to add.

### Curation

- **P(Good)**: Cell Curator's estimate that a detection is a real cell. At first it is worked out from the rescore; once you have labeled enough cells, the [assist model](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit) takes over.
- **Page**: A screenful of crop tiles in Cell Curator. All tiles of a page come from one band of P(Good) and share one **proposed label**.
- **Proposed label** (page default): Good or Bad: what **Enter** gives every tile of the page that you did not touch.
- **Exception**: A tile you mark differently from the page's proposal. Reviewing by exception means you only click these.
- **Label**: Your decision about a cell: **Good** (a real cell, counted), **Bad** (not a cell), or **Uncertain** (not counted, kept for a second look).
- **Flag**: A marker meaning "come back to this" (`f`). A flagged cell waits in the *Flagged* queue; before the source can be completed, give it a label and press `f` again to remove the flag.
- **Audit tile** (gray border): A tile shown without a proposal, which you must decide yourself. Audit tiles measure how reliable bulk confirmation is and how good the assist model is. See [audit tiles](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages#audit-tiles-gray-border).
- **Exclusion region**: An area of the section you do not want counted (a fold, a tear, a damaged edge). It applies to every channel of the section.
- **Reference strip**: An ImageJ ROI (`<image>_roi.roi`) drawn on the map as a dashed outline, for orientation only.
- **Close pair**: Two kept cells so close together (within 16.6 µm) that they may be one cell found twice.
- **Merge**: Telling the tool that several detections are one cell: the highest-scored one is kept and the others are marked as merged into it (not as Bad).
- **Sweep**: An optional pass over the whole section to add cells the detector missed. Only needed for sections that will be used to retrain the detector.
- **Kept cell**: A cell that counts: labeled Good by a person, not merged away, and not inside an exclusion region.
- **Complete**: A source whose review is finished. Marking it complete writes its **final list**, `<source>_final.csv`.

### Analysis

- **Cell Analysis**: The window that measures every kept cell and plots the results by section, subject or group. See [Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells).
- **Cell type**: PNN (WFA, the `ECM` channel) or PV. Cell Analysis works on one cell type at a time.
- **Metric**: One measurement of a cell: its distance from the brain surface, its brightness (mean, contrast, signal to noise, ...), its shape, its nearest neighbor, the shape of a net's ring. Choose one in the **Metric** list; hovering over it describes it.
- **Brain surface**: The edge between the tissue and the empty space outside it, found automatically on each section and shared by its channels. You can correct it (switch empty areas on or off) or trace it by hand. The edge of the picture is never surface.
- **Depth** (*distance from the surface*): The shortest distance from a cell to the brain surface, in micrometers, in the plane of the picture. It is not the same as cortical layer where the cortex is curved or cut obliquely.
- **Reject near surface**: A distance below which cells are left out of every plot and export (the bright rim along the pia, for example). 0 = off. It does not change your curation.
- **Colocalization**: A cell of one channel with a cell of the other channel within a set distance (10 µm by default); cells are paired one to one. The **chance level** shows how often that would happen by chance (the other channel moved aside by 50 µm).
- **Group** (*Group by*): What a plot compares: the sections, the animals, hemisphere, stain, a lab database tag or variable, or groups you typed or imported.
- **Measured / out of date (stale)**: A section is *measured* when its measurements were made from the files as they are now. It is *out of date* when something changed since (more cells reviewed, a new detection, another surface, a new version of the tools); **Measure** makes it current again, measuring only what changed.

### The lab database

- **Lab database** (CarasLabDB): The lab's shared record of animals and of what was done to them. Optional: the tools work the same without it. See [Installation, step 7](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation#7-optional-the-lab-database-client).
- **Subject**: The animal, named by the `SUBJ-ID-<number>` in the file name.
- **Tag**: A label of a subject in the lab database, such as `cohort:a` (a *namespace* `cohort` and a value `a`) or a bare word such as `pilot`. Used to filter lists (`cohort:a -qc:fail`) and to group plots.
- **Variable**: A named value of a subject in the lab database, such as `age at perfusion` = 92 d or `housing` = pair. Text variables group plots; number variables can also be plotted against.
- **Check subjects**: The button that asks the lab database which animals it has and what their tags and variables are. The answers are kept on this computer; everything else reads them from there.
- **Record**: What the tools send to the lab database when you mark a channel complete: which files, what was done. The Dataset Manager's **Database** column shows where it is: *kept here* (beside the files only), *waiting* (in this computer's outbox), *sent*, *needs you* (waits for a person, for example an animal the database does not have), or *refused*. *Held* is the lab database's own word for *needs you*.

### Behind the scenes

- **Curation files**: Where Cell Curator saves your decisions, next to the detector's file: `*_curation.csv`, a journal, and `<section>.curation.json`. See [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files).
- **Manifest**: A small file next to each image (`<section>.celldataset.json`) in which the tools record what was done to it and with which settings. You never edit it.
- **Analysis files**: What Cell Analysis keeps beside your data: `*_metrics.csv` (the measurements), `<section>.cellanalysis.json` (the brain surface and when each channel was measured) and `cellanalysis_groups.csv` (your groups). They can be deleted at any time. See [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files).
