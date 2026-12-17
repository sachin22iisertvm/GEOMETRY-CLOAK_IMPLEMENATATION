GEOMETRY CLOAK — PILOT REPRODUCTION SUBMISSION
===============================================

Experiment
----------
Geometry Cloak: Preventing TGS-based 3D Reconstruction
from Copyrighted Images (NeurIPS 2024).

Official repositories
---------------------
Geometry-Cloak:
https://github.com/qsong2001/Geometry-Cloak

TriplaneGaussian:
https://github.com/VAST-AI-Research/TriplaneGaussian

Pilot experiment
----------------
Input: Pikachu image.
Reconstruction model: TriplaneGaussian.
Target point cloud: K.pt.
Attack: Geometry Cloak PGD.
Iterations: 200.
Perturbation budget: epsilon = 4/255.
Step size: 0.005.
Comparison baseline: Gaussian noise with the same foreground
perturbation budget.

Reported results
----------------
3D Chamfer distance (original vs perturbed reconstruction):
Geometry Cloak: 0.015704
Gaussian Noise: 0.000337

Mean rendered-image MAE across four views:
Geometry Cloak: 32.19388
Gaussian Noise: 3.00718

Foreground perturbation:
Geometry Cloak MAE: 0.011964
Gaussian Noise MAE: 0.009793
Allowed foreground L-infinity budget: 4/255.

Important interpretation
------------------------
These results are from one Pikachu input and one target point
cloud. They demonstrate a pilot comparison, not a complete
reproduction of every experiment in the NeurIPS paper.

The foreground perturbation budget was satisfied. The global
image perturbation constraint was not satisfied because the
original attack implementation sets background pixels to white.
The Gaussian noise baseline leaves background pixels unchanged.

The Chamfer distance compares the original reconstruction
with each perturbed reconstruction; it is not a direct
comparison against the paper's benchmark metric.

Folder guide
------------
01_Images:
Original, aligned, adversarial and Gaussian noise inputs,
rendered views and comparison figures.

02_3D_Reconstructions:
Original, Geometry Cloak and Gaussian noise PLY files.

03_Quantitative_Results:
CSV files found under the experiment outputs directory.

04_Code_and_Experiment:
Experiment notebook.

05_Experiment_Assets:
The target point cloud used in this pilot experiment.

Reproducibility note
--------------------
This package contains the outputs and experiment assets
collected from the completed Kaggle run. No experiment
was rerun during packaging.