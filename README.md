# Hybrid CVAE MV Load Generation

Code accompanying the paper:

**A Hybrid Generative Model for Synthesizing Medium Voltage Load Profiles with Flexibility Integration Responses**

Published in *Sustainable Energy, Grids and Networks* (Elsevier).

🔗 **Paper:** https://www.sciencedirect.com/science/article/pii/S2352467726005254

---

## Overview

This repository contains the implementation of a hybrid generative framework for synthesizing realistic medium-voltage (MV) load profiles while explicitly modelling grid flexibility responses.

The proposed methodology combines:

- Conditional Variational Autoencoders (CVAEs)
- Multivariate Elliptical Copulas (MEC)
- Gaussian Mixture Models (GMM)
- Kernel Density Estimation (KDE)
- Multiple Seasonal-Trend Decomposition using LOESS (MSTL)

The framework enables the generation of high-fidelity synthetic load profiles and supports controlled flexibility actions such as:

- Load shifting
- Peak shaving
- Condition-driven scenario generation

---

## Abstract

To address the limited availability and quality of medium voltage (MV) load profile (LP) datasets, as well as the need for grid flexibility strategies due to increasing congestion, this paper presents a novel hybrid model based on a Conditional Variational Autoencoder (CVAE). The proposed model fits the latent space using a Multivariate Elliptical Copula (CVAE-MEC) to generate high-fidelity synthetic load profiles (SLPs) while enabling the direct representation of flexibility responses, such as load shifting and peak shaving, through modifications of the condition vectors.

Preprocessing includes outlier detection and treatment through Multiple Seasonal-Trend Decomposition using LOESS (MSTL). The proposed architecture incorporates an adjustable hyperparameter β and a free-bits constraint (λ) to enhance latent-space regularization and prevent posterior collapse.

For benchmarking, the latent space is also modelled using Gaussian Mixture Models (CVAE-GMM) and Kernel Density Estimation (CVAE-KDE).

Three case studies are presented:

- Case 1: Cluster-based load profiles as conditions.
- Case 2: Annual hourly mean load profiles for load-shifting simulations.
- Case 3: Annual hourly mean load profiles for peak-shaving simulations.

Results demonstrate that the proposed CVAE-MEC consistently outperforms standard CVAE and other hybrid variants in reproducing statistical distributions, seasonal patterns, and temporal correlations from thousands of annual transformer measurements across the Netherlands.

The model achieves:

- Jensen-Shannon Divergence (JSD): 0.013
- Normalized Root Mean Squared Error (NRMSE): 0.009
- Mean Absolute Difference of Spearman Correlation Matrices (MAD-S): 0.013

These results highlight the ability of the proposed framework to replicate complex load dependencies while supporting flexible and controllable generative modelling.

---

## Keywords

Autoencoder · Conditional Variational Autoencoder · Latent Space · Copula · Synthetic Data · Load Shifting · Peak Shaving · Flexibility · Medium-Voltage Networks

---

## Citation

If you use this repository in your research, please cite:

*A Hybrid Generative Model for Synthesizing Medium Voltage Load Profiles with Flexibility Integration Responses*, Sustainable Energy, Grids and Networks, Elsevier.

---

## Author

**Ranier Alexsander Arruda Moura**
