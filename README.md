# Multi-Objective Generative Molecular Design

A desktop demonstration tool for multi-objective molecular design within the Safe and Sustainable by Design (SSbD) framework, developed by the Unit of Process Control of the National Technical University of Athens (NTUA) within the PINK project.

## Overview

The application employs Generative Flow Networks (GFlowNets), which learn to generate molecules with probabilities proportional to their rewards. Model training is based on the [GFlowNet implementation developed by Recursion Pharmaceuticals](https://github.com/recursionpharma/gflownet), with the original proxy models replaced by RDKit molecular descriptors and a custom reward evaluation class that accounts for user-defined design objectives.

Through an interactive graphical interface, users can define molecular property predictors and design objectives, train generative models, and generate, visualise and evaluate molecular candidates. The application also supports structural diversity assessment and the selection of diverse, high-reward candidates.

## Windows Desktop Application (.exe)

Download `GenAI.exe` from the **Releases** section of this repository and launch the application. No separate Python installation or programming experience is required.

All molecular property calculations, model training and molecule generation are performed locally. A preconfigured Ranolazine multi-property optimisation (MPO) example from the GuacaMol benchmark and interactive help icons provide guidance throughout the application.

## Third-Party Software

The application incorporates the GFlowNet implementation developed by Recursion Pharmaceuticals. The original licence and copyright notices for bundled third-party software accompany the distribution.

## References

- Bengio, E., Jain, M., Korablyov, M., Precup, D., & Bengio, Y. (2021). Flow Network based Generative Models for Non-Iterative Diverse Candidate Generation. *Advances in Neural Information Processing Systems*, 34, 27381–27394.
- Brown, N., Fiscato, M., Segler, M. H. S., & Vaucher, A. C. (2019). GuacaMol: Benchmarking Models for de Novo Molecular Design. *Journal of Chemical Information and Modeling*, 59(3), 1096–1108. https://doi.org/10.1021/acs.jcim.8b00839.
