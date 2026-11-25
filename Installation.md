You set this up once per computer. It takes about 30 minutes, most of it downloading.

The MATLAB tools do the work you see; behind them, the detection and scoring models run in Python. So you
need four things: MATLAB, a copy of this repository, a Python environment, and the trained models.

---

## 1. MATLAB

- **MATLAB R2025a** (the version the tools are tested on; recent releases should also work).
- **Image Processing Toolbox**: resizing and background subtraction before detection, and *Snap to center*.
- **Statistics and Machine Learning Toolbox**: the assist model that orders the pages in Cell Curator.

Cell Analysis (measuring and plotting the cells you kept) needs no further software.

Check what you have by typing `ver` in the MATLAB Command Window.

## 2. A copy of the repository

Clone or download <https://github.com/dstolz/counting_perineuronal_nets> to a local folder, for example
`C:\src\counting_perineuronal_nets`. The rest of this page calls that folder **the repository**.

## 3. The Python environment

Install [Miniconda](https://docs.conda.io/projects/miniconda/en/latest/) if you do not have conda. Then, in an
*Anaconda Prompt* (or any terminal where `conda` works), from the repository folder:

```bash
conda create -n countpnn python=3.10
conda activate countpnn

# with an NVIDIA graphics card (much faster):
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
# or, without one (CPU only):
# pip install torch torchvision

pip install -r requirements.txt
```

**Call the environment `countpnn`.** Cell Discovery lets you type any name, but Cell Curator looks for an
environment with exactly that name in the usual Miniconda and Anaconda folders (in your user folder,
`%LOCALAPPDATA%` or `C:\ProgramData`). Python 3.10 or newer and PyTorch 2.6 or newer are required. (The upstream README asks for Python 3.8 and
PyTorch 1.11; those no longer work with current graphics cards.)

## 4. The trained models

The model weights are not stored in the repository. Download these four zip files and **unzip each into the
repository folder**, so that each model is a folder next to `predict.py`:

| Stain | Model | Download |
|-------|-------|----------|
| WFA (PNN) | detector | [pnn_v2_fasterrcnn_640.zip](https://github.com/ciampluca/counting_perineuronal_nets/releases/download/v0.5/pnn_v2_fasterrcnn_640.zip) |
| WFA (PNN) | scorer | [pnn_v2_scoring_ordinal_regression.zip](https://github.com/ciampluca/counting_perineuronal_nets/releases/download/v0.5/pnn_v2_scoring_ordinal_regression.zip) |
| PV | detector | [pv_v2_fasterrcnn_640.zip](https://github.com/ciampluca/counting_perineuronal_nets/releases/download/v0.5/pv_v2_fasterrcnn_640.zip) |
| PV | scorer | [pv_v2_scoring_ordinal_regression.zip](https://github.com/ciampluca/counting_perineuronal_nets/releases/download/v0.5/pv_v2_scoring_ordinal_regression.zip) |

When you are done the repository looks like this:

```
counting_perineuronal_nets\
├── customizations\                         the MATLAB tools
├── pnn_v2_fasterrcnn_640\
│   ├── .hydra\config.yaml
│   └── best.pth
├── pnn_v2_scoring_ordinal_regression\
├── pv_v2_fasterrcnn_640\
├── pv_v2_scoring_ordinal_regression\
├── predict.py
└── score.py
```

Use the **ordinal regression** scorers. Cell Curator's first proposals are calibrated to their scale. (The
*rank learning* scorers on the same release page also work in Cell Discovery, but their scores mean
something different.)

## 5. Put the tools on the MATLAB path

In MATLAB:

```matlab
addpath('C:\src\counting_perineuronal_nets\customizations')
savepath      % optional: keep it on the path in later sessions
```

## 6. Tell the tools where Python is

Open Cell Discovery (`CellDiscovery`). In its **Python Environment** panel:

1. Leave **Python executable** as `python`.
2. Type your environment name (`countpnn`) in **Conda env name**.
3. Check that **conda executable** is filled in. It is found automatically in the usual places; if it is
   empty, press **Browse…** and pick `conda.exe` (in `Scripts\` of your Miniconda folder).
4. Press **Test env**. *Environment OK · GPU available* (or *no GPU*) means you are ready.

![The Python Environment panel after a successful test](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/discovery_python.png)

Cell Discovery remembers these settings between MATLAB sessions. Cell Curator needs no setting: when it needs
Python (to score cells you added, and for training) it uses the `countpnn` environment it finds by itself.

## 7. Optional: the lab database client

The tools can record each completed channel in the lab's database (CarasLabDB) and read the tags and variables
of your animals (for example `cohort:a`). This is **optional**: nothing here depends on it. Without it every tool
works the same, a record of each completed channel is kept beside its files (a `.provenance` folder), and the
status bars show *Database: not installed* in gray. You never need to set it up to detect, curate or analyze.

If the lab asks you to use it, set it up once per computer (one login for all lab tools):

1. Clone <https://github.com/dstolz/CarasLabDB> next to the repository (for example `C:\src\CarasLabDB`), or
   clone it anywhere and set the environment variable `CARASLABDB_DIR` to that folder. The tools find it
   themselves when MATLAB starts; no `addpath` is needed.
2. Open **Database…** in the [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager)
   (or Cell Curator) to enter the server and your login, and to map your data drives.
3. In the Dataset Manager press **Check subjects**: it reads which animals the database has and their tags and
   variables, and keeps the answer on this computer. Records you made earlier, while the database was off, are
   sent with **Queue records**.

A client that is too old shows *Database: not installed*, and the lamp's tooltip says so; tags and variables need a recent client. Update it with `git pull` in its folder and restart MATLAB.

---

**Next:** [Quick start](https://github.com/dstolz/counting_perineuronal_nets/wiki/Quick-Start) ·
If something fails: [Troubleshooting](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting#installation)
