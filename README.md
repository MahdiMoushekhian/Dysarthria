# Dysarthric Speech Classification with TORGO and UA-Speech

This repository contains an experimental pipeline for dysarthric speech analysis and classification using the TORGO and UA-Speech datasets.

The project focuses on reproducing and investigating results reported in dysarthric speech classification literature, with special attention to dataset loading, speaker-level splits, severity labels, feature extraction, and evaluation consistency.

## Project Goals

* Load and inspect dysarthric speech datasets in a reproducible way.
* Build preprocessing pipelines for TORGO and UA-Speech.
* Extract acoustic features such as MFCC-based representations.
* Train and evaluate classification models for dysarthric speech analysis.
* Compare implementation behavior with reported results in the reference paper.
* Identify possible reasons for mismatch between reproduced results and published results.

## Datasets

This project is designed to work with local copies of the following datasets:

### TORGO

TORGO is a dysarthric speech dataset collected by the University of Toronto. It contains speech recordings from speakers with dysarthria and control speakers.

Expected local usage may include:

```text
datasets/
  TORGO/
    F/
    M/
    FC/
    MC/
```

Depending on the experiment, the pipeline may use:

* dysarthric speakers only or dysarthric + control speakers
* word-based utterances
* sentence-based utterances
* `wav_headMic`
* `wav_arrayMic`

These choices are important because they can significantly affect the final results.

### UA-Speech

UA-Speech is a dysarthric speech dataset originally introduced for universal access research. In this project, UA-Speech may be loaded from a local Hugging Face / Parquet-style version.

Expected local usage may include:

```text
datasets/
  HF_UASPEECH/
    data/
      train/
      test/
```

The UA-Speech loading logic should preserve the original train/test split when available.

## Important Note on Dataset Files

Raw datasets are **not included** in this repository.

Do not upload TORGO, UA-Speech, audio files, Parquet files, or extracted large feature files to GitHub. These datasets may have access restrictions, redistribution limitations, and large file sizes.

The repository should only contain code, notebooks, configuration files, documentation, and lightweight metadata if allowed.

## Repository Structure

A suggested structure for this project is:

```text
.
├── README.md
├── requirements.txt
├── notebooks/
│   └── dysarthria_pipeline.ipynb
├── src/
│   ├── data_loading.py
│   ├── preprocessing.py
│   ├── features.py
│   ├── training.py
│   └── evaluation.py
├── outputs/
│   ├── figures/
│   └── reports/
└── datasets/
    ├── TORGO/
    └── HF_UASPEECH/
```

The actual structure may differ during development.

## Main Reproducibility Concerns

When reproducing results from the paper, the following points must be checked carefully:

1. Dataset source and version
2. Speaker selection
3. Speaker-independent vs random utterance split
4. Severity label mapping
5. Word-based vs sentence-based utterances
6. Microphone type in TORGO (`headMic` vs `arrayMic`)
7. Sampling rate assumptions
8. MFCC extraction parameters
9. Padding and truncation strategy
10. Feature normalization and possible test-data leakage
11. Evaluation metrics and averaging strategy

A mismatch in any of these points can cause large differences between reproduced results and published results.

## Environment

Recommended environment:

* Ubuntu / WSL2
* Python 3.10+
* Jupyter Notebook or JupyterLab
* NumPy
* Pandas
* Scikit-learn
* Librosa
* Datasets
* Matplotlib
* Seaborn, if used for analysis plots

Install dependencies with:

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not available yet, create it after the environment becomes stable:

```bash
pip freeze > requirements.txt
```

## Running the Notebook

Start Jupyter from inside the WSL project directory:

```bash
jupyter lab
```

or:

```bash
jupyter notebook
```

Then open the main notebook and run the cells step by step.

For debugging, use a quick-scan mode or a small subset of the data before running the full dataset.

## Development Workflow

Recommended workflow:

```bash
git status
git add .
git commit -m "Describe the change"
```

Before making major changes with an AI coding assistant or Codex, create a separate branch:

```bash
git checkout -b codex-debug
```

After the changes are reviewed and tested, merge them back into the main branch.

## Current Status

This project is under active development.

The current priority is to debug the dataset pipeline and identify why the reproduced results are not close to the reference paper results.

## License

This repository does not include the original datasets.

