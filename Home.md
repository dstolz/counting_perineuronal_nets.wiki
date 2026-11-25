# Counting perineuronal nets and PV cells

This wiki is for people who **count perineuronal nets (PNNs, WFA stain) and parvalbumin (PV) cells** in
fluorescence images of brain sections with the lab's MATLAB tools. You do not need to write code or use
the command line: a deep-learning model finds the cells, and you check its work in a window built for
reviewing thousands of cells quickly.

![A page of real WFA detections in Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_review.png)

*Cell Curator showing one page of real WFA (PNN) detections. You mark the few tiles that are wrong; one key
confirms the rest.*

---

## The four tools

| Tool | What it does | Open it with |
|------|--------------|--------------|
| **[Cell Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager)** | Your home base. Lists every section in a folder, shows what has been detected and curated, and opens the other two tools on the section you pick. | `CellDatasetManager('D:\HISTOLOGY')` |
| **[Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells)** | Runs the detection model on a whole folder of images and writes one list of cell positions per channel. | **Detect cells…** in the Manager, or `CellDiscovery` |
| **[Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells)** | Shows the detections a page of small image tiles at a time so you can correct them, then writes the final list of cells you kept. | **Curate…** in the Manager, or `CellCurator('D:\HISTOLOGY')` |
| **[Cell Analysis](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells)** | Measures every cell you kept, finds the brain surface, and plots counts, densities and measurements by section, subject or group. | **Analyze…** in the Manager, or `CellAnalysis('D:\HISTOLOGY')` |

The workflow runs in this order:

```
 your images (.tif, one or more channels)
        │
        ▼
 Cell Discovery ──► <image>_ECM1_locs.csv, <image>_PV2_locs.csv     every cell the model found
        │
        ▼
 Cell Curator ────► <image>_ECM1_final.csv, <image>_PV2_final.csv   the cells you kept
        │
        ▼
 Cell Analysis ───► <image>_ECM1_metrics.csv, plots and tables      measurements of every kept cell
```

The Dataset Manager sits above all three and shows how far each section has gotten.

---

## Where to start

1. **New here?** Set up MATLAB, Python and the models once: **[Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation)**.
2. **Want the short version?** **[Quick start](https://github.com/dstolz/counting_perineuronal_nets/wiki/Quick-Start)** goes from a folder of images to final counts and plots in eleven steps.
3. **Curating already?** Keep **[Keyboard shortcuts](https://github.com/dstolz/counting_perineuronal_nets/wiki/Keyboard-Shortcuts)** open beside you.

## All pages

**Getting started**
- [Installation](https://github.com/dstolz/counting_perineuronal_nets/wiki/Installation): MATLAB, the Python environment and the trained models
- [Quick start](https://github.com/dstolz/counting_perineuronal_nets/wiki/Quick-Start): images to final counts, step by step
- [Glossary](https://github.com/dstolz/counting_perineuronal_nets/wiki/Glossary): section, source, channel, score, rescore, P(Good) and other terms

**Running the model**
- [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager): status of every section, and the launcher for the other tools
- [Detecting cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells): Cell Discovery, the page table, pixel size, intensity and running a batch

**Curating the results**
- [Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells): opening Cell Curator and finding your way around the window
- [Reviewing pages](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages): review by exception, tile borders, audit tiles, brightness and display
- [Working on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map): add, move and merge cells, exclude damaged tissue, close pairs, the missed-cell sweep
- [Finishing a section](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section): the checklist, the final list of cells, and editing later
- [Assist model and audit](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit): how the pages are ordered, what the model does and does not do, the audit report
- [Improving the models](https://github.com/dstolz/counting_perineuronal_nets/wiki/Improving-the-Models): the Training tab, fine-tuning the scorer on your own labels

**Analyzing the results**
- [Analyzing cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Analyzing-Cells): Cell Analysis, measurements, the brain surface, plots by group and the exports

**Reference**
- [Keyboard shortcuts](https://github.com/dstolz/counting_perineuronal_nets/wiki/Keyboard-Shortcuts)
- [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files): every file the tools write, and which one to analyze
- [Troubleshooting](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting)

---

## Three rules the tools keep

- **The detector's output is never changed.** Cell Curator reads `*_locs.csv` and writes your decisions to
  separate files, so you can always see what the model found.
- **No cell is rejected without a person seeing it.** A model sorts the cells and proposes a label for each
  page, but every cell is on your screen when you confirm it.
- **Your work is saved as you go.** Every decision is written to disk the moment you make it, and `Ctrl+Z`
  undoes it.

---

<sub>The detection and scoring models come from Ciampi et al. (2022), *Learning to count biological structures
with raters' uncertainty*, Medical Image Analysis 80:102500, and Lupori et al. (2023), Cell Reports
42(7):112788. The MATLAB tools were written for the Caras Lab. The screenshots in this wiki show real
sections from the lab; the decisions in them were made by a script to set the scene, not by a person.</sub>
