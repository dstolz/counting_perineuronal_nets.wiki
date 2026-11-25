Most problems show up in one of two places: the **MATLAB Command Window** (Cell Discovery prints every step
there) and **Cell Curator's status bar** (it never opens an error dialog; it says what went wrong at the bottom
of the window). Start by reading those.

Jump to: [Installation](#installation) · [Detection](#detection) · [Curation](#curation) · [Files](#files)

---

## Installation

| Problem | What to do |
|---------|------------|
| **Test env fails**, or "cannot import hydra or torch" | The Python environment is not found or incomplete. Check the spelling of **Conda env name** (`countpnn`), that **conda executable** points at `conda.exe`, and that `pip install -r requirements.txt` finished without errors in that environment. |
| **"No detection model found"**, or the model lists are empty | The model folders (each with a `best.pth`) must sit directly in the repository folder, next to `predict.py`. See [Installation, step 4](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation#4-the-trained-models). |
| **"Device not available"** | Device is `cuda` or `cuda:0` but Python reports no graphics card. Set Device to `cpu`, or reinstall PyTorch with the CUDA build (`--index-url https://download.pytorch.org/whl/cu128`). |
| **Buttons stop responding after updating the code** | Close the tool, type `clear classes` in MATLAB, and open it again. |
| **"Undefined function CellCurator"** (or another tool) | The `customizations` folder is not on the MATLAB path: `addpath('<repository>\customizations')`. |

## Detection

| Problem | What to do |
|---------|------------|
| **No files found** | The **File filter** excludes everything. The default `(?i)\.tif$` matches every `.tif`. Files ending in `_resized.tif` are never listed (they are the tool's own output). |
| **"Invalid directory"** | The folder does not exist (or a network drive dropped). Browse to it again. |
| **Start says a page is named twice** | Two rows of the page table have the same page number. Remove one. |
| **Start says Device, Batch size or Threshold is not valid** | Device is `cpu`, `cuda` or `cuda:0`; Batch size a whole number from 1; Threshold blank or a number from 0 to 1. |
| **Far fewer cells than expected** | Look for the `[SCALE]` line of that page. If it says the file has no calibration, the image was not resized: enter **Resize x** yourself (your µm per pixel ÷ 0.645). Check that **Normalize** is ticked. |
| **A page failed** (red progress line) | The Command Window lists each failed page and why, at the end of the batch. Fix the cause and start again with **Ignore (skip)**: only the missing pages run. |
| **Detection is very slow** | Use a graphics card (`cuda:0`). On a CPU a page takes minutes. |

## Curation

### A section is missing from Cell Curator

Cell Curator lists only sections with at least one `*_locs.csv`. Run detection first, then **Open folder…**
again (or open Curator from the Dataset Manager).

### The checklist still counts a flagged cell after I labelled it

A label does not remove a flag. Open the *Flagged* queue, point at the cell and press `f` to remove the flag
(its label stays).

### "Enter ignored: release it first" / "…on screen for less than 300 ms"

On purpose: a held key repeats about 30 times a second, so each page needs its own press, and a page must be on
screen for 0.3 s before Enter confirms it. Release the key, look, press again.

### The channel opens read-only

The status bar says *"Opened ECM1 of &lt;section&gt; read-only: &lt;reason&gt;"*, and the editing controls are greyed out
(their tooltips say why). Nothing is written.

| Reason in the status bar | What to do |
|--------------------------|------------|
| *"&lt;user&gt; on &lt;computer&gt; (pid N) has had this source open since &lt;time&gt;"* | Another Cell Curator window has it. Close that window. A lock left by a crashed MATLAB on **this** computer is taken over automatically. A lock from **another** computer is always respected; if you are sure nobody there has it open, delete the `<source>_curation.lock` file next to the curation files. |
| *"…another process took the lock at the same moment"* | Close the other window, then open the channel again. |
| The section's shared record (`<section>.curation.json`) cannot be read | It may be open in another program or still syncing (cloud or network drive). Wait and open it again. It is never rebuilt from nothing; if it is damaged, restore it from a backup. |
| *"…the snapshot … matches neither the record … nor any snapshot recorded in the journal"*, or *"…the journal … holds a change … that does not fit the snapshot"* | A curation file was edited by hand or restored from a different copy. Restore the matching set of files from one backup, or start the channel over (below). |
| *"The new locs table has no detections…"* | The detector's `*_locs.csv` is empty. Check the file, or run detection again. |
| *"Only N of the M stored detections matched the new locs…"* | The `*_locs.csv` belongs to a different image or page. Check you are pointing at the right file. |

If another window takes the channel over while you work, the status bar says *"Another session took this source
over; it is read-only here now."* Everything you did until then is saved.

### "The curation snapshot … is missing"

The file `<source>_curation.csv` was deleted or moved, and Cell Curator will not guess which decisions belong
to which cell. Restore the file from a backup, or start the channel over with an empty record. Starting over
renames the old files to `…archived-<time>…` (nothing is deleted); type in MATLAB:

```matlab
st = curation.Store.openCsv('D:\HISTOLOGY\...\<image>_ECM1_locs.csv', struct('Rebuild', true));
st.close();
```

### You ran detection again on a section you had started

Your decisions are kept and re-attached by position. When you open the channel the status bar reports what
changed, for example:

> Detections changed since last time: 1,190 matched, 41 new, 3 kept cells no longer detected (they stay kept;
> see Vanished good), 7 unreviewed no longer detected, 2 new detections right next to reviewed cells (see Close
> pairs).

- **Matched** (within 8 µm): your labels, flags, notes and moved positions stay; the scores are updated.
- **New** detections arrive unreviewed.
- **Vanished good**: kept cells whose detection disappeared. They stay kept and wait in the *Vanished good*
  queue for you to look at.
- **No longer detected, unreviewed**: dropped from the review.
- New detections right next to a reviewed cell appear in **Close pairs**, proposed as "merge into the reviewed
  cell".

Cells you added, moved or merged by hand are never dropped.

### "Score edited cells" does nothing or fails

It needs the Python environment named `countpnn` (see [Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation#3-the-python-environment)).
The status bar says why it could not start. Scoring is optional: a channel can be completed without it.

### The database lamp is grey or orange

The lamp at the bottom right is for the lab database, which is not live yet. **Nothing waits on it**: Cell
Curator works the same whatever it shows. *Not installed* or *off* (grey) means the database client is not set
up on this computer; *offline* (orange) means the server cannot be reached, and records wait on your computer
until it can.

## Files

| Problem | What to do |
|---------|------------|
| **A `*_final.stale.csv` appeared** | You changed a channel after marking it complete, so its final list was renamed to show it is out of date. Finish the changes and mark the channel complete again to write a new `*_final.csv`. |
| **A section is missing from the Dataset Manager** | Clear **Find** and set **Show** to *All datasets*: the list may be narrowed. |
| **The Database column says *needs you*** | Select the section: the channel's row says why (an animal the lab database does not have, a folder outside the folders mapped on this computer). Fix it in **Database…**. |
| **The Database column says *kept here*** | The record is beside the files and was never queued (the database was turned off, or its client was not installed). Press **Queue records**. |
| **Check subjects and Queue records are grey** | Hover over them: the tooltip says whether the lab database client is not installed or the database is turned off on this computer. |
| **Status in the Dataset Manager looks out of date** | Press **Scan**. |
| **I copied a folder and the curation does not show up** | Copy the curation files with the `*_locs.csv` (`*_curation.csv`, `*_curation.journal.csv`, `<section>.curation.json`). Do not copy a folder while Cell Curator has it open. See [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files). |
