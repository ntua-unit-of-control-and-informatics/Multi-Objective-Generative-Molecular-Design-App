# Multi-Objective Generative Molecular Design

A desktop demonstration tool for multi-objective molecular design within the Safe and Sustainable by Design (SSbD) framework, developed by the Unit of Process Control of the National Technical University of Athens (NTUA) within the PINK project.

## Overview

The application employs Generative Flow Networks (GFlowNets), originally introduced by Bengio et al. (2021), which learn to generate molecules with probabilities proportional to their rewards. The original implementation is available in the [GFNOrg repository](https://github.com/gfnorg/gflownet).

The application utilises the fragment-based molecular generation framework developed by [Recursion Pharmaceuticals](https://github.com/recursionpharma/gflownet) ([commit da99940](https://github.com/recursionpharma/gflownet/tree/da999404e997a302a81773eb183b1da6ec2a4449)). The underlying GFlowNet source code is used without modification. A custom reward evaluation interface was developed at NTUA to bypass the original proxy models and directly supply reward signals to the generative model based on RDKit molecular descriptors, molecular similarity metrics and user-defined design objectives.

Through an interactive graphical interface, users can define molecular property predictors and design objectives, train generative models, and generate, visualise and evaluate molecular candidates. The application also supports structural diversity assessment and the selection of diverse, high-reward candidates.

## Windows Desktop Application (.exe)

[![Download EXE](https://img.shields.io/badge/Download%20EXE-v1.0.1-blue?style=for-the-badge&logo=windows&logoColor=white)](../../releases/download/v1.0.1/MolecularDesign.exe)

Download and launch `MolecularDesign.exe`. The application is distributed as a standalone executable. No separate installation of Python, GFlowNet or additional application files is required.

All molecular property calculations, model training and molecule generation are performed locally. A preconfigured Ranolazine multi-property optimisation (MPO) example from the GuacaMol benchmark and interactive help icons provide guidance throughout the application.

## Example of Generated Molecular Designs

An [example dataset](example_of_generated_designs.csv) obtained from a single run of the Ranolazine demonstration case study is provided. The dataset contains 500 generated molecular candidates represented as SMILES, alongside calculated molecular properties and aggregated reward scores. It serves as an illustrative example of the molecular design outputs produced by the application.

## Third-Party Software

The application incorporates the GFlowNet implementation developed by Recursion Pharmaceuticals, distributed under the MIT License, alongside additional third-party software libraries and graphical assets.

Third-party licences, copyright notices, dependency inventories and source availability information are provided in the [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES/) directory.

## Licence

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE-CC-BY-NC-SA.txt)

The original application components developed by NTUA are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Licence (CC BY-NC-SA 4.0)](LICENSE-CC-BY-NC-SA.txt).

Third-party software incorporated into the application remains subject to its respective original licences.

## Acknowledgements

This work has been funded by the European Union’s Horizon Europe Research and Innovation programme under project PINK (Grant Agreement No. 101137809).

## References

- Bengio, E., Jain, M., Korablyov, M., Precup, D., & Bengio, Y. (2021). Flow Network based Generative Models for Non-Iterative Diverse Candidate Generation. *Advances in Neural Information Processing Systems*, 34, 27381–27394.
- Brown, N., Fiscato, M., Segler, M. H. S., & Vaucher, A. C. (2019). GuacaMol: Benchmarking Models for de Novo Molecular Design. *Journal of Chemical Information and Modeling*, 59(3), 1096–1108. https://doi.org/10.1021/acs.jcim.8b00839.
