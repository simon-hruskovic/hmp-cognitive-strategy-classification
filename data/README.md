# Data

## Dataset

This analysis uses EEG data from a single-digit multiplication verification study originally collected by **Groeneweg et al. (2019)** at the Université Libre de Bruxelles (ULB).

**Study design:**
- 42 undergraduate participants (ages 17–52, M = 22.24)
- Task: multiplication verification (e.g., *6 × 4 = 24?*) — correct/incorrect judgment + strategy self-report
- EEG: BioSemi 72-channel system, 2048 Hz sampling rate
- 992 trials per participant (4 blocks × 248 trials)
- Trial types: correct (P), interfering incorrect (I), non-interfering incorrect (NI)

## Access

The dataset was provided by **Leendert van Maanen** (Utrecht University). For access, contact:

- Leendert van Maanen — Department of Experimental Psychology, Utrecht University
- Or the original data authors via the Groeneweg et al. (2019) publication

## Expected file format

The pipeline expects preprocessed MNE epoched files (`.fif` format), one per participant, placed in a directory you configure at the top of `01_data_loading.ipynb`:

```python
EEG_DATA_PATH = "/path/to/your/eeg/files/"  # set this
```

Files should be named `{participant_id}_epo.fif` (e.g., `01_epo.fif`, `02_epo.fif`, ...).

## Preprocessing

The original data was preprocessed prior to this analysis:
- Bad electrode identification: visual inspection (flat or very noisy channels)
- Bad trial exclusion: large amplitude spikes during stimulus presentation, excessive noise
- Automatic exclusion of RTs > 10 seconds
- No baseline correction applied (handled by HMP model)

See `01_data_loading.ipynb` for the RT filtering applied during loading (0.2–4.0 s window).

## Saved intermediate outputs

If you have access to the intermediate saved files (NetCDF/numpy format), you can skip directly to later notebooks without rerunning the full preprocessing pipeline:

| File | Used in | Contents |
|------|---------|----------|
| `eeg_data` (NetCDF/HDF5, ~1.9GB) | notebooks 02–04 | Full preprocessed xarray dataset |
| `hmp_train_data` | notebook 03 | PCA-transformed train set |
| `hmp_test_data` | notebook 04 | PCA-transformed test set |
| `model_all_save.nc` | notebook 04 | Fitted test model with SLL + strategies |
| `likelihoods_from_estim_probs.npy` | notebook 04 | Raw event probability array (400 × 1790 × 3) |
