# UniCast: A Universal Model for Multi-Lead-Time and Modality-Specific Predictions

[![Paper](https://img.shields.io/badge/Paper-npj%20Climate%20and%20Atmospheric%20Science-blue)](https://www.nature.com/articles/s41612-026-01591-6)
[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41612--026--01591--6-blue)](https://doi.org/10.1038/s41612-026-01591-6)
[![Model Checkpoints](https://img.shields.io/badge/Model-Checkpoints-green)](https://github.com/Yumenomae/UniCast/releases)

## 📌 Overview

This repository provides the official PyTorch implementation of **UniCast: A Universal Model for Multi-Lead-Time and Modality-Specific Predictions**, published in **npj Climate and Atmospheric Science (2026)**.

📄 **Paper:** [Read the full article on Nature](https://www.nature.com/articles/s41612-026-01591-6)

**Key highlights of UniCast:**

- 🌦️ **Semi-autoregressive Strategy:** UniCast employs a semi-autoregressive forecasting strategy that reconciles the conflicting temporal demands between precipitation and upper-air variables.
- 🎯 **Specialized Training Paradigm:** UniCast adopts a modality-specific training paradigm, employing a backbone **[generalist](https://github.com/Yumenomae/UniCast/tree/main/Generalist)** for upper-air predictions and a lightweight, pluggable **[specialist](https://github.com/Yumenomae/UniCast/tree/main/Specialist)** for precipitation predictions.
- ⚛️ **Physics-assisted Learning:** UniCast incorporates a water vapor conservation constraint that dynamically couples the generalist's atmospheric predictions with the specialist's precipitation predictions to encourage physical consistency.
- 📐 **Precipitation-specific Optimization:** UniCast introduces the Adjusted Cosine Similarity Loss (ACSL) to improve the spatial structure of precipitation forecasts.

---

## 📦 Model Checkpoints

Pretrained model checkpoints are provided through GitHub Releases to facilitate further research, model evaluation, and downstream applications.

**Download:** [UniCast Model Checkpoints — GitHub Releases](https://github.com/Yumenomae/UniCast/releases)

Please refer to the release notes for available checkpoints and their corresponding model configurations.

The released checkpoints are associated with the regional atmospheric forecasting task described in our paper. When using these checkpoints, please ensure that the input variables, variable ordering, spatial resolution, normalization settings, and model configurations are consistent with the corresponding training setup.

**Note:** While model weights are provided, the original training and evaluation datasets remain subject to the data availability restrictions described below.

---

## 🙏 Acknowledgements & Code Base

This repository is built upon the following open-source projects:

- **[Stormer](https://github.com/tung-nd/Stormer)** by [Tung Nguyen](https://github.com/tung-nd)
- **[Earth2Studio](https://github.com/NVIDIA/earth2studio)** by NVIDIA
- **[Lightning-Hydra-Template](https://github.com/ashleve/lightning-hydra-template)** by [ashleve](https://github.com/ashleve)

We sincerely thank the authors for making their code publicly available.

---

## ⚠️ Data Availability & Code Restrictions

Due to commercial restrictions and licensing agreements with the **China Meteorological Administration (CMA)**, the original datasets used in this study cannot be publicly released.

Specifically, the following proprietary datasets are **NOT** included in this repository:

- **High-resolution atmospheric data:** CMA-3DVar regional assimilation data and CMA-GD regional numerical weather prediction data.
- **Precipitation analysis:** China Meteorological Administration Multi-source merged Precipitation Analysis (CMPA).

The datasets generated and/or analysed during the current study are not publicly available due to commercial restrictions and the proprietary nature of the computationally generated data but are available from the corresponding authors on reasonable request.

To comply with these restrictions, this repository provides the core model architecture, training logic, inference pipelines, and pretrained model checkpoints without distributing the proprietary datasets.

> 💡 **For researchers interested in reproducing or extending our work:** Alternative atmospheric and precipitation datasets, such as ERA5 and IMERG, may be used for methodological reproduction or further model development. Adaptations to the data loader, preprocessing pipeline, and model configuration, as well as model retraining or fine-tuning, may be necessary.

---

## 📝 Citation

If you find UniCast, its source code, or the pretrained model checkpoints useful in your research, please cite our paper:

> Zheng, J., Ling, Q. & Feng, Y. UniCast: a universal model for multi-lead-time and modality-specific predictions. *npj Clim Atmos Sci* (2026). https://doi.org/10.1038/s41612-026-01591-6

**BibTeX:**

```bibtex
@article{zheng2026unicast,
  title   = {UniCast: a universal model for multi-lead-time
             and modality-specific predictions},
  author  = {Zheng, Jiaqi and Ling, Qing Hua and Feng, Yerong},
  journal = {npj Climate and Atmospheric Science},
  year    = {2026},
  doi     = {10.1038/s41612-026-01591-6},
  url     = {https://doi.org/10.1038/s41612-026-01591-6}
}
```
