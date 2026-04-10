# EEG Cognitive Strategy Classification with HMP

Can we tell from brain activity alone whether someone solved a multiplication problem from memory — or worked it out step by step?

This project applies **Hidden Semi-Markov Model Multivariate Pattern Analysis** (HsMM-MVpy) to EEG data from a single-digit multiplication verification task. Rather than averaging EEG across trials (standard practice), HMP detects the latency of cognitive stage transitions on a **per-trial basis**. The question: if we train a model on self-reported memory retrieval trials, can the model's per-trial stage probabilities classify unseen trials — distinguishing retrieval from procedural calculation?

**Result: AUC = 0.58.** Above chance, suggesting that HMP stage patterns learned from retrieval trials do capture a partially generalizable EEG signature — but discriminative power is modest, consistent with the difficulty of single-trial EEG classification.

---

## Background

### The task
42 participants performed single-digit multiplication verification (e.g., *6 × 4 = 24?*). After each response, they reported their strategy: **memory retrieval** ("I just knew it") or **procedural calculation** ("I computed it"). The two strategies have different cognitive stage structures: retrieval is fast and compact, procedural unfolds more slowly with additional steps.

### The method
HsMM-MVpy (Weindel et al.) fits a Hidden Semi-Markov Model to multi-channel EEG. Instead of averaging, it recovers — for each individual trial — the probability and latency of each cognitive stage transition event. These per-trial stage probabilities are the raw material for classification.

### The classifier
- **Train set:** All retrieval-labeled trials (the model learns the "retrieval EEG signature")
- **Test set:** Balanced mix of retrieval + procedural trials (not seen during training)
- **Score:** Sum Log-Likelihood (SLL) — how well does each test trial fit the retrieval model?
- **Classification:** Higher SLL → predicted retrieval; lower SLL → predicted procedural
- **Evaluation:** ROC curve + AUC over all 1,790 test trials (895 retrieval, 895 procedural)

---

## Results

| Metric | Value |
|--------|-------|
| Test trials | 1,790 (balanced: 895 retrieval, 895 procedural) |
| AUC | **0.578** |
| Chance baseline | 0.500 |

The SLL score distribution is right-skewed with a small number of extreme outliers. AUC is invariant to monotonic transformations of the score (square root, outlier capping).

### Interpretation
AUC = 0.578 indicates above-chance discrimination. The retrieval-trained HMP model assigns systematically higher stage-fit scores to retrieval trials — but the effect is modest. This could reflect:
- Genuine but partial separability of strategy-specific EEG stage patterns
- Limitations of the SLL as a classification score (a sum over sparse event probability distributions)
- The inherent difficulty of single-trial EEG classification without trial-level averaging

This is an exploratory analysis. The result provides **proof-of-concept** that HMP stage patterns carry strategy-discriminating information, while making clear that a usable classifier would require further development.

---

## Repository structure

```
├── notebooks/
│   ├── 01_data_loading.ipynb       # MNE → xarray dataset construction
│   ├── 02_train_test_split.ipynb   # Per-participant strategy-based split
│   ├── 03_model_fitting.ipynb      # 4-event HMP on retrieval training data
│   └── 04_classifier_roc.ipynb     # SLL classifier + ROC analysis (main result)
├── data/
│   └── README.md                   # Dataset description and access
└── requirements.txt
```

---

## Data

The EEG dataset is a re-analysis of data originally collected by Groeneweg et al. (2019) for a study on single-digit multiplication verification. 42 undergraduate students, BioSemi 72-channel system, 2048 Hz, 992 trials per participant.

The data was provided by Leendert van Maanen (Utrecht University). For access, see [`data/README.md`](data/README.md).

---

## Installation

```bash
pip install -r requirements.txt
```

The notebooks run sequentially. If you only want to inspect the classifier output without rerunning the full pipeline, `04_classifier_roc.ipynb` can load saved intermediate outputs directly.

---

## Dependencies

Core: [hsmm_mvpy](https://github.com/GWeindel/hsmm_mvpy) by Gabriel Weindel, Leendert van Maanen, and Jelmer Borst. This project applies their tool to a novel cognitive strategy classification problem.

---

## Context

This analysis was conducted as part of a research internship position at the **Department of Experimental Psychology, Utrecht University** (2022–2024), under supervision of **Leendert van Maanen**. The project explored whether HMP stage patterns could be used as a per-trial cognitive strategy classifier — a novel application that provided feedback on the tool during its development phase.

---

## Citation / Reference

If using or adapting this analysis, please also cite the HsMM-MVpy package:

> Weindel, G., van Maanen, L., & Borst, J. P. (in prep). *hsmm_mvpy: Hidden Semi-Markov Model Multivariate Pattern Analysis for EEG.* https://github.com/GWeindel/hsmm_mvpy
