
DUCK 3D RECONSTRUCTION ROBUSTNESS EXPERIMENT
============================================

Objective:
Evaluate the robustness of a Geometry Cloak-inspired adversarial
perturbation against image transformations using TriplaneGaussian.

INPUT:
- Original duck image
- SAM-segmented RGBA duck image

MODEL:
- TriplaneGaussian (TGS)
- Target geometry: Y.pt
- Point-cloud output: 16,384 points
- Target geometry: 16,000 points

ADVERSARIAL ATTACK:
- PGD optimization
- Epsilon: 4/255
- Iterations: 200
- Step size: 0.005
- Perturbation constrained to foreground pixels
- Background preserved

BASELINE:
- Clean symmetric point-cloud loss: 0.114911437

ADVERSARIAL RESULT:
- Final symmetric loss: approximately 0.003919
- Maximum perturbation: approximately 4/255

IMAGE TRANSFORMATIONS:
1. JPEG Q90, Q70, Q50, Q30
2. Resize 75%, 50%, 25%
3. Crop 10%, 20%, 30%

EVALUATION:
- Forward nearest-neighbour loss
- Backward nearest-neighbour loss
- Symmetric point-cloud loss

RESULTS:
See duck_transformation_results.csv and
duck_robustness_chart.png.

NOTE:
The experiment uses an adapted TGS and Geometry Cloak-inspired
pipeline. Symmetric loss measures matching to the selected target
geometry; it is not, by itself, a complete reconstruction-quality
metric.
