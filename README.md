# CardiaForge

> Formerly published as **CardioWaveAI**.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19476939.svg)](https://doi.org/10.5281/zenodo.19476939)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A research platform for heart-rhythm data: it applies wavelet-based signal analysis to RR interval series from consumer chest straps and clinical ECG.

> **Research use only.** CardiaForge is not a medical device and does not diagnose or treat any condition.

## Overview

CardiaForge applies multi-scale wavelet decomposition to RR interval time series extracted from ECG recordings, enabling Heart Rate Variability (HRV) analysis that goes beyond basic summary metrics. The platform supports comparison across subjects and time frames, to explore how heart-rhythm patterns change over time.

### Wavelet Transforms

| Transform | Description |
|---|---|
| **DWT** | Discrete Wavelet Transform — multi-resolution decomposition |
| **CWT** | Continuous Wavelet Transform — time-frequency analysis |
| **WPT** | Wavelet Packet Transform — full tree decomposition |
| **SWT** | Stationary Wavelet Transform — shift-invariant analysis |
| **WST** | Wavelet Scattering Transform — deformation-stable features |

### HRV Feature Extraction

- **Frequency bands:** VLF, LF, HF power spectral analysis
- **Nonlinear measures:** Sample entropy, Detrended Fluctuation Analysis (DFA)
- **Statistical features:** Energy, entropy, statistical moments per wavelet sub-band
- **Time-frequency features:** Scale-dependent energy distributions

### Data Sources

- Consumer wearable devices (RR interval exports)
- Medical-grade Holter monitors
- Clinical ECG systems (PhysioNet WFDB format supported)

## Architecture

CardiaForge is a polyglot microservices platform built with .NET 10 and Python 3.11, communicating over gRPC. See individual service repositories under the [CardiaForge](https://github.com/CardiaForge) organization.

## Public Example Data

CardiaForge has been run on public PhysioNet databases, including:

- MIT-BIH Arrhythmia Database
- MIT-BIH Normal Sinus Rhythm Database

The results can be browsed, without signing up, at [cardiaforge.com/research](https://cardiaforge.com/research).

## Citation

If you use CardiaForge in your research, please cite:

```bibtex
@software{popov_cardiaforge_2026,
  author       = {Popov, Oleksandr},
  orcid        = {0009-0007-4864-5130},
  title        = {{CardiaForge: Wavelet-Based Cardiac Signal Analysis Platform}},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19476939},
  url          = {https://doi.org/10.5281/zenodo.19476939},
  license      = {Apache-2.0}
}
```

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
