# NewsRec_Benchmark: Leakage-Free Benchmarking of Multilingual News Recommenders

This repository contains the code for the paper:

**Leakage-Free Benchmarking of Multilingual News Recommenders, Audited Against Real Exposure:
Evidence from a Trilingual (English–Hindi–Assamese) Log and a Theory-Grounded Test of
Uncertainty-Aware Fusion**

Authors: Dhanjit Kalita (corresponding author) and Tribikram Pradhan
Department of Computer Science and Engineering, Tezpur University, Napaam, Assam, India
Contact: csp24101@tezu.ac.in, tpradhan@tezu.ac.in


## About

News recommender systems suggest articles to readers based on what they have read before.
Before such systems are deployed, they are usually compared offline on logged reading data.
These offline evaluations often contain a hidden mistake, called temporal leakage: a model is
allowed to use information from the future. This includes articles that were not yet
published, or clicks that had not yet happened, at the moment the recommendation is made.
Leakage can make some models look much better than they really are and can change which model
appears to be the best.

News is also a special case. Articles lose their value within hours, and many readers read in
more than one language. Most published benchmarks use English data only, and low-resource
languages such as Assamese are rarely studied.

This project addresses these problems. It evaluates news recommenders with a strict,
time-aware protocol on real reading data from a news platform in English, Hindi and Assamese.
At every point in time, a model may only use what was actually known at that moment, and
automated tests check that no future information leaks into the evaluation. On top of this
protocol, the project compares a wide range of recommendation methods, proposes and tests a
new fusion method (MURF), and studies how well the approach works for a low-resource language.

The main lessons from the study:
- When future information is removed, simple time-aware signals, such as how recent an article
  is and the reader's preferred language and category, are the strongest. They beat complex
  collaborative and neural models.
- MURF matches the best existing fusion methods and gives more language-diverse
  recommendations, but it does not beat them on accuracy.
- Off-the-shelf multilingual word vectors cover almost no Assamese. A simple transliteration
  bridge improves the coverage but not the recommendation accuracy.
- A check on real impression logs (EB-NeRD) confirms the protocol's time rule. It also shows
  that constructed candidate lists measure a different task from re-ranking the lists that
  editors actually show to readers.

In short, this project provides:
- a leakage-free, time-aware evaluation protocol for news recommendation, with automated
  leakage tests;
- a benchmark of 26 recommendation models on a trilingual English/Hindi/Assamese news log;
- MURF, an uncertainty-aware fusion method, together with experiments that test its
  theoretical properties;
- a comparison of MURF with ten existing fusion methods and a full factorial ablation;
- a multilingual and low-resource (Assamese) analysis, including pretrained multilingual word
  vectors;
- an external check of the protocol on real impression logs from the EB-NeRD dataset.


## Installation

The code needs Python 3.13. A normal CPU is enough; no GPU is required.

Unzip the package (or clone the repository) and install the requirements:

```bash
cd NewsRec_Benchmark
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Check the installation by running the tests (about one minute):

```bash
python -m pytest -q tests
```

A conda environment file (`environment.yml`, environment name `newsrec-benchmark`) and a
`Dockerfile` are also provided.


## Data

The main dataset, an English/Hindi/Assamese news interaction log, contains personal
information and is not included. It can be requested from the authors under a data-use
agreement (see `docs/DATASHEET.md`). After receiving it, place the file in
`datasets/custom/raw/` using the file name given in `configs/default.yaml`.

Two small datasets are included:
- `datasets/EBNeRD/`: a sample of the EB-NeRD dataset from the official repository of Ekstra
  Bladet (MIT licence), used for the external check of the protocol. The source commit is
  recorded in `SOURCE_COMMIT.txt`.
- `datasets/pretrained/`: a subset of ConceptNet Numberbatch 17.06 word vectors
  (CC BY-SA 4.0), used for the pretrained multilingual representations. See the README in that
  folder for how to rebuild it.

MIND, Adressa and Globo.com are optional and must be downloaded from their official sources.
See `datasets/README.md` and the notes in each dataset folder.


## Running the experiments

To run the full pipeline (this can take several hours on a CPU):

```bash
python run_experiment.py
```

For a short test run of about 20 minutes (fewer seeds and tuning trials, so the numbers will
differ from the paper):

```bash
python run_experiment.py --quick
```

The external EB-NeRD check works without the private dataset:

```bash
python -m experiments.external_ebnerd
```

The individual steps can also be run one by one:

```bash
python -m preprocessing.data_audit                                     # clean and pseudonymise the data
python -m experiments.run_v2 --dataset custom_organic --stage all      # main benchmark
python -m experiments.crosslingual --dataset custom_organic            # cross-lingual analysis
python -m experiments.sensitivity_v2 --dataset custom_organic --part neural   # also: murf, robust
python -m preprocessing.pretrained_reps                                # pretrained word vectors
python -m experiments.revision3 --dataset custom_organic --part all    # fusion comparison, ablation, theory checks
python -m reporting.analysis_v2                                        # statistics, tables and figures
python -m reporting.analysis_r3
```

Repeat the dataset-specific commands with `--dataset custom_full` for the second view of the
data. The earlier (v1) evaluation protocols, used only for the comparison of protocols in the
paper, can be run with `python run_all.py`. Their summary results are already included in
`results_v1/`.


## Results

Running the experiments creates a `results/` folder:
- `results/tables/`: all tables as CSV and Excel files;
- `results/figures/`: all figures as PNG files;
- `results/statistical_analysis/`: the statistical tests.

LaTeX versions of the tables are written to `manuscript/tables/`.

Output file names follow the paper:
- the main benchmark is in `V2_Table_Main_*`;
- the EB-NeRD check is in `R3_Table_EBNeRD_*`;
- the fusion comparison is in `R3_Table_Fusion_*`;
- the factorial ablation is in `R3_Table_Factorial_*`.


## Project structure

- `configs/`: settings, search spaces, seeds and paths
- `preprocessing/`: data cleaning, features, transliteration and text representations
- `experiments/`: evaluation protocol and all experiments
- `models/`: the 26 recommendation models, including MURF (`models/murf.py`)
- `optimization/`: hyper-parameter tuning helpers
- `evaluation/`: metrics and statistical tests
- `reporting/` and `visualization/`: tables and figures
- `release/`: script for exporting a pseudonymised release of the data
- `tests/`: automated tests, including the leakage tests
- `docs/`: datasheet, data dictionary, logging specification and response letters
- `datasets/`: data folders and the included sample data
- `results_v1/`: summary results of the earlier protocols

