# Signal Hunters: Radio Technosignature Classification

**Perihelion Winter Projects Initiative | Equinox IITG × APC IITP**

## Overview
This project focuses on classifying radio telescope observations into nine categories, including potential technosignatures, radio frequency interference, natural astrophysical signals and noise.

This repository contains my Phase 1 implementation using Green Bank Telescope (GBT) data.

## Approach

1. **Data Exploration:** Visualised six-panel ON/OFF spectrogram cadences across different classes.
2. **Preprocessing:** Applied bandpass flattening, row-offset correction and missing-value handling.
3. **Feature Engineering:** Extracted statistical and drift-based features, including signal strength, drift rate, starting frequency and ON/OFF comparisons.
4. **Classification:** Trained a LightGBM multiclass classifier with balanced class weights.

## Validation

- Validation strategy: Stratified 75:25 split of real observations.
- Generated training samples were included in training only.
- Evaluation metric: Macro-F1.
- **Validation Macro-F1: 0.483**

## Repository Contents

| File | Description |
|---|---|
| `Phase_1_GBT.ipynb` | Complete implementation and analysis |
| `submission_phase1.csv` | Phase 1 predictions |
| `radio-astronomy-seti.pdf` | Project problem statement |

## How to Run

Install dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn lightgbm
```

Download the official dataset and update the `DATA` path in the notebook to point to the Phase 1 data directory.

Run `Phase_1_GBT.ipynb` sequentially to reproduce the feature extraction, training, validation and predictions.

## Acknowledgements

Perihelion Winter Projects Initiative, organised by Equinox IIT Guwahati and APC IIT Patna.

AI tools were used for coding assistance, debugging and understanding selected implementation details.
