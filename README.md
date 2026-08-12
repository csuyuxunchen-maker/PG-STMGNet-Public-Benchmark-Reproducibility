# PG-STMGNet Public Benchmark Access & Reproducibility Materials

Companion public repository for the manuscript:

**Pose-Guided Spatio-Temporal Mamba Graph Network for Vision-Based Taekwondo Action Recognition**

**Authors:** Hongxin Zhao, Xiangyu Liu, Lingya Gu

## Purpose

This repository provides **public benchmark access information, label metadata, benchmark protocols, and reproducibility materials** used to document the public-benchmark component of the PG-STMGNet study.

It is **not** a republication of third-party raw datasets.

## Public benchmarks covered

### NTU RGB+D 60
Official dataset access:
https://rose1.ntu.edu.sg/dataset/actionRecognition/

Official information/sample-code repository:
https://github.com/shahroudy/NTURGB-D

The raw NTU RGB+D files are **not included here** because the official provider requires researchers to obtain the dataset under its own access and release terms and prohibits unauthorized redistribution.

### NTU RGB+D 120
Official dataset access:
https://rose1.ntu.edu.sg/dataset/actionRecognition/

Official information/sample-code repository:
https://github.com/shahroudy/NTURGB-D

The raw NTU RGB+D 120 files are likewise **not redistributed** in this repository.

### TUHAD
Original publication:
J. Lee, K. Lee, and B.-G. Kim, “TUHAD: Taekwondo Unit Technique Human Action Dataset with Key Frame-Based Convolutional Neural Networks,” *Sensors*, 2020, 20(17), 4871.

DOI:
https://doi.org/10.3390/s20174871

Open-access article:
https://pmc.ncbi.nlm.nih.gov/articles/PMC7506860/

The original article provides the supplementary-data access route. This repository points researchers to that original source rather than rehosting third-party raw files.

## Repository contents

- `01_sources/` — official dataset access and rights notes
- `02_metadata/` — action-label metadata
- `03_reproducibility/` — benchmark protocols and manuscript-reported public benchmark result manifest
- `04_submission_text/` — data-availability/editor wording
- `05_scripts/` — lightweight dataset-layout validation helper
- `CITATION.cff` — citation metadata for this companion repository
- `THIRD_PARTY_DATA_NOTICE.md` — third-party rights and redistribution notice

## Important reproducibility note

The benchmark-result CSV transcribes values currently reported in the manuscript. This repository does **not** claim that those values were independently rerun or revalidated by the repository-preparation process.

## Third-party data statement

No raw NTU RGB+D 60, NTU RGB+D 120, or TUHAD video/depth/IR/skeleton archive is redistributed here. Researchers should obtain third-party datasets from their original providers and comply with the applicable provider terms.

## Suggested repository description

Public benchmark access, metadata, protocols, and reproducibility materials for PG-STMGNet Taekwondo action recognition. No third-party raw NTU RGB+D or TUHAD data are redistributed.
