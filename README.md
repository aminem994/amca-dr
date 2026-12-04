# AMCA: depth truncation of pretrained CNNs for efficient diabetic retinopathy screening

Code, data split and results for the paper:

> O. Boukadoum, N. Benblidia, A. Khalfi, M. A. Boudjemaa, A. K. Bensoultane.
> *Feature Extraction and Network Cutting for Efficient Diabetic Retinopathy Analysis.*
> Arabian Journal for Science and Engineering (under revision, manuscript AJSE-D-26-10368).

AMCA (Adaptive Model Cutting Algorithm) shortens an ImageNet-pretrained CNN for binary
diabetic retinopathy (DR) screening. It finds the layers after which a single feature
tensor is alive in the computation graph (anchors), fine-tunes the network cut at each
retained anchor, and keeps the most compressed cut whose validation AUC and accuracy stay
within a tolerance `tau` of the full model.

## Repository contents

| Path | Content |
|---|---|
| `notebooks/01_amca_experiments.ipynb` | All experiments: duplicate detection and split, AMCA on five backbones and three seeds, anchor-rule ablation, dense sweep, L1 filter pruning, width multipliers, distillation, TFLite quantization and latency, referable DR, external evaluation |
| `notebooks/02_amca_analysis.ipynb` | Builds every table and figure of the paper from the result files |
| `results/raw/*.json` | One file per job: hyperparameters, hardware, every candidate cut with its metrics, FLOPs, size, latency and per-image predictions |
| `results/tables/` | Tables T1 to T11 used in the paper (CSV) |
| `results/figures/` | Figures used in the paper (PDF) |
| `data/` | Duplicate list and exact train / validation / test split of APTOS 2019 (see `data/README.md`) |

## Data

The datasets are public and are **not** redistributed here:

* APTOS 2019 Blindness Detection (Kaggle competition) - development data
* IDRiD, disease-grading part - external test only
* Messidor-2 with the adjudicated grades of Krause et al. - external test only

`data/split.csv` gives, for every APTOS image, its duplicate group and its subset
(train 2,358 / validation 575 / test 729). Near-duplicates were found with a 64-bit DCT
perceptual hash (Hamming distance <= 2) and no duplicate group crosses a subset.
The notebook recreates exactly the same split (seed 2026); its fingerprint is
`split_sha1 = 7a9dcffa872e`, stored in every result file.

## How to reproduce

The experiments were run on Kaggle (2x NVIDIA T4, TensorFlow 2.21, Keras 3.13, Python 3.13,
mixed float16 training).

1. Create a Kaggle notebook from `notebooks/01_amca_experiments.ipynb`, select the
   2x T4 accelerator and add the inputs: APTOS 2019, IDRiD and Messidor-2.
   Missing external datasets are skipped.
2. Run all cells. The notebook is resumable: each job writes `results/<job>.json`
   and a new session started with a previous output attached as input skips the jobs
   already done, provided the split fingerprint matches. The full plan needs about
   two 10-hour sessions.
3. Attach the result files to `notebooks/02_amca_analysis.ipynb` (or point it to
   `results/raw/`) and run it to regenerate the tables and figures.

To re-run only the analysis, no GPU is needed: use the JSON files in `results/raw/`.

## Main hyperparameters

| Symbol | Value | Meaning |
|---|---|---|
| `tau` | 0.015 | tolerance on validation AUC and accuracy |
| `phi` | 0.40 | preferred minimum FLOPs reduction |
| `d_min` | 0.30 (0.15 for DenseNet121) | minimum relative depth of an anchor |
| `N_max` | 12 | anchors fine-tuned per backbone |
| Training | 4 head-only epochs (lr 1e-3), then up to 15 fine-tuning epochs, cosine 5e-5 to 1e-6, early stopping on val AUC (patience 5) | |
| Seeds | 42, 1, 2 (training); 2026 (split) | |

## Citation

See `CITATION.cff`. Please cite the paper if you use this code.

## Note on AI assistance

Parts of the experiment and analysis code were written with the help of a large language
model assistant (Claude, Anthropic). All experiments were run and checked by the authors.

## License

Code: MIT (see `LICENSE`). The datasets keep their own licences and terms of use.
