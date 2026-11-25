The **Cell Dataset Manager** is the place to start and to come back to. Point it at the folder that holds your
sections and it lists every one of them with how far it has got (detected, in curation, curated, recorded in
the lab database), previews the image with its cells, and opens
[Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells),
[Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) or
[Cell Analysis](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells) on the section you
pick.

```matlab
CellDatasetManager('D:\HISTOLOGY')    % open and scan a folder
CellDatasetManager                    % open empty, then Browse... and Scan
```

![The Dataset Manager with one section curated, one in curation and one only detected](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_annotated.png)

*Three real sections: one curated, one in curation, one only detected. ① the folder and **Scan**, ② totals
for the whole folder, ③ finding the section to work on, ④ one row per section, ⑤ the selected section and its
channels (sources), ⑥ the buttons that open the other tools, ⑦ the image preview: here both pages merged, WFA
in magenta and PV in green, with a dot for every detection, ⑧ the lab database (**Check subjects**, **Queue
records**, **Database…** and the lamp).*

---

## ① Scanning a folder

Type or **Browse…** to the parent folder and press **Scan** (or Enter, or `F5`). Every folder below it is
searched. The Manager finds sections by their images and `*_locs.csv` files, so no setup is needed. Scan again
whenever files have changed outside the tools; when you close Cell Discovery, Cell Curator or Cell Analysis
after opening it from here, the Manager scans again by itself and keeps your selection. A scan that takes more
than about a second shows a progress window with **Cancel** (canceling leaves the list as it was).

## ② The totals

Across the whole folder, whatever the list below is narrowed to: the number of sections (*Datasets*), how
many of them still have no detections (*To detect*), channels (*Sources*) and detections, the share of all
cells a person has reviewed, how many channels are marked complete (*Sources curated*), the kept cells, and
how many completed channels are in the lab database.

## ③ Finding the section to work on

- **Find**: type words; only sections with every word in their name, subject, section, folder or status (or
  in the lab database tags and variables of their animal) stay listed. `1127 curating` lists the sections of
  animal 1127 that are in curation. `Ctrl+F` puts the cursor there.
- **Tags**: a filter of lab database tags; press Enter. `Ctrl+T` puts the cursor there. Tags separated by
  spaces must all hold, a leading `-` means "does not have", `cohort:*` means any tag of that namespace, and a
  bare word is a bare tag. `cohort:a -qc:fail` lists the sections of cohort a whose animal is not marked as
  failed. It goes by what **Check subjects** last read (see ⑧): while a filter is set, a section whose animal
  was never checked, is not in the database, or has no animal in its file name is not listed. The status line
  says when no animal here carries a tag you typed.
- **Show**: *All datasets*, *To detect* (an image, no detections yet), *To curate* (detected, nothing
  reviewed), *In curation*, *Curated*, or *Database: not sent* (a completed channel whose current state was not
  sent from this computer).
- **Next to curate** (`Ctrl+E`): selects the next listed section that is not finished, and in it the first
  unfinished channel. Then press **Enter**.
- **Export report…**: writes a CSV with one row per channel of every section found: subject, section,
  detections, reviewed, Good, Bad, Uncertain, kept, complete, status, the lab database state, the animal's
  tags and variables (once checked), and the path of the channel's `_final.csv`. Use it to see what is left,
  or as the table to start an analysis from.

## ④ The sections

One row per section:

| Column | Meaning |
|--------|---------|
| **Subject**, **Section** | The animal and the section and hemisphere, read from the file name. Empty when the name does not follow the lab's convention. A subject in red is not in the lab database (see ⑧) |
| **Name** | The image name (widen the window or the column to see it all; the selected section shows it in full below) |
| **Sources**, **Detections** | Channels with detections, and detections in all of them |
| **Rescored** | Channels with Stage-2 scores out of channels found, for example `2/2` |
| **Reviewed %** | Share of the section's cells you have decided (a QC file from the old tools counts until the channel is opened in Cell Curator) |
| **Curated** | Channels marked complete in Cell Curator, for example `1/2` |
| **Kept** | Kept cells: labeled Good by a person, reviewed, outside every exclusion region |
| **Status** | `New (image only)` → `Detected` → `Rescored` → `Curating` (review started in Cell Curator) → `Curated` (every channel marked complete). `Reviewed` is a section reviewed only in the old QC tool, and `Partial` is a mix of states |
| **Database** | Where the lab database records of the completed channels are (see ⑧), for example `2 sent` or `1 waiting` |
| **Tags** | The tags the animal carries in the lab database (`cohort:a pilot`), as **Check subjects** last read them. Empty before that |

Click a column header to sort. **Enter** or a **double-click** opens the section in Cell Curator (Cell
Discovery when it has no detections yet).

Each section is listed once. (Until 24 November 2026 the lab's file names made every section appear twice,
once as an image on its own.)

## ⑤ The selected section

Click a section to see it described in words (subject, section, hemisphere, stain, image, folder, progress)
and its channels: the page each came from, its detections, whether it was rescored, how many cells were
reviewed, labeled Good and Bad, and kept, whether the channel is marked complete, and its lab database
record. The **Legacy** column says what the two older tools left behind, if anything (a QC file, a resolved
locs file); Cell Curator imports both the first time it opens the channel. The text above the channels also lists the
animal's lab database variables (`Age at perfusion = 92 d; housing = pair`) once you have used **Check
subjects**. Click a channel to open that one with **Curate…**; a double-click on it opens it directly.

## ⑥ Opening the other tools

| Button | What it does |
|--------|--------------|
| **Detect cells…** | Opens [Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) already searching this section's folder. |
| **Curate…** | Opens [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) on the whole folder you scanned, showing the selected section (and the selected channel, if you clicked one). You can then go on from one section to the next without coming back. **Enter** in the list does the same. |
| **Analyze…** | Opens [Cell Analysis](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells) on the whole folder you scanned: measurements of every cell and their distributions within and across sections. |
| **Set active locs…**, **Set active image…** | Choose which file counts when a section has several versions of it (for example the raw, projected or resized image). Rarely needed. Cell Discovery, the exports and this window read the file you pick; Cell Curator always reads the detector's own `*_locs.csv`. |
| **Open folder**, **Open manifest** | Show the section's folder, or its manifest file. |

## ⑦ The image preview

The preview appears a moment after you stop moving through the list, and a section you looked at before comes
back at once.

- **View**: *Individual pages* shows each page in gray; *Colorized composite* tints the pages and merges them.
- **Scroll** to zoom at the pointer and **drag** to pan; the pages of one image zoom and pan together, so the
  same region of every channel stays side by side. **Double-click** a picture to open it full size in its own
  window; right-click for *Fit whole image*. The scale bar comes from the TIFF's calibration and follows the
  zoom.
- **Cell locations** draws a dot for every detection (on individual pages, only that page's channel; the
  composite shows every channel). **Color** chooses how:

| Color | Dots colored by |
|--------|------------------|
| **Uniform** | one color per channel |
| **By page** | the page's tint (matches the composite) |
| **By rescore** | the Stage-2 rescore. Its color key runs from 0 to 1. The ordinal-regression scorers give values from about −7 to +7, so nearly every dot ends up at one end of the key: blue for values of 0 or less, red for 1 or more. |
| **By class** | your labels from Cell Curator: Good, Bad, Uncertain; gray for cells not reviewed yet. Merged duplicates are not drawn. |

![A curated section with its two pages colored by class](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_curated.png)

*The curated section with **By class** coloring: each page shows its own channel's labels.*

## ⑧ The lab database

When you mark a channel complete in Cell Curator, a record of that curation is written beside its files and,
on a computer set up for the lab database, queued to be sent. The Manager shows where those records are.
Nothing depends on the database: without it every tool works the same, and the buttons say what is missing.

| Database column | Meaning |
|-----------------|---------|
| *(empty)* | No record: no channel of the section is marked complete |
| **kept here** | The record is beside the files and not in this computer's outbox: the database was turned off here, its client is not installed, or the record was made on another computer |
| **waiting** | In the outbox; sent when the server answers |
| **sent** | Sent to the lab database from this computer |
| **needs you**, **refused** | Waits for a person, or was refused. Select the section: the channel's row says why. Fix it in the Database window |
| **(changed since)** | You went on curating after the record was made. Marking the channel complete again records the new state |

At the right end of the status bar:

- **Check subjects** asks the lab database which of the animals named by the file names it has, and for their
  tags and variables (a few seconds at most; the only time the Manager talks to the server). An animal it does
  not have is shown in red: its records wait in the outbox until the animal is added to the database or
  assigned in the Database window. The answers are remembered, so later scans show them without asking. The
  tags fill the **Tags** column and are what the **Tags** filter goes by. Tags and variables are set in the lab
  database's own window, not here; [Cell Analysis](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells)
  groups and plots by them.
- **Queue records** puts records that are only *kept here* into the outbox (for curation done while the
  database was turned off, or before its client was installed).
- **Database…** and the lamp open the window every lab toolbox shares: the server, your login, the folders
  mapped on this computer, and the outbox. The Database column follows the outbox while records are sent. A button that is gray says why in its
  tooltip: the client is not installed, or the database is turned off on this computer.

![One section with both records sent, and one whose record waits to be sent](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_database.png)

*The first section's two records were sent; the selected section's WFA channel has just been marked complete
and its record waits in the outbox (the lamp counts it).*

---

## The manifest

Next to each image the tools keep a small file, `<image>.celldataset.json`, recording which models and settings
produced the results and which stages are done. A scan brings it up to date from the files that are actually
there, so it cannot drift out of date (and a scan of a folder where nothing changed writes nothing). You never
need to edit it; if you delete it, the next scan rebuilds it and only the history of settings is lost.

---

**Next:** [Detecting cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) ·
[Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) ·
[Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells)
