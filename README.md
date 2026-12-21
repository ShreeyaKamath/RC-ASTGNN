# RC-ASTGNN

**Reliability-Conditioned Adaptive Spatio-Temporal Graph Neural Networks for Probabilistic Air Quality Forecasting under Sensor Degradation**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

## Overview

RC-ASTGNN is a research-oriented deep learning framework for probabilistic multi-horizon air quality forecasting under unreliable sensor conditions.

The proposed architecture integrates adaptive spatio-temporal graph learning, sensor reliability estimation, meteorological conditioning, and uncertainty propagation to investigate forecasting robustness under missing observations, sensor outages, measurement noise, bias, and drift.

The framework uses real-world air quality and meteorological data from India and includes comparative baseline models, ablation studies, conformal calibration, and geographic generalization experiments.

## Key Features

- Reliability-conditioned adaptive graph neural networks
- Dynamic spatial and temporal dependency modeling
- Independent graph-based uncertainty propagation
- Multi-horizon probabilistic AQI forecasting
- Sensor degradation and robustness evaluation
- Conformal prediction and uncertainty calibration
- Persistent data caching and resumable experiments
- Reproducible multi-seed experimental evaluation

## Dataset

| Attribute | Details |
|---|---|
| Source records | 3.79 million |
| Monitoring stations | 37 |
| Geographic coverage | 13 Indian states |
| Study period | 2011–2026 |
| Temporal resolution | Hourly |
| Forecast horizons | 1, 3, 6, 12 and 24 hours |

The forecasting target is an AQI proxy derived from archived pollutant observations.

**Data sources**

- [XKDR Air Quality Database](https://airquality.xkdr.org/)
- [Central Pollution Control Board](https://cpcb.nic.in/)
- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

## Tech Stack

Python · PyTorch · NumPy · Pandas · SciPy · Matplotlib · CUDA · Jupyter · Google Colab

## Repository Structure

```text
RC-ASTGNN/
├── 01_data_acquisition.ipynb
├── 02_data_preprocessing.ipynb
├── 03_research_experiments.ipynb
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ShreeyaKamath/RC-ASTGNN.git
cd RC-ASTGNN
```

Alternatively, open the notebooks in Google Colab. Access to the private repository requires GitHub authorization.

| Notebook | Description | Runtime |
|---|---|---|
| [01 — Data Acquisition](01_data_acquisition.ipynb) | Collects and validates air quality and meteorological data | CPU |
| [02 — Data Preprocessing](02_data_preprocessing.ipynb) | Aligns data, constructs features and prepares temporal partitions | CPU |
| [03 — Research Experiments](03_research_experiments.ipynb) | Trains and evaluates the proposed model, baselines and ablations | GPU |

### Run on Google Colab

1. Open `01_data_acquisition.ipynb` and configure your XKDR API key securely via Colab Secrets (`XKDR_API_KEY`) or the notebook's hidden input prompt.
2. Execute all cells to acquire and cache the required datasets.
3. Run `02_data_preprocessing.ipynb` to prepare the research data.
4. Enable a GPU runtime and execute `03_research_experiments.ipynb`.

All three notebooks must use the same Google Drive workspace:

```text
/content/drive/MyDrive/RC_ASTGNN/
```

Downloaded datasets, preprocessed artifacts and experiment checkpoints are persistently stored, allowing interrupted executions to resume without repeating completed stages. Retain the same dataset and experiment configuration when resuming.

## Author

**Shreeya Kamath**

[GitHub](https://github.com/ShreeyaKamath)
