# FWKC–SAI | Reproducibility Repository

## Associated Manuscript

**Agreement–loss discordance under selective diagnostic retesting: Weighted kappa and simultaneous inference**

Author: Ismail Radi Ismail Fkhadah

ORCID: https://orcid.org/0009-0004-4092-7836

## Overview

This repository provides computational materials supporting the proposed methodological framework for loss-weighted diagnostic agreement, selective retesting, paired estimation, agreement–loss crossovers, simultaneous inference, and vertex-affine certified sign inference (VACS).

## Computational Source Code

- `FWKC_V49_FINAL_PRODUCTION_FIXED.txt` — Expanded simulation production code.
- `FWKC_V53_VACS_FULL_REPLAY.txt` — VACS and paired confidence-region evaluation.
- `FWKC_V48_FULL_GRID.txt` — Predecessor simulation implementation.
- `FWKC_V47_parallel_FIXED.txt` — Parallel simulation implementation.
- `FWKC_V46_ALL_25_FIGURES_RSTUDIO_PUBLICATION_REBUILT.R.txt` — Publication figure-generation code.
- `FWKC_v102_ORIGINAL_ENGINE.txt` — Historical computational engine.
- `SHA256SUMS.txt` — File integrity manifest.
- `CITATION.cff` — Citation metadata.

## Simulation Design

The expanded simulation study comprises:

- 894 simulation designs.
- 1,000 datasets per design.
- 121 loss weights.
- 24 estimator and correction variants.
- Five interval constructions.
- Four confidence-region procedures.

Historical computational materials and archived numerical results are retained for transparency.

## Computational Reproducibility

The V49 and V53 source programs are publicly available. Reproduction of the complete V53 evaluation requires the corresponding V49 configurations, reference grids, simulation checkpoints, and compatible R environment.

Source-code availability and numerical consistency checks should be distinguished from independent computational reproduction of all simulation results.

## Clinical Data Availability

The clinical illustration uses publicly released, de-identified data from the Test Us At Home (TUAH) prospective cohort study.

Original publication:

Soni et al. Annals of Internal Medicine. 2023;176(7):975–982.

https://doi.org/10.7326/M23-0385

Original clinical dataset:

https://github.com/soni-lab/Test_Us_At_Home/blob/main/Data2share.txt

No participant-level analytical workbook is redistributed. Clinical sample-selection limitations and sensitivity analyses are documented in the associated manuscript and supplementary material.

## Scientific Scope

The proposed methods address agreement–loss discordance, joint probability feasibility, selective diagnostic observation, and simultaneous uncertainty quantification.

Improved empirical coverage does not imply uniform statistical superiority or decision efficiency. All theoretical guarantees are subject to their stated assumptions.

## Citation

Please cite the associated manuscript and this repository when using these computational materials.

Repository URL:

https://github.com/fukhaidahmath-create/FWKC-SAI-Reproducibility

## Repository Status

Public research reproducibility repository. Independent reproduction of all computational results and journal acceptance are not claimed.
