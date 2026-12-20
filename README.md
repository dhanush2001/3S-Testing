# Can you rely on your model evaluation? Improving model evaluation with synthetic test data

[![arXiv](https://img.shields.io/badge/arXiv--b31b1b.svg)](https://arxiv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/vanderschaarlab/3S-Testing/blob/main/LICENSE)

## This fork: a diffusion-model generator (Fall 2025)

A team project (Fall 2025) by Dhanush Kankanala, [@YashwanthMedapati](https://github.com/YashwanthMedapati) and Shyam Kannan.
The original 3S-Testing code below builds synthetic test sets with a GAN (CTGAN). **We added a diffusion-model generator
(DDPM, through synthcity) and compared the two:** under marginal shift on the Adult dataset, DDPM's average 3S error was
**0.0166 vs. 0.0258 for CTGAN (36% lower)**, though worse in the lowest quartile of the shift range.

**All of the DDPM work (notebooks, trained models, results and setup) is on the [`ddpm` branch](https://github.com/dhanush2001/3S-Testing/tree/ddpm).**

Everything here is the original authors' work: please cite their paper below.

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
