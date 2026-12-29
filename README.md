# Biomedical Signal Processing: notebooks

Jupyter notebooks that accompany the course notes *Biomedical Signal
Processing* by Hari M. Bharadwaj (University of Pittsburgh). Each notebook
goes with a chapter of the notes, and the file names start with the chapter
number.

| Notebook | Chapter |
|----------|---------|
| `ch02-signals-systems-review.ipynb` | 2. Signals and Systems Review |

## Running the notebooks

**On Google Colab** (nothing to install): use the "Open in Colab" button on
the notebook's page in the course notes. Then:

1. Download the data files the notebook needs from Canvas. The notebook's
   page and its first cells list them.
2. Put them in a folder called `BiomedSigProc-data` in your Google Drive.
3. Run the notebook's setup cell. It connects to your Drive and finds the
   files there. If it can't, it asks you to upload them instead.

Colab doesn't keep your changes in this repository; use File → Save a copy in
Drive to keep your own version.

**On your own computer**: install [Miniforge](https://github.com/conda-forge/miniforge),
then, from this folder:

```bash
conda env create -f environment.yml
conda activate biomed-sigproc
jupyter lab
```

Put the data files in the same folder as the notebooks.

## Data

Data files are distributed through Canvas, not this repository, and some
have their own terms of use. Please don't commit them here.
