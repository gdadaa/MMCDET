# MMC-Det

Anonymous minimal code release for **MMC-Det: Structure-Preserving and Morphology-Aware Detection for Organoids in Bright-Field Microscopy**.

## Overview

MMC-Det is a bright-field organoid detection framework built on top of RTMDet.  
It introduces two lightweight modules:

- **MCE**: Macro Context Encoder for structure-aware feature aggregation
- **MDH**: Morphological Decoupling Head for morphology-aware prediction refinement

This repository provides the core implementation aligned with the manuscript, including the main model components and training configurations.

## Repository Structure

```text
mmc-det/
├── configs/
│   └── mmc_det/
│       ├── mmc_det_telluorg.py
│       ├── mmc_det_organoidbasic.py
│       └── README.md
├── mmdet/
│   └── models/
│       ├── dense_heads/
│       │   └── rtmdet_head_with_mdh.py
│       └── necks/
│           └── cspnext_pafpn_with_mce.py
├── requirements.txt
└── README.md
