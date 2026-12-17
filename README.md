# Geometry Cloak: Implementation, 3D Reconstruction and Robustness Evaluation

**An implementation and experimental study of Geometry Cloak-inspired adversarial protection for TriplaneGaussian-based single-image 3D reconstruction.**

**Author:** Banothu Sachin

---

## 1. Project Overview

This repository brings together the implementation, experiment assets, reconstruction outputs, visual comparisons, and robustness evaluations developed while implementing Geometry Cloak for TriplaneGaussian (TGS).

The project investigates how small, foreground-constrained image perturbations can influence the 3D geometry reconstructed from a single image.

The implementation follows the central idea of Geometry Cloak: optimize an input image against a target geometric pattern so that the reconstructed point-cloud representation is driven toward a selected target.

The repository documents two main experimental stages:

1. **Geometry Cloak implementation pilot:** A Pikachu image is used to test the implementation, generate a targeted adversarial image, and compare its reconstruction against Gaussian noise.
2. **Duck robustness experiment:** A separate duck image is used to evaluate how JPEG compression, resizing, and cropping affect an adversarial image generated using a Geometry Cloak-inspired PGD procedure.

The repository also contains organized image collections, masks, 3D reconstructions, comparison figures, implementation files, and experiment submission assets.

---

## 2. Research Motivation and Working Research Gap

Single-image 3D reconstruction systems can infer 3D representations from ordinary 2D images. This creates an important question for image protection: can a visually small and constrained perturbation influence the geometry reconstructed by a 3D reconstruction model?

Geometry Cloak addresses this problem through target-geometry-guided adversarial optimization.

Our implementation and evaluation focus on a practical question:

**How does a Geometry Cloak-inspired, target-pattern-guided perturbation affect TriplaneGaussian reconstruction, how does it compare with a Gaussian-noise baseline, and does its effect persist after common image transformations?**

The practical evaluation gap addressed by this project is the need to examine both the implementation behaviour and the sensitivity of the resulting adversarial image to transformations that can occur during image storage, sharing, and processing.

The work is organized around three questions:

- **RQ1 — Implementation:** Can the target-geometry-guided, mask-constrained PGD procedure be implemented and executed with TriplaneGaussian?
- **RQ2 — Reconstruction effect:** How do Geometry Cloak and Gaussian-noise perturbations differ in their effects on reconstructed 3D geometry and rendered views?
- **RQ3 — Transformation sensitivity:** How do JPEG compression, resizing, and cropping affect the target-geometry matching behaviour of an adversarial image?

These are working research questions for the implementation and pilot evaluation. The current experiments do not establish a new general-purpose protection method or a complete benchmark-level robustness result.

---

## 3. Reference Method

The implementation is based on the research paper:

**Geometry Cloak: Preventing TGS-based 3D Reconstruction from Copyrighted Images.**

The reference approach uses:
- TriplaneGaussian as the 3D reconstruction model.
- A target geometric pattern.
- Chamfer-distance-based optimization.
- Projected gradient descent (PGD).
- Foreground-mask-constrained perturbation.
- Image clipping and perturbation-budget constraints.

The paper discusses predefined 2D patterns and customized 3D patterns, together with experiments on Google Scanned Objects (GSO) and OmniObject3D.

The paper's reported implementation settings include 100 PGD steps and a step size of 0.001.

**Our pilot implementation settings differ from the paper's settings.** Therefore, the results in this repository should be interpreted as implementation and pilot results, not as direct reproduction of the paper's benchmark.

---

## 4. Repository Structure

### A. Duck Robustness Experiment

`DUCK_COMPLETE_EXPERIMENT/`

Contains the duck-based robustness experiment:

- Original duck input image.
- SAM-segmented RGBA image.
- Corrected adversarial duck image.
- PGD loss history.
- JPEG-compressed images.
- Resized images.
- Cropped images.
- Transformation evaluation CSV.
- Robustness visualization.
- Experiment documentation.

### B. Final Geometry Cloak Implementation

`FINAL_GEOMETRY_CLOAK_IMPLEMENTATION/`

Contains the final implementation package, supporting files, experiment outputs, and related documentation.

### C. Geometry Cloak Images

`Geometry_Cloak_Images/`

Organized visual experiment outputs:

| Folder | Contents |
|---|---|
| `01_Original_Input/` | Original input images |
| `02_Masks/` | Segmentation masks |
| `03_Geometry_Cloak/` | Geometry Cloak adversarial outputs |
| `04_Gaussian_Noise/` | Gaussian-noise comparison images |
| `05_Original_Reconstruction/` | Reconstructions from original images |
| `06_Geometry_Cloak_Reconstruction/` | Reconstructions from Geometry Cloak images |
| `07_Gaussian_Noise_Reconstruction/` | Reconstructions from Gaussian-noise images |
| `08_Comparison_Figures/` | Visual comparisons and figures |

### D. Professor Submission and Experiment Assets

`Geometry_Cloak_Professor_Submission/`

Contains:

- `FILE_MANIFEST` — File inventory.
- `README_EXPERIMENT` — Experiment description.
- `01_Images/` — Input and experiment images.
- `02_3D_Reconstructions/` — 3D reconstruction outputs.
- `04_Code_and_Experiment/` — Implementation and experiment materials.
- `05_Experiment_Assets/` — Supporting assets.

---

## 5. Experiment 1 — Geometry Cloak Implementation Pilot

### 5.1 Objective

The first pilot experiment was designed to verify the Geometry Cloak-inspired implementation using TriplaneGaussian and evaluate its behaviour against a Gaussian-noise baseline.

### 5.2 Experimental configuration

| Parameter | Configuration |
|---|---|
| Reconstruction model | TriplaneGaussian |
| Input object | Pikachu |
| Target pattern | `K.pt` |
| Optimization | PGD |
| Iterations | 200 |
| Step size | 0.005 |
| Perturbation budget | 4/255 |
| Perturbation region | Foreground |
| Baseline | Gaussian noise |
| Reconstructed representation | 16,384 Gaussians |

The experiment generated and compared:

1. Original-image reconstruction.
2. Geometry Cloak reconstruction.
3. Gaussian-noise reconstruction.

### 5.3 Quantitative results

#### 3D and rendered-image comparison

| Metric | Geometry Cloak | Gaussian Noise |
|---|---:|---:|
| Chamfer Distance | 0.015704 | 0.000337 |
| Original-to-method mean NN | 0.101942 | 0.010768 |
| Method-to-original mean NN | 0.033537 | 0.010818 |
| 95th percentile distance | 0.200442 | 0.023267 |
| Centroid displacement | 0.164729 | 0.004150 |
| Rendered-image average MAE | 32.193880 | 3.007180 |

The measured Chamfer distance for the Geometry Cloak output was approximately 46.60 times the Gaussian-noise value. The rendered-image average MAE was approximately 10.71 times the Gaussian-noise value.

#### Foreground perturbation comparison

| Metric | Geometry Cloak | Gaussian Noise |
|---|---:|---:|
| MAE | 0.011964 | 0.009793 |
| RMSE | 0.012814 | 0.011188 |
| L-infinity | 0.015686 | 0.015686 |
| MSE | 0.000164 | 0.000125 |

Both perturbation methods reached the same measured maximum foreground perturbation magnitude, approximately 4/255.

### 5.4 Interpretation

In this single-object pilot, Geometry Cloak produced substantially larger point-cloud and rendered-image differences from the original reconstruction than the Gaussian-noise control.

This is an initial indication that the targeted perturbation influenced the reconstruction differently from random noise under the tested configuration.

It is not sufficient to establish general effectiveness across objects, datasets, or reconstruction models.

---

## 6. Experiment 2 — Duck Adversarial Robustness Evaluation

### 6.1 Objective

The second experiment investigates whether an adversarial image generated through a Geometry Cloak-inspired PGD procedure maintains its target-geometry matching behaviour after common image transformations.

A duck image was segmented using SAM and processed through the TriplaneGaussian pipeline.

### 6.2 PGD configuration

| Parameter | Value |
|---|---|
| Input | Duck image |
| Reconstruction model | TriplaneGaussian |
| Target geometry | `Y.pt` |
| PGD iterations | 200 |
| Initial step size | 0.005 |
| Perturbation budget | 4/255 |
| Perturbation region | Foreground |
| Background | Preserved |
| Predicted point cloud | 16,384 points |
| Target point cloud | 16,000 points |

The adversarial optimization used a symmetric nearest-neighbour distance between the predicted point cloud and the selected target geometry.

The corrected implementation preserved the background and constrained perturbations to the foreground.

The attack log recorded:
- Initial symmetric loss: 0.116919
- Final optimization loss: 0.003919
- Maximum perturbation: approximately 0.015686

The separate transformation-evaluation pipeline measured the saved original adversarial image at a symmetric loss of 0.003853. This is a separate evaluation measurement and should not be confused with the optimization-loop final loss.

### 6.3 Image transformations

Ten transformed images were evaluated alongside the saved adversarial original.

**JPEG compression**
- Q90
- Q70
- Q50
- Q30

**Resizing**
- 75%
- 50%
- 25%

The images were downsampled and resized back to the evaluation resolution.

**Cropping**
- 10%
- 20%
- 30%

The cropped images were resized back to the evaluation resolution.

### 6.4 Transformation evaluation results

The following results are from the saved `duck_transformation_results.csv`.

| Image | Forward Loss | Backward Loss | Symmetric Loss |
|---|---:|---:|---:|
| Original adversarial | 0.002368 | 0.001485 | **0.003853** |
| JPEG Q90 | 0.038028 | 0.079622 | 0.117650 |
| JPEG Q70 | 0.037730 | 0.079009 | 0.116738 |
| JPEG Q50 | 0.037018 | 0.080584 | 0.117602 |
| JPEG Q30 | 0.036436 | 0.080553 | 0.116989 |
| Resize 75% | 0.038591 | 0.065050 | 0.103640 |
| Resize 50% | 0.039553 | 0.073705 | 0.113257 |
| Resize 25% | 0.038408 | 0.076556 | 0.114964 |
| Crop 10% | 0.045985 | 0.087412 | 0.133397 |
| Crop 20% | 0.062511 | 0.069439 | 0.131950 |
| Crop 30% | 0.076518 | 0.037078 | 0.113596 |

### 6.5 Clean baseline comparison

The previously measured clean duck baseline was:

**Clean symmetric loss: 0.114911**

The mean symmetric loss across the ten transformed adversarial images was:

**Mean transformed symmetric loss: 0.117978**

The saved adversarial original had a symmetric loss of 0.003853, while all ten transformed versions had substantially higher losses.

### 6.6 Observations

- JPEG compression produced symmetric losses between approximately 0.1167 and 0.1177 across all four quality settings.
- Resizing produced losses between 0.1036 and 0.1150.
- Cropping 10% and 20% produced the highest measured losses: 0.133397 and 0.131950.
- Cropping 30% produced a symmetric loss of 0.113596.
- All ten transformations increased the loss relative to the saved adversarial original.

These observations suggest that the adversarial image's target-geometry matching behaviour is sensitive to the tested image transformations.

**Metric interpretation:** Lower symmetric loss means closer matching to the selected target geometry. This metric alone does not establish whether the resulting reconstruction is perceptually worse or less accurate relative to the original object.

---

## 7. Main Findings Across the Completed Experiments

The two pilot experiments provide complementary observations.

**Pikachu implementation pilot:**
- Verified the target-pattern-guided PGD implementation.
- Generated a Geometry Cloak output.
- Compared the result against Gaussian noise.
- Measured point-cloud, rendered-image, and perturbation differences.

**Duck robustness experiment:**
- Generated a foreground-constrained adversarial image.
- Evaluated JPEG compression, resizing, and cropping.
- Observed substantial increases in target-geometry matching loss after transformations.

Together, these experiments establish an initial implementation and evaluation pipeline for studying Geometry Cloak behaviour with TriplaneGaussian.

They do not yet establish generalization across large object datasets or different reconstruction architectures.

---

## 8. Limitations

The current work has several limitations:

1. The quantitative implementation pilot uses a single Pikachu image.
2. The duck robustness study uses a separate single-object input.
3. The implementation settings differ from the original paper's reported PGD settings.
4. The Gaussian-noise comparison is not a complete reproduction of all paper baselines.
5. The current duck transformation experiment evaluates target-geometry matching loss, not a full perceptual reconstruction-quality benchmark.
6. A clean-image transformation control is needed to separate the effect of transformations themselves from the disruption of adversarial perturbations.
7. The results should not be generalized to GSO, OmniObject3D, or other datasets without additional experiments.

---

## 9. Future Research Directions

The following are proposed extensions, not completed results:

- Evaluate multiple object categories and image instances.
- Reproduce the original paper's experimental settings and baselines.
- Compare predefined and customized target patterns.
- Evaluate Geometry Cloak without a target pattern.
- Compare against adversarial-image and Gaussian-noise baselines.
- Evaluate image transformations on both clean and adversarial inputs.
- Study different JPEG quality levels, resizing factors, and cropping strategies.
- Extend evaluation with PSNR, SSIM, LPIPS, Chamfer Distance, and other appropriate reconstruction metrics.
- Examine robustness across different 3D reconstruction models.

---

## 10. Technologies and Tools

- Python
- PyTorch
- TriplaneGaussian (TGS)
- Geometry Cloak-inspired PGD
- Segment Anything Model (SAM)
- NumPy
- OpenCV
- PIL
- Matplotlib
- Point-cloud nearest-neighbour evaluation
- Kaggle GPU environment

---

## 11. Repository Contents and Reproducibility

The repository is intended to preserve the complete experiment record:

- Input images and segmentation masks.
- Adversarial images and perturbation outputs.
- Target geometry files where redistribution is permitted.
- Original and protected 3D reconstruction outputs.
- Gaussian-noise comparison results.
- Transformation images.
- CSV metric tables.
- Loss histories and plots.
- Implementation notebooks and scripts.
- Experiment manifests and documentation.

Refer to the individual experiment folders for the corresponding files and outputs.

Model checkpoints and third-party datasets may need to be obtained from their original sources, subject to their licenses and distribution terms.

---

## 12. Reference

Geometry Cloak: Preventing TGS-based 3D Reconstruction from Copyrighted Images. NeurIPS 2024.

The implementation and pilot results documented here are an adapted experimental implementation and should not be interpreted as an exact reproduction of every result in the reference paper.

---

**Banothu Sachin**  
Geometry Cloak Implementation and Experimental Evaluation
