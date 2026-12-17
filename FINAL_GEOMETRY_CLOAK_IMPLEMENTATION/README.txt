GEOMETRY CLOAK - FINAL IMPLEMENTATION PACKAGE

Project:
Implementation of Geometry Cloak with TriplaneGaussian (TGS).

Objects processed:
1. Pikachu
2. Otter wearing sunglasses
3. Purple winter jacket
4. Green parrot

For each object, the package contains:
- Original RGBA input image
- Foreground mask
- Original TGS reconstruction (.ply)
- Original TGS rendered image
- Geometry Cloak protected image
- Protected TGS reconstruction (.ply)
- Protected TGS rendered image

Implementation settings:
- Perturbation budget (epsilon): 4/255
- Step size: 0.005
- Iterations: 200
- TGS checkpoint: model_lvis_rel.ckpt
- GPU environment: NVIDIA Tesla T4
- Input resolution: 252 x 252
- Render resolution: 512 x 512

The Geometry Cloak attack was implemented using the
existing project environment and an adapted point-cloud
loss optimisation pipeline.

This package organises the generated implementation outputs.
