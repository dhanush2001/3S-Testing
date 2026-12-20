# Can you rely on your model evaluation? Improving model evaluation with synthetic test data

[![arXiv](https://img.shields.io/badge/arXiv--b31b1b.svg)](https://arxiv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/vanderschaarlab/3S-Testing/blob/main/LICENSE)

## This fork: a diffusion-model generator (Fall 2025)

A team project (Fall 2025) by Dhanush Kankanala, [@YashwanthMedapati](https://github.com/YashwanthMedapati) and Shyam Kannan.
The original 3S-Testing code below builds synthetic test sets with a GAN (CTGAN). **We added a diffusion-model generator
(DDPM, through synthcity) alongside it, and compared the two.** Dhanush wrote the DDPM notebooks, models and results:

- [`use_cases/marginal_shift_adult_ddpm_env.ipynb`](use_cases/marginal_shift_adult_ddpm_env.ipynb): under marginal
  shift on the Adult dataset, the average 3S error (the gap between a random forest's accuracy estimated on
  synthetic data and its real accuracy) was **0.0166 with DDPM vs. 0.0258 with CTGAN, 36% lower**.
- [`use_cases/small_subgroup_adult_ddpm_env.ipynb`](use_cases/small_subgroup_adult_ddpm_env.ipynb): the same
  comparison for small subgroups.
- The trained DDPM models are in `models/` and the result tables in `results/`.

Everything else is the original authors' work: please cite their paper below.

---

This repository contains code for the paper "Can you rely on your model evaluation? Improving model evaluation with synthetic test data"

For more details, please read our [NeurIPS 2023 paper](https://arxiv.org)

## Installation
1. Clone the repository
2. Create a new conda environment with Python 3.7. e.g:
```shell
    conda create --name 3s_env python=3.7
```
3. Install requirements in env
```shell
    pip install -r requirements.txt
```
4. Link the venv to the kernel:
```shell
    python -m ipykernel install --user --name=3s_env
 ```

## Use-cases

We highlight different use-cases of 3S-Testing for both subgroup and shift testing in notebooks which can be found in the ``/use_cases`` folder.


## Citing

If you use this code, please cite the associated paper:

```
@inproceedings
{3STesting,
title={Can you rely on your model evaluation? Improving model evaluation with synthetic test data},
author={van Breugel, Boris and Seedat, Nabeel and Imrie, Fergus and van der Schaar, Mihaela},
booktitle={Advances in Neural Information Processing Systems},
year={2023}
}
```
