**Cell Analysis** measures every cell you counted and shows how the measurements are spread: within one
section, or across sections grouped by animal, by what the lab database knows about the animal, or by groups
you define. Use it after curating, when you want to ask questions such as *are nets deeper in cortex brighter?*,
*how many PV cells carry a net?* or *does cell density differ between the two groups of animals?*

For each cell it measures

- **where it is**: its distance from the brain surface, its nearest neighbor and the local density;
- **colocalization**: whether a cell of the other channel sits at the same place (a PV cell inside a net), how
  often that would happen by chance, and how bright the other channel is inside the cell;
- **how bright it is**: mean, local background, contrast, signal to noise, total stain;
- **its shape**: area, diameter, axes, aspect ratio, circularity, solidity;
- and for **nets**, the net itself: radius, wall thickness, how empty the center is, how complete and how even
  the wall is.

Nothing here changes your detections or your curation. Those files are only read.

```matlab
CellAnalysis('D:\HISTOLOGY')    % open and scan a folder
CellAnalysis                    % open empty, then Browse... and Scan
```

Or select any section in the [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager)
and press **Analyze…**. Cell Analysis opens on the folder you scanned there.

![Cell Analysis with a histogram of the distance from the brain surface, regions numbered](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_annotated.png)

*Three real sections of two animals, in two groups. The plot shows how deep the nets lie, one histogram per
animal. ① the folder and **Scan**, ② the cell type, which cells and the two distances, ③ one row per section,
④ the buttons for the list: who takes part, groups, the lab database, ⑤ **Measure all**, ⑥ the export buttons,
⑦ what to plot and how to group it, ⑧ the plot, ⑨ the numbers behind the plot, ⑩ the **Section** tab.*

---

## The steps

1. **Scan** the folder (①). The list shows one row per section that has the chosen cell type.
2. **Measure all** (⑤). A channel takes about three seconds. The results are kept beside your data, so you do
   this once; later runs measure only what is new or changed. You can stop and go on another day.
3. Choose a **Plot**, a **Metric** and **Group by** on the *Distributions* tab (⑦). The table under the plot
   holds the numbers.
4. Look at each section's brain surface on the *Section* tab (⑩), and correct it if it is wrong.
5. **Export cells…** or **Export sections…** (⑥) for statistics elsewhere.

`F5` scans, `Ctrl+M` measures the selected sections, `Ctrl+E` exports the cells. Hover over any control for a
description of it.

---

## ② Which cells are analyzed

| Control | Choices |
|---------|---------|
| **Cell type** | **PNN (WFA)** or **PV**: one type is analyzed at a time, and the section's other channel is used for colocalization |
| **Cells** | **Kept cells** (the default): the cells a person kept in [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells), meaning labeled Good, reviewed and outside every exclusion region. A section that was never curated has none. **All detections**: every candidate that is not merged, stale or excluded, reviewed or not. Use it to look at sections before they are curated; at a low detection threshold it includes many false detections. |
| **Coloc. within (um)** | How close a net and a PV cell must be to count as a pair (see [Colocalization](#colocalization)) |
| **Reject near surface (um)** | Leaves out every cell closer than this to the brain surface (see [below](#reject-near-surface)) |

Positions are the curated ones: a cell you moved, added or merged is measured where you put it. Detections
that Cell Curator marked as merged duplicates are never measured.

---

## ③ The list of sections

| Column | Meaning |
|--------|---------|
| **Use** | Uncheck a section to leave it out of the plots and exports |
| **Subject**, **Section** | The animal and section, read from the file name |
| **Group** | Your own group. Type a name in the cell, or select several rows and press **Set group…** |
| **Cells** | Cells of the chosen type and population, without those rejected near the surface |
| **Measured** | `yes`, `no`, or `out of date` (see [Measuring and re-measuring](#measuring-and-re-measuring)) |
| **Surface** | How the brain surface of the section is defined: automatic, every empty area, or traced. `not found` means the picture shows no empty space beside the tissue |

Select a row to see that section on the *Section* tab. Select several rows (`Shift` or `Ctrl`) to measure them
or to give them a group. The text under the list describes the selected section, including its lab database
tags and variables.

## ④ The buttons under the list

| Button | What it does |
|--------|--------------|
| **Use all**, **Use none** | Check or uncheck every section. *Use none*, then check the few to compare, is the quick way to pick a subset. |
| **Set group…** | Gives the selected sections one group name |
| **Import groups…** | Reads groups from a spreadsheet or CSV (see [Grouping](#grouping)) |
| **Check subjects** | Asks the lab database about the animals in the list (see [Lab database facts](#lab-database-facts-tags-and-variables)) |
| **Use by tags** | A box next to them: checks the sections whose animal matches a tag filter |

---

## The Distributions tab

Pick what to look at with the controls above the plot (⑦):

| Control | Meaning |
|---------|---------|
| **Plot** | The kind of picture, below |
| **Metric** | What is measured. Hover over the list for a description of the chosen one |
| **Against** | Only for *Scatter*: the horizontal axis |
| **Group by** | How sections or cells are split into colors (see [Grouping](#grouping)) |
| **One point per** | What counts as one observation: *Cells*, *Sections* or *Subjects* |
| **Sections** | *Checked sections* (across sections) or *Selected section* (within one) |
| **Bin (um)** | Bin width of the depth plots |

### The plots

| Plot | Shows |
|------|-------|
| **Histogram** | How the values are spread. With groups, the share of each group in each bin, so groups of different size compare |
| **Cumulative** | The share of cells at or below each value. The clearest way to compare two groups |
| **Box by group** | Median, quartiles and whiskers per group, with the observations on top when there are few |
| **Metric by depth** | The metric against the distance from the brain surface: a profile per section, and each group's mean with a band of plus and minus one standard error |
| **Cell density by depth** | Cells per mm² of tissue at each depth. The tissue area at each depth is measured in the picture, so empty space does not lower the density |
| **Colocalization** | For each group, how many cells are paired with a cell of the other channel, against chance (see [Colocalization](#colocalization)) |
| **Scatter** | One metric against another, with the Spearman correlation |

![Cell density by depth, one profile per animal](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_density.png)

*Cell density by depth: nets per mm² of tissue at each distance from the brain surface, one profile per animal
(the mean of its sections; the shaded band is the standard error).*

![A box plot of net completeness per section](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_box.png)

*Box by group: how complete the wall of each net is, one box per section.*

![PV cell diameter, one histogram per animal](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_pv.png)

*The same window with **Cell type** set to PV: the diameter of PV cells.*

### What counts as one observation

**One point per** decides what a data point is:

- **Cells**: every cell counts once. Sections with many cells weigh more, and cells of one animal are not
  independent of each other, so use this to look, not to test.
- **Sections**: one value per section, the median of its cells.
- **Subjects**: one value per animal. This is the one to use when the animal is the unit of your experiment.

With more than eight groups the plot draws them all in one color (eight is as many as the eye can tell apart);
the table still lists each group.

### ⑨ The table

Under the plot, one row per group: the number of observations, the cells behind them, mean, standard deviation,
standard error, median, quartiles, minimum and maximum. For the colocalization plot it holds the pair counts and
the chance level instead. Click a column header to sort.

---

## Grouping

**Group by** offers four kinds of groups:

- **From the file names**: *Section*, *Subject*, *Hemisphere*, *Stain*.
- **From the lab database**: *Sex*, *Species*, *Project*, and the animal's tags and variables. These are what
  this computer last heard from the database (see below). Without the database they are empty and everything
  else works the same.
- **Yours**: *Group* (the column in the list) and every column you imported.
- **Colocalized**: splits the cells of each section into those paired with a cell of the other channel and
  those not.

### Your own groups

Type a name in the **Group** column, or select several sections and press **Set group…**. For many animals it
is quicker to **Import groups…** from a spreadsheet or CSV. One column must name the animal (`Subject`,
`SubjectID`, `Animal`) or the section (`Dataset`, `Section`, `Image Filename`). Every other column becomes a
grouping you can choose under **Group by**:

```
Subject,Treatment,Age
1127,noise,P90
1146,sham,P90
```

A section tracker exported as CSV works too. Your groups are kept in `cellanalysis_groups.csv` in the folder you
scanned, so they are there next time and for everyone who opens that folder.

### Lab database facts, tags and variables

In the lab database an animal can carry **tags** (labels such as `cohort:a`, `condition:noise` or a bare word
such as `pilot`) and **variables** (named values such as `age at perfusion` = 92 d or `housing` = pair). They
are set in the lab database's own window, never here.

Press **Check subjects** under the list. It asks the database about the animals named by the file names (a few
seconds), and keeps the answers on this computer. Nothing else in this window talks to the server. After that:

| In the database | Under Group by |
|-----------------|----------------|
| a tag namespace (`cohort:a`, `cohort:b`) | **Tag: cohort**, with the groups `a` and `b` |
| a bare tag (`pilot`) | **Tag: pilot**, with the groups `pilot` and `not pilot` |
| a text variable (`housing`) | **Variable: housing** |
| a number variable (`age at perfusion`) | **Variable: Age at perfusion (d)**, one group per value; it is also offered as the **Metric** and as the horizontal axis of a **Scatter** |

To plot a measurement against a number variable, choose **Scatter**, the measurement as **Metric**, the variable
under **Against**, and **One point per** *Subjects*: each point is the median of one animal's cells at that
animal's value.

**Use by tags** checks the sections by the tags of their animal and unchecks the others. Type a filter and
press Enter. It is the same filter as in the Dataset Manager: tags separated by spaces must all hold, a leading
`-` means "does not have", `cohort:*` means any tag of that namespace, and a bare word is a bare tag.
`cohort:a -qc:fail` checks the sections of cohort a whose animal is not marked as failed. An animal that was
never checked, or that the database does not have, is left out, and the status line at the bottom says when no
animal here carries a tag you typed.

Both exports carry the tags and variables as columns (`Tag_cohort`, `HasTag_pilot`, `Var_age_at_perfusion`).

---

## Colocalization

A section with two channels (WFA and PV) lets you ask three questions.

**Which cells are colocalized?** Nets and PV cells of a section are paired **one to one**: every net and PV cell
no farther apart than **Coloc. within (um)** is a candidate pair, the closest pairs are made first, and a cell
is in one pair at most. A PV cell between two nets belongs to the nearer one, and the number of colocalized
cells is the same whichever channel you look from. Only cells of the chosen population are paired.

To choose the distance, plot the **Histogram** of the metric *Nearest cell of other channel*. True pairs pile
up within a few micrometers and everything else lies far beyond; a dashed line marks your distance. The default,
10 µm, is a good start.

![Distance to the nearest cell of the other channel](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_other_distance.png)

*Distance from each net to the nearest PV cell. The pile at the left is the true pairs; the dashed line is the
distance chosen above.*

**How much is colocalized?** Choose the plot **Colocalization**. For each group it shows the share of the
analyzed cells that have a partner (for example, nets that surround a PV cell), the share of the other channel's
cells that have a partner (PV cells that carry a net), and a gray line for the share chance alone would give.
Bars are the mean of the sections and dots are the sections. The table adds the counts and **x chance**, how
many times above chance the pairing is.

The chance level is measured in the section itself: the other channel is moved sideways by 50 µm (or five times
the colocalization distance, if that is more) in eight directions and the pairing is repeated each time. That
keeps the layers and the local density of the other channel but breaks every true pairing, so what is left is
what density alone gives. A percentage near the gray line means the two channels coincide no more than their
densities make them.

![Colocalization per animal against chance](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_colocalization.png)

*Colocalization per animal: the share of nets with a PV cell, the share of PV cells with a net, and chance.*

**Do colocalized cells differ?**

- **Group by → Colocalized** splits any plot into colocalized and other cells: are nets around PV cells
  brighter, larger, more complete, deeper?
- The metric **Colocalized (fraction)** can be plotted like any other, for example against depth.
- The metrics **Other channel above background** and **Other channel signal to noise** measure the other channel
  inside each cell without any pairing, for example the PV signal inside every net.

![Brightness of nets with and without a PV cell, cumulative](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_cumulative_coloc.png)

*Cumulative plot of net brightness, grouped by **Colocalized**.*

---

## The Section tab

Select a section and open the **Section** tab (⑩) to see it: the picture with its cells colored by the metric
chosen on the Distributions tab, and its **brain surface** drawn in red. Check the surface of every section; it
takes a second. Distances from the surface are only as good as this line.

![One section with its brain surface in red and its cells colored by distance](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/analysis_section.png)

*Section 1A of animal 1127. Red: the brain surface. Dotted blue: an empty area that is not the outside of the
brain (here the dark area on the right), so depth is not measured from it.*

### The brain surface

The distance from the surface is the shortest distance from a cell to the edge between tissue and the empty
space outside it. The edge of the picture is never surface: tissue cut off by the frame simply continues.

**Brain surface** has three settings:

| Setting | Meaning |
|---------|---------|
| **Automatic** | The edge of the largest empty area of the picture. A ventricle or a tear is empty too but is not the outside of the brain, so its edge is drawn dotted blue and does not count |
| **Every empty area** | Every empty area counts, ventricles included |
| **Traced line** | A line you drew yourself |

**To correct the automatic surface**, switch **Pick empty areas** on and click an empty area: its edge is
switched on or off as surface. Use it to switch a ventricle off, or to switch on a part of the outside that a
shred of tissue has cut off from the rest.

**To trace the surface**, press **Trace surface…**, click along the surface and double-click to finish. Trace it
when the picture shows no empty space beside the tissue (the **Surface** column says `not found`), or when
picking cannot fix the automatic surface.

The surface belongs to the section and is shared by its channels. After you change it the section is `out of
date`: press **Measure selected**. Distances are good to a few micrometers and are measured in the plane of the
picture, so where the cortex curves or is cut obliquely, depth is not the same as cortical layer.

### Reject near surface

**Reject near surface (um)** leaves out every cell closer than that many micrometers to the brain surface, for
example the bright rim of stain along the pia, where most detections are not cells. 0 (the default) rejects
none. Rejected cells take no part in anything: the plots, the list, the pairing with the other channel (its
cells near the surface are rejected too), the neighbors and the exports. The tissue that close to the surface is
left out of the tissue area, so densities stay densities of the tissue that is analyzed. A dashed red line on
the Section tab marks the border and red crosses mark the rejected cells.

A section whose surface was not found keeps all its cells; the status line says how many such sections there
are. Changing the distance needs no new measurement, and **your curation is not changed**: in Cell Curator the
cells are as you left them. The plot titles say *at least … um from the surface* while it is on, and the window
remembers the setting.

---

## The metrics

Hover over the **Metric** list for a description of the chosen one. Lengths are in micrometers; brightness is in
the units of the picture as it is stored, unless the name says otherwise.

| Group | Metrics |
|-------|---------|
| **Position** | Distance from brain surface, nearest neighbor, local density (cells of the same channel within 100 µm, per mm²), nearest cell of the other channel, colocalized (fraction), colocalized by chance, long axis against the surface normal |
| **Brightness** | Mean intensity, local background (a ring around the cell), mean above background, contrast, signal to noise, mean divided by the tissue median, integrated intensity, peak above background, the other channel inside the cell |
| **Shape** | Area, equivalent diameter, half-maximum radius, major and minor axis, aspect ratio, perimeter, circularity, solidity, orientation |
| **Nets only** | Net stained area, radius, wall thickness, ring contrast (1 = an empty center), completeness (1 = a closed ring), wall unevenness |

Compare brightness between sections only when they were stained and imaged the same way. *Contrast*, *Signal to
noise* and *Mean / tissue median* are relative to the section and tolerate differences in brightness better than
the raw values.

**How far to trust the shapes.** The picture sets the limit. At about 1.7 µm per pixel a PV cell body is only
about 8 pixels across, so the shape of a single cell is coarse; distributions over hundreds of cells are
meaningful. A cell that runs into a bright neighbor is flagged (`TouchesEdge` in the export) and its size is a
lower bound. A cell with no signal above its background is not outlined (`Segmented` = 0) and has no shape, but
it keeps its position and its brightness.

---

## Measuring and re-measuring

Measuring writes the results beside your data, and a section remembers what it was measured from. The
**Measured** column says:

| Value | Meaning |
|-------|---------|
| `no` | Never measured. **Measure all** (or **Measure selected**, `Ctrl+M`) does it |
| `yes` | Up to date |
| `out of date` | Its curation, its image, its brain surface or the analysis code changed since. Measure it again: only what changed is redone, and cells you did not touch keep their rows |

Changing the **Coloc. within** distance, **Reject near surface**, the plot or the grouping never needs a new
measurement.

## Exports

- **Export cells…** writes one row per cell behind the plot: section, subject, hemisphere, stain, the animal's
  lab database facts, your groups, the cell's `CellID`, position, `score`, `rescore`, label, every metric, the
  partner cell (`PartnerID`, the `CellID` of its partner in the other channel's export, so the two exports can
  be joined pair by pair) and flags such as `Segmented` and `TouchesEdge`.
- **Export sections…** writes one row per section: its tags, the number of cells, cells of the other channel,
  pairs, tissue area, the **Reject near surface** distance and how many cells it rejected, and the median of
  every metric.
- **Save figure…** saves the plot or the map of the visible tab as PNG, PDF or SVG.

## The files it writes

| File | Where | Holds |
|------|-------|-------|
| `<image>_<channel>_metrics.csv` | beside the `_locs.csv` | the measurements of every cell of one channel |
| `<image>.cellanalysis.json` | the section's folder | the brain surface, when each channel was measured and from what, the tissue area at each depth |
| `cellanalysis_groups.csv` | the folder you scanned | your groups |

None of them is needed by the other tools, and you can delete them at any time: measuring writes them again
(only your groups are lost).

---

**Next:** [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files)
**[Home](https://github.com/dstolz/counting_perineuronal_nets/wiki)**
