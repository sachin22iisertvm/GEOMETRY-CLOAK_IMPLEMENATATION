# Geometry Cloak Implementation and Robustness Experiments

## Overview

This repository contains the implementation and experimental evaluation of adversarial protection methods for single-image 3D reconstruction.

The project investigates Geometry Cloak-inspired adversarial perturbations and evaluates their behaviour under common real-world image transformations using TriplaneGaussian (TGS).

## Repository Contents

### 1. Final Geometry Cloak Implementation

Contains the implementation files, experiment configurations, supporting scripts, outputs, and documentation associated with the Geometry Cloak project.

### 2. Duck Robustness Experiment

An experimental evaluation of adversarial perturbation robustness using a duck image.

The experiment includes:

- Original input image and segmented RGBA image.
- PGD-based adversarial image generation.
- Adversarial image outputs.
- JPEG compression experiments.
- Image resizing experiments.
- Image cropping experiments.
- Point-cloud evaluation results.
- CSV files, loss history, and result visualizations.

## Image Transformations

The adversarial image was evaluated under the following transformations:

| Transformation | Settings |
|---|---|
| JPEG compression | Q90, Q70, Q50, Q30 |
| Resizing | 75%, 50%, 25% |
| Cropping | 10%, 20%, 30% |

## Experimental Methodology

The adversarial perturbation was generated using a PGD-based optimization procedure.

**Attack configuration:**
- Epsilon: 4/255
- Iterations: 200
- Initial step size: 0.005
- Perturbations constrained to foreground pixels
- Background pixels preserved

The resulting point clouds were compared against a selected target geometry using symmetric nearest-neighbour distance.

## Evaluation

The evaluation includes:

- Forward nearest-neighbour loss.
- Backward nearest-neighbour loss.
- Symmetric point-cloud loss.
- Comparison across transformed images.

The experiments investigate whether image transformations disrupt the adversarial effect.

## Key Experimental Observation

The original adversarial duck image achieved a substantially lower target-geometry matching loss than the transformed images. JPEG compression, resizing, and cropping increased the matching loss, suggesting limited robustness of the generated perturbation to these transformations.

## Technologies

- Python
- PyTorch
- TriplaneGaussian
- Geometry Cloak-inspired PGD optimization
- Segment Anything Model (SAM)
- NumPy
- OpenCV
- Matplotlib

## Notes

This repository documents an adapted Geometry Cloak-inspired implementation and experimental pipeline using TriplaneGaussian. Target-geometry matching loss is not, by itself, a complete measure of 3D reconstruction quality.

## Author

Banothu Sachin

## Repository

Geometry Cloak Implementation and Robustness Experiments
