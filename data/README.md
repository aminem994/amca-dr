# Data split

Put here the two files written by `01_amca_experiments.ipynb` to `/kaggle/working/`:

* `split.csv` - columns `id_code, diagnosis, group, split` (split = train / val / test)
* `aptos_duplicate_pairs.csv` - every pair of APTOS images whose perceptual hashes differ by at most 2 bits, with both grades

The split fingerprint is `7a9dcffa872e`. The images themselves are not included; download
APTOS 2019 from Kaggle.
